---
name: update-transit-data
description: Fetch the latest ridership data for the transit agencies (BART, DC Metro, Link light rail, Muni, NYC subway), regenerate the chart data, upload the raw data to R2, and commit and push the charts. Use when asked to fetch, download, refresh or update transit data or check for new months.
---

# Update transit data

Modes for both scripts: `bart`, `dc-metro`, `link-light-rail`, `muni`, `nyc-subway`.
Run them as `devenv shell -- uv run --locked python <script> <mode>`.

`../transit-data/` holds the raw data (`original/` holds zstd-compressed downloads,
`processed/` holds intermediate data). It isn't a git repository, so record what a run
changes by hashing every file before and after:

```sh
(cd ../transit-data && find . -type f -exec shasum -a 256 {} + | sort -k2) > <scratchpad>/before.txt
```

## 1. Download

Pull `../transit-charts` first (`git pull --ff-only`), so the commit at the end starts
from the latest charts.

Run `download_data.py <mode>` for each mode. `nyc-subway` is slow, so run it in the
background; it reuses turnstile files that were already downloaded. Run the others while
it works.

### If bart.gov blocks the script

Run `download_data.py bart` like the other modes first. bart.gov sits behind Cloudflare,
which has sometimes answered every scripted request, including the file links, with a
challenge (403 with `cf-mitigated: challenge`), possibly depending on where the user
is. Only if the script fails that way,
download the files through the user's Chrome instead, where the page loads normally.
Don't try to get around the challenge.

1. Open https://www.bart.gov/about/reports/ridership in a new tab with the Claude in
   Chrome tools, and list the files with `javascript_tool`:

   ```js
   [...document.querySelectorAll('a[href]')].map(a => a.href).filter(h => /\.(xlsx?|zip)(\?|$)/i.test(h))
   ```

2. Compare the monthly files (`Ridership_YYYYMM.xlsx`) with
   `../transit-data/original/bart/ridership-YYYYMM.xlsx.zst`. A new month usually appears
   in the middle of the next month. If nothing is new, BART is done.
3. Ask the user before downloading, giving the file name and its source. To learn the size,
   `fetch` the file in the page and read `byteLength`. The extension won't return the file's
   bytes, so save it through Chrome instead:

   ```js
   const a = document.createElement('a'); a.href = '<file URL>'; a.download = '<file name>'; document.body.appendChild(a); a.click(); a.remove();
   ```

   Chrome asks where to save each download in a native dialog that Claude can't see or
   click, so ask the user to click Save, keeping `~/Downloads`.
4. Name and compress the file with the repo's own helpers, so the result matches what the
   script would have written:

   ```sh
   devenv shell -- uv run --locked python -c '
   import os, sys
   from data_files import COMPRESSED_SUFFIX, write_compressed
   from download_data import bart_ridership_filename
   src, out_dir = sys.argv[1], sys.argv[2]
   name = bart_ridership_filename(os.path.basename(src))
   assert name, f"not a BART monthly file: {src}"
   with open(src, "rb") as f:
       write_compressed(os.path.join(out_dir, name + COMPRESSED_SUFFIX), f.read())
   print(name + COMPRESSED_SUFFIX)
   ' ~/Downloads/Ridership_YYYYMM.xlsx ../transit-data/original/bart
   ```

5. Delete the copy in `~/Downloads` and close the tab.

The yearly archives (`ridership_YYYY.zip`, `ridership_OD_YYYY.zip`) repackage monthly
files that were already downloaded one at a time, so a run only needs the new monthly
file.

## 2. Generate

Run `generate_data.py <mode>` for each mode. It writes the chart data to
`../transit-charts/data/` and also rewrites files in `../transit-data/processed/`, so
generate before uploading.

Hash `../transit-data/` again and diff it against the earlier hashes to list what
changed. Check `git diff` in `../transit-charts` for the new months. When an agency
revises months it published earlier, find which months moved and by how much. Compare
the raw files with the previous copies in R2 if the cause isn't clear. Mention the
revision in the commit message.

## 3. Upload

Sync `../transit-data/` to the Cloudflare R2 bucket through the `r2` rclone remote. Use
`copy`, never `sync`, so nothing gets deleted from the bucket, and preview with
`--dry-run` first:

```sh
rclone copy ../transit-data r2:transit-data --checksum --exclude '*.tmp'
```

Confirm the bucket matches by running `rclone check` with the same flags plus
`--one-way`.

The R2 token is scoped to the bucket, so `rclone lsd r2:` fails with 403. List
`r2:transit-data` directly instead.

## 4. Commit and push

Commit `data/` in `../transit-charts` and push it to `main`. Name the agencies and the
month the data now runs through, for example "Update BART, Metro, and NYC subway
ridership through November 2026". `transit-parser` itself usually has no changes.
