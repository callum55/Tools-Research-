# Cat Sleep Clips

Two short animated clips of a cat: **fall asleep** and **wake up**. Each clip plays once (no loop).
The last frame of `fall_asleep` is the first frame of `wake_up`, and the last frame of `wake_up`
is the first frame of `fall_asleep`, so the clips join without a jump.

<p align="center">
  <img src="preview_full_cycle_256.gif" alt="Full cycle preview: fall asleep then wake up" height="256">
</p>

## Clips

| Clip | Preview (256) | Frames | Duration | Loop |
| --- | --- | --- | --- | --- |
| `fall_asleep` | <img src="fall_asleep/fall_asleep_256.gif" height="160" alt="fall asleep"> | 27 | 6650 ms | No |
| `wake_up` | <img src="wake_up/wake_up_256.gif" height="160" alt="wake up"> | 27 | 6480 ms | No |

Per-frame timings (`frame_ms`) are in [`manifest.json`](manifest.json). Frames do not have equal durations.

## Sizes

| Size | Width × Height (px) | Ground line from top (px) |
| --- | --- | --- |
| `full` | 513 × 747 | 734 |
| `256` | 176 × 256 | 252 |
| `128` | 88 × 128 | 126 |

**Anchor:** bottom-centre. The cat's lowest point is on the ground line in every frame.

## Formats

| Format | `full` | `256` | `128` | File name pattern |
| --- | :-: | :-: | :-: | --- |
| PNG frames | ✅ | ✅ | ✅ | `<clip>/frames/<size>/<clip>_NN.png` |
| Animated WebP | ✅ | ✅ | ✅ | `<clip>/<clip>_<size>.webp` |
| Animated PNG (APNG) | | ✅ | ✅ | `<clip>/<clip>_<size>_apng.png` |
| GIF | | ✅ | ✅ | `<clip>/<clip>_<size>.gif` |
| Sprite sheet (9 × 3 grid) | | ✅ | ✅ | `<clip>/<clip>_<size>_sheet.png` |

Sprite sheets read left to right, top to bottom. Sheet size is 1584 × 768 px for `256` and 792 × 384 px for `128`.

## Folder layout

```
cat_sleep_clips/
├── manifest.json                  # sizes, anchor, frame timings, file paths
├── preview_full_cycle_256.gif     # fall_asleep + wake_up, 256 px
├── preview_full_cycle_256.webp
├── fall_asleep/
│   ├── fall_asleep_{128,256}.gif
│   ├── fall_asleep_{128,256,full}.webp
│   ├── fall_asleep_{128,256}_apng.png
│   ├── fall_asleep_{128,256}_sheet.png
│   └── frames/{128,256,full}/fall_asleep_01..27.png
└── wake_up/
    └── (same structure as fall_asleep)
```

## Use the manifest

All paths in `manifest.json` are relative to this folder. Example (JavaScript):

```js
const manifest = await (await fetch("assets/cat_sleep_clips/manifest.json")).json();
const clip = manifest.clips.fall_asleep;
const frames = clip.files["256"].frames; // 27 PNG paths
const timings = clip.frame_ms;           // 27 durations in ms
```
