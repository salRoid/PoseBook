# PoseBook — exercise and yoga figure corpus for Health
Node scripts package `@suite/posebook` (no Next, no DB) · published at `github.com/salRoid/PoseBook`, served to hosted Health via jsDelivr

## Run
- `npm run status` · `npm run brief` · `npm run ingest-frames` · `npm run index` (writes `frames/corpus/index.json`, the manifest Health imports)
- `npm run build` then open `dist/sheet.html` · `npm run gallery` / `npm run review` / `npm run serve` for review

## Must not break
- Health reads `frames/corpus` (symlinked locally at `Health/public/posebook`), not `dist/`. `scripts/export-health.mjs` is dead — don't run it.
- Before pointing Health at a new tag: check the tarball stays well under ~150 MB (`curl -sL codeload.github.com/salRoid/PoseBook/tar.gz/<tag> -o /dev/null -w '%{size_download}'`), use `@2` not `@v2` (jsDelivr strips the `v`), and purge `https://purge.jsdelivr.net/gh/salRoid/PoseBook@<tag>/<path>` before rebuilding Health.
- `frames/inbox/`, `frames/backups/`, `dist/` and `frames/review.db` are gitignored on purpose; strips regenerate from their prompts.

## Docs
@AGENTS.md
- DECISIONS.md — app decision log. Not auto-loaded; read it before changing the pipeline.
@NEXT.md
