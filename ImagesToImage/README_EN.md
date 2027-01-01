# Stitch multiple images into One
[中文](./README.md) | English

A single-file, fully client-side tool for stitching multiple images into one tall or wide image. Everything runs locally in your browser: no uploads, no backend, no build step. Just open `index.html`.

## Features

- **Import**: pick files or drag & drop; keep appending images of any size.
- **Stitch**: vertical (unified width, top to bottom) or horizontal (unified height, left to right). When no target size is set, the largest width/height is used automatically; aspect ratio is always preserved.
- **Options**: gap, outer margin, background color, alignment (left/center/right vertically, top/middle/bottom horizontally), format PNG / JPEG, JPEG quality (default 0.92).
- **List**: thumbnail, file name and original dimensions; drag-and-drop reordering plus move-up/move-down buttons for touch screens; delete one or clear all (with confirmation).
- **Live preview**: updates on every change and shows the final export size. Long images scroll instead of being squeezed.
- **Export**: composed on a Canvas and downloaded with a name like `long-image-vertical-20250101-153000.png`; the UI locks during export to prevent double clicks.

## Language

Switch between `简体中文` and `English` in the top-right corner. The first visit follows your browser language and your choice is remembered. Labels, toasts, dialogs and ARIA text are fully translated.

## Compatibility & limits

- Works in Chrome, Edge, Firefox, Safari, iOS Safari and Android Chrome. Responsive: three columns on desktop, two on tablet, one on mobile.
- Where direct downloads are unsupported (e.g. iOS), a result dialog opens so you can long-press to save or open the image in a new tab.
- Size caps: 16384px per side on desktop and 8192px on mobile; oversized output is blocked with advice to lower the target size.
- Images are read via `URL.createObjectURL` and revoked promptly; exported Blob URLs are released on a timer.

## Usage

Open `index.html` → add images → choose direction and options → check the preview → click `Generate & download`.

## Files

- `index.html`: all styles, markup and scripts (inline SVG icons, no external dependencies).
