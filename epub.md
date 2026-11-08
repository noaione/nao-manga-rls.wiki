## EPUB processing commands

An EPUB is a ZIP of XHTML pages, an OPF package, a spine, and image assets. These commands work with two representations:

- `.epub` file: `extract` and `diff` accept this.
- Extracted EPUB directory: `render` and `merge-images` accept this.

`epub extract` writes an image-only directory, not a full extracted EPUB.

```text
Usage: nmanga epub [OPTIONS] COMMAND [ARGS]...

  EPUB operation toolsets

Commands
  diff          Compare two EPUB files and report differences
  extract       Extract all referenced images from an EPUB file
  merge-images  Merge replacement images into an extracted EPUB
  render        Render all pages from an EPUB file to a folder of images
```

Pick a command by job:

- `extract` — original image assets, no layout interpretation.
- `render` — one image per page as the EPUB displays it.
- `merge-images` — replace assets in an extracted EPUB; then [`packepub`](packing-utilities#packepub).
- `diff` — find whether two builds differ and where.

Common workflow:

```text
book.epub
    ├─ epub extract ──> source-images/
    └─ unzip / python -m zipfile -e ──> extracted-book/
                                           ├─ epub render
                                           ├─ edit package assets
                                           └─ epub merge-images ──> packepub
```

Create the extracted directory with Python's standard library:

```text
python -m zipfile -e book.epub extracted-book
```

`merge-images` matches replacement files by image stem, so sequential names from `epub extract` may need renaming to match the EPUB's asset names.

### `epub extract`

Copies image assets referenced by spine pages into a separate directory.

- Writes `i_0000.ext`, `i_0001.ext`, …; original extension and bytes are preserved where possible.
- Blank-image references become a blank image when dimensions can be taken from a previous image.
- Output is image-only: not an extracted EPUB package, and cannot be passed to `epub render`.
- Input must be an existing `.epub`; the output directory is created when needed.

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

```sh
nmanga epub extract -o extracted-images input.epub
```

### `epub merge-images`

Replaces image assets inside an extracted EPUB directory.

- Matches by filename stem, case-insensitively: `i_0007.jpg` matches an asset named `i_0007.png`; the replacement's extension becomes the new asset extension.
- Rewrites references in XHTML, SVG, CSS, and other supported text documents, so a changed extension or path still yields a valid EPUB.
- The replacement directory must not be the extracted EPUB directory.
- Ambiguous matches and unmatched manifests are errors, not guesses.
- Old assets stay by default; `--remove-originals` deletes an old asset after its references are rewritten.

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

```sh
nmanga epub merge-images extracted-book processed-images
nmanga packepub extracted-book -t "Example Manga" -s "Digital" -c nao
```

### `epub diff`

Compares two `.epub` archives without extracting them.

- Spine pages are matched by position, so inserting a page does not rename every later page; other entries are compared by path.
- Text entries (XHTML, CSS, OPF) print unified diffs; binaries compare hashes, and images also report pixel differences when possible.
- Page results: identical, changed markup, changed image, re-encoded but visually identical, added, removed.
- `dc:identifier`, `dc:date`, and `meta[property="dcterms:modified"]` are ignored by default; `--strict-metadata` compares them.
- Always exits `0`, even when differences exist — read the printed result, not the exit status.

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

```sh
nmanga epub diff release-old.epub release-new.epub
```

### `epub render`

Renders an extracted EPUB directory into one PNG per spine page.

- Image-only pages copy the source image; composed pages composite the rendered overlay onto the source image; pages without a usable image become blank PNGs.
- Preserves content `extract` cannot: SVG-based layout, text overlays, other XHTML composition.
- Output uses sequential names such as `i_0000.png` or `i_0000.jpg`; composed and blank pages are PNG, image-only pages keep their source extension.
- Accepts only an extracted EPUB directory — `input.epub` is rejected. It must still contain `META-INF/container.xml`, the OPF package, the spine XHTML files, and referenced assets.
- Autolevels the rendered overlay by default when NumPy is available; `--no-autolevel` keeps original levels, `--legacy` uses the older analysis. Without NumPy, rendering continues unleveled.
- `--default-w`/`--default-h` set the fallback viewport and blank-page size; they do not force page size when the page declares its own viewport.
- Playwright and its Chromium runtime are required; Chromium installs automatically when missing.

```text
Usage: nmanga epub render [OPTIONS] FOLDER_PATH

  Render all pages from an EPUB file to a folder of images

Output Options
  #  -o,--output  DIRECTORY  The output directory/file to save the results
                             (Required)

Arguments
  #  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  --default-w INTEGER RANGE x>0        The default width of the image (Required)
  --default-h INTEGER RANGE x>0        The default height of the image (Required)
  -ul, --upper-limit INTEGER RANGE 1<=x<=255
                                       Upper limit for finding local peaks
                                       (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0
                                       Minimum percentage of pixels for a
                                       valid peak (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0
                                       Minimum prominence relative to nearby
                                       shades for a peak.
  -po, --peak-offset INTEGER RANGE -100<=x<=100
                                       Offset added to the detected black
                                       level percentage (Default: 0)
  --legacy                             Use legacy autolevel analysis
  --no-autolevel                       Skip autolevel analysis
  -h, --help                           Show this message and exit.
```

```sh
nmanga epub render extracted-book -o rendered-pages --default-w 1600 --default-h 2400
```
