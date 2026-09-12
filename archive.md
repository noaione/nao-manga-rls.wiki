## Archive processing

Archive commands are grouped by file format because EPUB and PDF workflows
solve different problems.

### EPUB

EPUB tools work with both packaged `.epub` files and extracted EPUB
directories. Use [`epub extract`](epub#epub-extract) to copy referenced source
images out of an EPUB archive. Use [`epub render`](epub#epub-render) when you
need page images produced from the EPUB's XHTML layout. After editing images,
use [`epub merge-images`](epub#epub-merge-images) and then
[`packepub`](packing-utilities#packepub) to build a new EPUB.

### PDF

PDF tools adjust page-box metadata in an existing PDF. Use [`pdf expand`](pdf#pdf-expand)
when you know the amount of space to reveal. Use [`pdf wide`](pdf#pdf-wide) to
detect pages whose visible box is much narrower than their `MediaBox`, which
is common with cropped two-page spreads. These commands do not rasterize or
redraw page content.

See [EPUB processing](epub) and [PDF processing](pdf) for command details and
examples.
