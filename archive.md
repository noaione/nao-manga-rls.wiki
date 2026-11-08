## Archive processing

Archive commands are grouped by format: EPUB package/extracted-directory work, and PDF page-box edits that never rasterize or redraw content. See [EPUB processing](epub) and [PDF processing](pdf) for command details and examples.

### EPUB

- [`epub extract`](epub#epub-extract) — copy referenced source images out of a packaged `.epub`.
- [`epub render`](epub#epub-render) — produce page images from an extracted EPUB's XHTML layout.
- [`epub merge-images`](epub#epub-merge-images) — replace images in an extracted EPUB, then [`packepub`](packing-utilities#packepub) to rebuild it.

### PDF

- [`pdf expand`](pdf#pdf-expand) — reveal a known amount of page-box space in an existing PDF.
- [`pdf wide`](pdf#pdf-wide) — detect cropped two-page spreads (visible box much narrower than `MediaBox`) and expand them.
