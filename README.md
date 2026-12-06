# Before the Market Opens — Full-Screen Interactive Flipbook

A 12-page, offline-ready digital flipbook created from the supplied PDF.

## Reading behavior
- Portrait orientation: one page at a time.
- Landscape orientation: front cover alone, then two-page spreads, then back cover alone.
- Rotating the device or resizing the browser automatically changes the layout while preserving the current reading location.
- Fullscreen mode uses the browser Fullscreen API after the reader presses the Fullscreen button.
- Navigation supports buttons, keyboard arrows, page-number jump, touch swipes, and mouse drag gestures.

## Offline use
1. Extract the complete ZIP file.
2. Keep `index.html` and the `pages` folder together.
3. Double-click `index.html` and open it in a modern browser such as Chrome or Edge.
4. No internet connection or external library is required.

## GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and the entire `pages` folder to the repository root.
3. Open Settings → Pages.
4. Select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Open the published URL after deployment completes.

## Netlify
1. Extract the ZIP.
2. In Netlify, choose Add new site → Deploy manually.
3. Drag the extracted folder (containing `index.html` and `pages/`) into the deploy area.
4. Open the generated site URL.

## Source fidelity
Each of the original 12 PDF pages is rendered as a high-resolution JPEG page image. This preserves the supplied page layout, illustrations, tables, and text appearance. The flipbook does not reflow or edit the original page content.

## Notes
- Fullscreen activation requires a user action because browsers restrict automatic fullscreen.
- Page content is rendered as page images, so individual text is not selectable in the book view.
- The app uses local relative image paths and has no CDN, API, database, or remote asset dependency.
