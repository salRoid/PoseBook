# PoseBook — open items

Delete a line when it is done. Details are in the DECISIONS.md entry of the same date.

- Finish the last strips: `npm run status` lists them.
- `straight-arm-pulldown--m` is weak (three near-identical frames, no visible bar). Regenerate it.
- Health's 64px thumbnails look faint. Build a thicker thumbnail variant in `ingest-frames` (e.g. `frame-N@thumb.svg` plus a `thumb` field in `index.json`).
- Shrink the corpus: frames embed RGBA PNGs (~76 KB each) where the mask reads only shape. Alpha-only encoding saves ~35% losslessly and cuts Health's per-figure fetch. Needs an `ingest-frames` change and a full re-ingest.
- Delete or repoint `scripts/export-health.mjs` (dead).
- Look at the five forced-cut strips in the gallery: `bicycle-crunch--m`, `dead-bug--f`, `nordic-curl--f`, `pigeon-stretch--f`, `sled-drag--m`.
- Review verdicts recorded before the 2026-09-04 re-slice may be stale.
- Needs Sal: these strips face left, against the convention, and disagree with their partner — flip the whole strip? `astavakrasana--m`, `matsyasana--m`, `vasisthasana--f`, `bhujangasana--m`, `cable-woodchopper--m`, `sled-drag--f`, `single-arm-cable-pushdown--m`.

## Releasing a new corpus tag (Health reads it from jsDelivr)
- Health's `NEXT_PUBLIC_POSEBOOK_BASE` (`https://cdn.jsdelivr.net/gh/salRoid/PoseBook@<tag>/frames/corpus`, in `/opt/health/.env.docker`) is inlined at build time — set it before building Health.
- jsDelivr drops a leading `v`: use `@2`, not `@v2` (Foodsum's `@v4` works; don't copy its shape).
- The ~150 MB limit is on the tarball, not the checkout. Over it, files fail half-open (page 200, figures missing). Check: `curl -sL codeload.github.com/salRoid/PoseBook/tar.gz/<tag> -o /dev/null -w '%{size_download}'`.
- A new tag isn't live until jsDelivr ingests it. Purge (`https://purge.jsdelivr.net/gh/salRoid/PoseBook@<tag>/<path>`) and verify BEFORE rebuilding Health.
