## EPUB processing commands

An EPUB is a ZIP-based publication package. It normally contains XHTML page
documents, an OPF package document, a spine that defines reading order, and
image assets. These commands work with two different representations:

- An `.epub` file is the packaged archive. `extract` and `diff` accept this
  form.
- An extracted EPUB directory contains the same package files and folders on
  disk. `render` and `merge-images` accept this form.

The distinction matters: `extract` reads image files directly from the
archive, while `render` opens extracted XHTML pages in Chromium and produces
page images from their rendered layout. `epub extract` writes an image-only
directory; it does not create a full extracted EPUB directory.

```text
Usage: nmanga epub [OPTIONS] COMMAND [ARGS]...

  EPUB operation toolsets

Commands
  diff          Compare two EPUB files and report differences
  extract       Extract all referenced images from an EPUB file
  merge-images  Merge replacement images into an extracted EPUB
  render        Render all pages from an EPUB file to a folder of images
```

### Choosing a command

Use `extract` when you need the original image assets without interpreting the
HTML layout or converting the images. Use `render` when you need one image per
page as the EPUB displays it, including page composition and overlays. Use
`merge-images` to replace assets in an extracted EPUB, then use
[`packepub`](packing-utilities#packepub) to package the result again. Use
`diff` to inspect whether two EPUB builds differ and where those differences
occur.

A common workflow for inspecting and editing an EPUB is:

```text
book.epub
    ├─ epub extract ──> source-images/
    └─ unzip / python -m zipfile -e ──> extracted-book/
                                           ├─ epub render
                                           ├─ edit package assets
                                           └─ epub merge-images
                                                   └─ packepub ──> rebuilt-book.epub
```

To create the full extracted directory with Python's standard library:

```text
python -m zipfile -e book.epub extracted-book
```

Then render that directory:

```sh
nmanga epub render extracted-book -o rendered-pages --default-w 1600 --default-h 2400
```

When using `merge-images`, replacement filenames must match the stems of image
assets in the extracted EPUB manifest. The sequential names produced by
`epub extract` are useful for processing and comparison, but may need to be
renamed before they can be merged back into an EPUB whose assets use different
names.

### `epub extract`

`extract` copies image assets referenced by the EPUB's spine pages into a
separate output directory. It reads `META-INF/container.xml`, locates the OPF
package document, follows its spine order, and resolves image references in
the XHTML and SVG page content.

The extracted files are named sequentially as `i_0000.ext`, `i_0001.ext`, and
so on. The original file extension and image bytes are preserved where
possible. Special blank-image references are represented using a blank image
when the command has a previous image from which it can obtain dimensions.

`extract` does not launch a browser, apply CSS, combine overlays, rasterize
text, or rewrite the EPUB. It is the right command when you want to process
the source artwork itself.

```text
Usage: nmanga epub extract [OPTIONS] ARCHIVE_FILE

  Extract all referenced images from an EPUB file

Output Options
  #  -o,--output  DIRECTORY  The output directory/file to save the results
                             (Required)

Arguments
  #  PATH_OR_ARCHIVE  ARCHIVE_FILE  (Required)

Options
  -h, --help  Show this message and exit.
```

Example:

```sh
nmanga epub extract -o extracted-images input.epub
```

Input must be an existing `.epub` file. The output directory is created when
needed. The output contains only the referenced image sequence; it is not an
extracted EPUB package and cannot be passed to `epub render`.

### `epub merge-images`

`merge-images` replaces image assets inside an extracted EPUB directory. It
recursively scans the replacement directory and matches images by filename
stem, case-insensitively. For example, `i_0007.jpg` matches an EPUB asset named
`i_0007.png`; the replacement's extension becomes the new asset extension.

After copying each replacement, the command updates local references in the
package's XHTML, SVG, CSS, and other supported text documents. This keeps the
EPUB valid when a replacement uses a different extension or path. A
replacement directory must not be the same directory as the extracted EPUB.
Ambiguous matches and unmatched manifests are reported as errors instead of
being guessed.

By default, old image files remain in the extracted package. Add
`--remove-originals` to delete an old asset after all references have been
rewritten.

```text
Usage: nmanga epub merge-images [OPTIONS] EXTRACTED_FOLDER IMAGE_FOLDER

  Merge replacement images into an extracted EPUB

Arguments
  #  EXTRACTED_FOLDER  DIRECTORY  (Required)
  #  IMAGE_FOLDER      DIRECTORY  (Required)

Options
  --remove-originals  Delete the old image files after references are updated
  -h,--help           Show this message and exit.
```

Example:

```sh
nmanga epub merge-images extracted-book processed-images
nmanga packepub extracted-book -t "Example Manga" -s "Digital" -c nao
```

### `epub diff`

`diff` compares two `.epub` archives without extracting them permanently. It
matches spine pages by position, so inserting a page does not make every later
page appear renamed. It compares other archive entries by path.

For text entries such as XHTML, CSS, and OPF files, the command prints unified
diffs. For binary entries it compares hashes and, when possible, reports pixel
differences for images. Page results distinguish identical pages, changed page
markup, changed page images, re-encoded images that look identical, added
pages, and removed pages.

The OPF fields `dc:identifier`, `dc:date`, and
`meta[property="dcterms:modified"]` are ignored by default because they are
normally regenerated for each build. Use `--strict-metadata` when those fields
must be compared too. The command exits with status `0` when no differences
are found and status `1` when at least one difference exists, which makes it
useful in build or release checks.

```text
Usage: nmanga epub diff [OPTIONS] OLD_EPUB NEW_EPUB

  Compare two EPUB files and report differences

Arguments
  #  OLD_EPUB  FILE  (Required)
  #  NEW_EPUB  FILE  (Required)

Options
  --strict-metadata                          Include volatile OPF metadata
                                             (per-build timestamps) in the
                                             comparison
  -C,--context       INTEGER RANGE 0<=x<=20  Number of context lines around
                                             each change in unified diffs
                                             (Default: 3)
  -h,--help                                  Show this message and exit.
```

Examples:

```sh
nmanga epub diff release-old.epub release-new.epub
nmanga epub diff --strict-metadata -C 8 release-old.epub release-new.epub
```

### `epub render`

`render` converts an extracted EPUB directory into one PNG image per spine
page. It follows the EPUB spine, opens each XHTML page in Chromium through
Playwright, waits for images and fonts to load, and determines how the page's
image is positioned. For an image-only page, it can copy the source image
directly. For a composed page, it screenshots the page overlay and composites
that overlay onto the source image. Pages without a usable image become blank
PNG pages.

This is a page renderer, not a second way to unzip an EPUB. It can preserve
content that `extract` cannot represent as a standalone source asset, such as
SVG-based layout, text overlays, or other XHTML composition. Composed and blank
pages are written as PNG files. Image-only pages preserve their source
extension. All output files use sequential names such as `i_0000.png` or
`i_0000.jpg`.

`render` accepts only an extracted EPUB directory. Passing `input.epub` is
rejected. The directory must still contain files such as
`META-INF/container.xml`, the OPF package document, the spine XHTML files, and
their referenced assets.

The renderer performs autolevel analysis on the rendered overlay by default
when NumPy is available. Use `--no-autolevel` when the overlay must retain its
original levels. `--legacy` selects the older autolevel analysis. If NumPy is
not installed, rendering continues without leveling. Playwright and its
Chromium runtime are required; Chromium is installed automatically when the
Playwright executable is missing.

```text
Usage: nmanga epub render [OPTIONS] FOLDER_PATH

  Render all pages from an EPUB file to a folder of images

Output Options
  #  -o,--output  DIRECTORY  The output directory/file to save the results
                             (Required)

Arguments
  #  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  #  --default-w              INTEGER RANGE [x>0]      The default width of the
                                                       image (Required)
  #  --default-h              INTEGER RANGE [x>0]      The default height of
                                                       the image (Required)
     -ul,--upper-limit        INTEGER RANGE 1<=x<=255  The upper limit for
                                                       finding local peaks in
                                                       the histogram (Default:
                                                       60)
     -pmp,--peak-min-pct      FLOAT RANGE              The minimum percentage
                              0.0<=x<=100.0            of pixels for a peak to
                                                       be considered valid
                                                       (Default: 0.25)
     -ppm,--peak-prominence-  FLOAT RANGE              Minimum prominence
     pct                      0.0<=x<=100.0            relative to nearby
                                                       shades to be considered
                                                       a peak.
     -po,--peak-offset        INTEGER RANGE            The offset to add to the
                              -100<=x<=100             detected black level
                                                       percentage (Default: 0)
     --legacy                                          Use legacy autolevel
                                                       analysis
     --no-autolevel                                    Skip autolevel analysis
  -h,--help                                         Show this message and
                                                        exit.
```

Example:

```sh
nmanga epub render extracted-book -o rendered-pages --default-w 1600 --default-h 2400
```

`--default-w` and `--default-h` provide the fallback viewport and the size of
generated blank pages when an XHTML page does not declare its own viewport.
They do not force every page to that exact size when the page contains a
viewport declaration.
