# transit-parser

## Environment

Run Python through devenv and the locked uv environment:

```sh
devenv shell -- uv run --locked python <script> <mode>
```

## Updating the data

To fetch new data, regenerate the charts, upload to R2, and commit, load the
`update-transit-data` skill (`.claude/skills/update-transit-data/SKILL.md`). It covers
the whole workflow, including downloading BART through Chrome because bart.gov blocks
scripts.
