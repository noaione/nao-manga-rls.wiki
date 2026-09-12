## EPUB processing commands

EPUB operation toolset.

```text
Usage: nmanga epub [OPTIONS] COMMAND [ARGS]...

  EPUB operation toolsets

Commands
  diff          Compare two EPUB files and report differences
  extract       Extract all referenced images from an EPUB file
  merge-images  Merge replacement images into an extracted EPUB
  render        Render all pages from an EPUB file to a folder of images
```

### `epub extract`

Extracts all referenced images from an EPUB file.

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

### `epub merge-images`

Replaces images in an extracted EPUB directory with images from another directory.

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

### `epub diff`

Compares two EPUB files and reports differences.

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

### `epub render`

Renders EPUB pages to image files. The input folder is an extracted EPUB directory.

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
