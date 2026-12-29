# PastePad

PastePad is a browser-only page layout tool for arranging images and PDF pages on a white paper canvas, then exporting the result as PNG, JPEG, or PDF.

Planned GitHub Pages URL:

https://ytmknd.github.io/PastePad

## Features

- Runs as a static web app with no server-side processing.
- Supports A4 portrait, A4 landscape, A3 portrait, A3 landscape, and hagaki (Japanese postcard, 100 × 148 mm) portrait and landscape canvases.
- Edits multi-page documents: switch pages, insert blank pages, and delete pages. All pages share the selected paper size.
- Imports PNG, JPEG, GIF, WebP, and PDF files by file picker or drag and drop.
- Adds horizontal or vertical text (multi-line, size in pt, color) and rectangles (fill, no fill, stroke color, stroke width).
- Places link text (blue, underlined) on the paper; it is clickable in exported PDFs.
- Preserves physical size when importing PDFs and images with available resolution metadata.
- Prompts for pages when importing a multi-page PDF (`1`, `2-4`, `1,3`, or `all`). The default imports all pages; leaving the field empty does the same. When several pages are chosen, each is placed on its own page.
- Supports transparent PNG placement.
- Move, resize, rotate, duplicate, delete, bring forward, and send backward.
- Attach a link URL (http, https, or mailto) to any item; it becomes a clickable link in exported PDFs.
- Hold `Shift`, `Ctrl`, or `Command` while resizing to keep the aspect ratio.
- Drag empty workspace areas to pan the viewport.
- Use `Ctrl+Z` or `Command+Z` to undo editing operations.
- Export at 150, 200, 300, or 600 dpi. The default is 600 dpi.
- UI language switches automatically: Japanese for Japanese browsers, English otherwise.

## Usage

Open the app in a browser, choose a paper size, and add files with the **Add images** button or by dragging files onto the canvas.

Use **Pages** in the left pane to move between pages (◀ / ▶, the page list, or `PageUp` / `PageDown`). **+ Blank page** inserts an empty page after the current one, and **Delete page** removes the current page. Both can be undone. **Clear page** in the top bar empties only the current page.

To add text, type it under **Text**, choose a size in pt and a color, and press **+ Add text**. Text keeps its aspect ratio when resized. To edit text, select it (or double-click it), change the fields, and press **Apply to selected**.

Turn on **Vertical text** to write Japanese-style vertical text; lines run from right to left. Single letters and numbers of up to three digits (such as `B`, `12`, `1-2-301`, or `301B`) stay upright, and other half-width text is rotated sideways. Use full-width characters to keep them upright.

To add a rectangle, choose the fill, stroke color, and stroke width under **Rectangle** and press **+ Add rectangle**. Select a rectangle and press **Apply to selected** to change its style.

To place link text, enter a URL and optional display text under **Link text**, then press **Add link text**.

For each placed item:

- Drag the item to move it.
- Drag a blue corner handle to resize it.
- Hold `Shift`, `Ctrl`, or `Command` while resizing to keep the aspect ratio.
- Drag the green handle to rotate it.
- To attach a link, select the item, enter a URL in the field under **Add images**, and press **Set link** (or choose **Link** from the right-click menu). Linked items show a 🔗 badge, and the link is clickable in exported PDFs (PNG/JPEG cannot hold links). Clear the field and press **Set link** to remove it.
- Right-click an item to open the item menu: **Front**, **Back**, **Duplicate**, **Link**, **Delete**.
- Click or drag an empty workspace area to clear the menu and pan the viewport.

Use the zoom menu in the top bar to choose common preview scales such as 25%, 50%, 100%, 200%, or 300%.

## Export

Choose an output resolution in the left pane, then export as:

- PNG
- JPEG
- PDF

PDF export includes every page. PNG and JPEG export only the current page; in a multi-page document the file name ends with the page number (for example `-p2`).

The preview zoom level does not affect export size or resolution.

## Local Use

You can open `index.html` directly in a browser:

```text
index.html
```

Keep the `vendor/` directory next to `index.html`, because PDF import depends on the bundled PDF.js files:

```text
vendor/pdf.min.js
vendor/pdf.worker.min.js
```

## GitHub Pages

This project is designed to be published as a static GitHub Pages site.

Expected URL:

```text
https://ytmknd.github.io/PastePad
```

For GitHub Pages, publish the repository root so `index.html` and `vendor/` are served together.

## Dependencies

PastePad uses PDF.js for browser-side PDF rendering. The PDF.js files are bundled locally under `vendor/` so the app can run without a backend server.

No user files are uploaded to a server by the app itself. Files are read and rendered locally in the browser.

## License

MIT License. See [LICENSE](LICENSE).
