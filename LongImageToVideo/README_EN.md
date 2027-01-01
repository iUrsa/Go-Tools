# Long Image Scroll Video Generator (LongImageToVideo)

Import a long image and generate a top-to-bottom or left-to-right scrolling video (MP4) locally in your browser. No backend, and images are never uploaded.

[中文](./README.md) | English

## Features

- Single `index.html` file, no install or build; import PNG / JPG by click, drag-and-drop or paste (`Ctrl/⌘ + V`)
- Vertical and horizontal scrolling; parameters recalculate scroll distance, frame count and duration live
- Preview shows the output viewfinder, with pan, zoom and playback at the final video's speed
- Local H.264 MP4 encoding via FFmpeg.wasm (single-threaded core) + Canvas
- Works on desktop and mobile; docked action bar and wake lock on phones; iOS saves via long-press or share sheet

## Quick Start

Serve over local HTTP — do not open the file directly (`file://` restricts workers):

```bash
cd LongImageToVideo
python3 -m http.server 8080
# open http://localhost:8080/
```

The first generation downloads a ~30 MB FFmpeg engine from a CDN (about 10–30 s); it is reused for the rest of the session.

## Usage

1. Import an image, pick a scroll direction and set parameters
2. Click "Generate video" (or press `Enter`); cancel with the button or `Esc`
3. Download the MP4 (e.g. `scroll_20270101_155343.mp4`); on iOS long-press the video to save

## Parameters & Formulas

| Parameter | Range | Default |
| --- | --- | --- |
| Video width / height | 2–8192 px, rounded to even | Vertical: image width × 1920; Horizontal: 1920 × image height |
| Max width / height limit | 120–4096 px | 1080 desktop, 720 touch devices |
| Frame rate | 1–60 fps | 30 |
| Scroll step | 1–1000 px/frame | 1 |
| Head / tail pause | 0–600000 ms | Off (value 500) |

Vertical mode (swap width and height for horizontal):

```text
eh = round(image height × output width / image width), even; D = max(0, eh − output height)
N = D = 0 ? 1 : ceil(D / step); tScroll = N / fps
Total T = head pause + tScroll + tail pause
```

Sizes exceeding the image or limit are corrected automatically with a note. When `D = 0` and both pauses are off, a 1-second still video is produced.

Output is MP4 (`libx264`, `veryfast`, `crf 23`, `yuv420p`, `+faststart`, no audio). On mobile the image goes through a proxy canvas (longest side ≤ 2048 px) without changing the output size.

## Compatibility & Notes

- Desktop Chrome / Edge / Firefox / Safari, Android Chrome, iOS Safari 15+, HarmonyOS Browser
- JPG / PNG ; keep the page in the foreground while generating
- Network is needed to load the engine on first use (unpkg falls back to jsdelivr); images stay on your device

