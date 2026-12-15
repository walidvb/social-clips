# Social Clips

Browser tool that turns a recorded DJ set into Instagram-ready clips (1080×1920 MP4, 30 fps, H.264 + AAC) with audio-reactive visualizers, branded for maracutaia.fm.

**Live:** https://walidvb.github.io/social-clips/

Everything runs in the browser: nothing is uploaded, there is no server and no build step. The whole app is `index.html`.

## Use it

Open the live page in Chrome or Edge on desktop. Exporting needs WebCodecs H.264 + AAC encoding; Safari and Firefox can mark clips and preview, but can't export.

1. **Load a set:** Load track, or drop a WAV, MP3 or AIFF on the page. WAV is read in slices, so long sets open fast; MP3 and AIFF are decoded whole.
2. **Mark clips:** drag on the lower timeline, or double-click for a 20 s clip. Up to 8 clips, 3 s to 3 min each.
3. **Style:** pick a visualizer, colours, background image (with optional drift) and text.
   - Settings apply to every clip. ⌥/Alt-click a control to change it for the selected clip only.
4. **Export:** Render all (several clips in parallel), then Save all as .zip or Save each.

The **i** button in the Look panel lists the timeline gestures: Shift-drag to pan, Ctrl/⌘ + scroll to zoom, drag or scroll the top strip, etc.

## Run locally

Open `index.html`, or serve the folder (`npx serve .` or `python3 -m http.server`).

Needs internet for the Jost font (fonts.gstatic.com), JetBrains Mono for UI labels (Google Fonts) and mp4-muxer 5.1.3 (cdn.jsdelivr.net).

## Code map

The script is split into sections with marker comments like `/* ============================ name ============================ */`, in this order:

| Section | What it does |
|---|---|
| constants | Frame size, the Instagram layout boxes (`FEED`, `GRID`, `REELS`, `STORIES`, `BOX`), `band()` for the visualizer area, colour palette |
| helpers | Time formatting, `clamp`, `slug` |
| WAV source | Parses the WAV header and reads only the slices needed (`File.slice`) |
| decoded-buffer source | MP3/AIFF fallback, decoded with Web Audio |
| loudness | BS.1770 LUFS measurement, used to normalize clips to −14 LUFS |
| clip processing | `getProc(clip)`: slice → resample if needed → gain → fades, cached per clip and settings |
| analysis | FFT, 48 log bands, kick/onset detection: `features(proc, t, state)` |
| visualizers | `VIZ.<name>(ctx, f, o)`, pure draw functions on a 1080×1920 canvas. Also background placement and drift (`bgPlacement`), text, broadcast frame (AO VIVO tag + ticker), logo, guides, `drawFrame` |
| WebGL2 shader visualizers | Lotus (3-pass volumetric), Creation, Neon, plus `GLV`, the small WebGL runner |
| monitor | Live preview: what plays shows exactly as it will render |
| render to MP4 | WebCodecs encode + mp4-muxer, parallel render workers, saving, zip writer |
| set listening | Plays the set from the file via `<audio>` (no full decode) |
| timeline canvases | Overview strip + editing strip, clip drag/trim/pan/zoom |
| clip list | Rows, favourites, render/save buttons |
| loading | File load / drop |
| settings | Shared settings `G` + per-clip overrides (`clip.ov`). `eff(clip)` merges them; `change(key, value)` is the single write path |
| intro tutorial | First-visit overlay (`TOUR` steps) |
| remember last inputs | localStorage (settings, clips per track) + IndexedDB (background image) |
| boot | Start-up |

## Things to know before changing code

- **Render workers reuse the page's own code.** `coreSource()` cuts these sections out of the script's text by their marker comments and runs them in Web Workers:
  - constants
  - helpers
  - analysis through visualizers, up to `function opts(clip)`
  - WebGL2 shader visualizers, up to monitor

  So:
  - keep those marker comments exactly as they are;
  - keep drawing code free of DOM access (use `mkCanvas()`, not `document.createElement`);
  - keep the script inline in `index.html`. It reads its own text via `document.currentScript`, which is empty for an external `.js` file.

  If the workers fail, the app falls back to rendering on the page, one clip at a time.
- **Adding a visualizer:**
  1. Add `VIZ.myviz = (ctx, f, o) => {...}`. Draw inside `band(o)` so it clears the Instagram UI.
  2. Add a button in `#vizSeg` with `data-v="myviz"`.
  3. Optionally add a line to `VIZ_NOTES`.

  `f` gives you `bands` (48 values, 0–1), `pulse` (kick envelope), `onset`, `rms`, `wave` (samples), `t`, `dur`, `peaks`, and `st` (state that persists across frames for this clip).
- **Adding a setting:**
  1. Add it to `DEFAULTS`.
  2. Add it to `INPUT_KEYS` if it's a plain input with the same id.
  3. Add `data-set="key"` on its field so ⌥-click overrides work.
  4. Read it in `opts()`.
- **Background drift:** horizontal drift scales the image up just enough that no edge shows. Vertical drift never zooms: it moves within the height the image has at the chosen Scale, and the UI says "limited, raise Scale" when there isn't enough.
- **Saving:** inside a claude.ai artifact, saves go through claude.ai's downloads permission. Anywhere else, including this GitHub Pages site, they are normal browser downloads, so anyone can save.
- **Exports in tests:** set `window.SET_CLIPS_AUDIO = { codec: "opus", mux: "opus", bitrate: 128000 }` to export with Opus where AAC encoding isn't available, e.g. headless Chromium. Opus needs 48 kHz audio.

## Credits and licences

- **Lotus visualizer:** port of "Metamorphosis Volume" by dathor, based on "Volumetric Perlin to exact SDF" by FabriceNeyret2 (Shadertoy). CC BY-NC-SA 3.0: credit required, non-commercial, share-alike.
- **Neon visualizer:** "An introduction to Shader Art Coding" by kishimisu (Shadertoy, CC BY-NC-SA 3.0), palette by Inigo Quilez.
- **Creation visualizer:** "Creation" by Danilo Guanabara. The author asks for credit when reused.
- **Jost font:** SIL Open Font License.
- **mp4-muxer:** MIT.
- **maracutaia.fm logo and name:** belong to maracutaia.fm, not covered by any of the above.
