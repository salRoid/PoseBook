# PoseBook — rules for any agent

PoseBook (`@suite/posebook`) is the exercise and yoga figure corpus Health draws. Two pipelines, both drop-in-inbox: you generate images, the scripts do everything mechanical.

(The repo was renamed from Kinetic. `everkinetic` is a different, third-party project — don't rename references to it.)

## 1 · Frames — whole-figure strips (the catalogue)

v1 is done and shipped to Health (696/700 at last count). The queue now holds only rejects and stragglers.

```bash
npm run status          # what is done, stale, to do — and the next brief
npm run brief           # writes dist/briefs.json — the queue
#   …generate each brief's strip, save EXACTLY as brief.file in frames/inbox/…
npm run ingest-frames   # cell grammar → background → split → corpus
npm run status          # confirm the count moved
```

- Each brief carries its own `file` and fully assembled `prompt`. Use them verbatim, never paraphrase. The style prefix comes from `frames/STYLE.md` (versioned), and a reworded prefix is permanent drift.
- A rejected strip's reviewer note is folded into its prompt as a `CORRECTION` line. Follow it.
- All frames of one movement go in ONE image: equal cells side by side, per the brief's frame line.
- Background: white linework on a uniform solid black background, exactly as the prompt says. Ingest keys the black out. A white background is rejected because the ink is white.
- A brief with `refs` carries rig skeleton frames: match those joint positions. A brief without refs carries the movement description: follow it.
- Never generate from Bryl Lim's or everkinetic's images (img2img, edits, tracing). They are CC BY-SA and a derivative inherits the licence. Style comes from the prompt text only.

## 2 · Parts — the articulated rig library

```bash
npm run missing   # absent body parts, each with its prompt
#   …generate → parts/inbox/<part>--<m|f>.png…
npm run ingest    # trace → auto-register anchors → manifest
```

Prompts verbatim from `npm run missing`, one part per image, solid silhouette, filenames exactly as listed.

## Pipeline rules — for anyone editing scripts or art

1. **The ink is `currentColor`, never white.** Frame SVGs paint a `currentColor` rect through a mask made from the PNG. Don't simplify it to a bare `<image>`: white pixels vanish on a light screen and can't follow dark mode.
2. **Never fix art by changing the alpha math.** Anti-aliased alpha is deliberate; a hard threshold once wrecked the whole corpus. A few files with a baked-in matte or checkerboard are generation defects — regenerate them. Never run `--reingest` to "fix" art.
3. **Cut on the ink, never on `width / N`.** `ingest-frames` finds real gutters and gives each ink component whole to one frame. A `forced cut … no gutter` warning means two figures touch in the source: look at that strip.
4. **A frame facing the wrong way is flipped, not hand-edited.** Declare it in `frames/corrections.json` (`mirrorFrames`); a hand-edited `frame-N.svg` is wiped by the next `--reingest`. Figures face right. If the drawing contradicts itself (a bend the wrong way for the stance), it is a redraw, not a flip.

## Both pipelines
- `npm run build` re-renders everything; open `dist/sheet.html` and look.
- A rejected file is deleted and regenerated, never routed around.
- `poses/*.mjs` are joint-angle data owned on this side — don't edit them.
