## Archive processing commands

### `epub`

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

#### `epub extract`

```text
Usage: nmanga epub extract [OPTIONS] ARCHIVE_FILE

  Extract all referenced images from an EPUB file

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Arguments
  ARCHIVE_FILE  (Required)

Options
  -h, --help  Show this message and exit.
```

#### `epub merge-images`

Merge replacement images into an extracted EPUB.

```text
Usage: nmanga epub merge-images [OPTIONS] EXTRACTED_FOLDER IMAGE_FOLDER

  Merge replacement images into an extracted EPUB

Arguments
  EXTRACTED_FOLDER  (Required)
  IMAGE_FOLDER      (Required)

Options
  --remove-originals  Delete old image files after references are updated
  -h, --help          Show this message and exit.
```

#### `epub diff`

Compare two EPUB files and report differences.

```text
Usage: nmanga epub diff [OPTIONS] OLD_EPUB NEW_EPUB

  Compare two EPUB files and report differences

Arguments
  OLD_EPUB  (Required)
  NEW_EPUB  (Required)

Options
  --strict-metadata             Include volatile OPF metadata, such as
                               per-build timestamps, in comparison
  -C, --context INTEGER RANGE 0<=x<=20
                               Context lines around unified-diff changes
                               (Default: 3)
  -h, --help                   Show this message and exit.
```

#### `epub render`

Render EPUB pages to image files.

```text
Usage: nmanga epub render [OPTIONS] FOLDER_PATH

  Render all pages from an EPUB file to a folder of images

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Arguments
  FOLDER_PATH  (Required)

Options
  --default-w INTEGER RANGE x>0  Default image width (Required)
  --default-h INTEGER RANGE x>0  Default image height (Required)
  -ul, --upper-limit INTEGER RANGE 1<=x<=255
                                Upper limit for finding local peaks (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0
                                Minimum percentage of pixels for a valid peak
                                (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0
                                Minimum prominence relative to nearby shades
                                for a peak
  -po, --peak-offset INTEGER RANGE -100<=x<=100
                                Offset added to detected black-level percentage
                                (Default: 0)
  --legacy                      Use legacy autolevel analysis
  --no-autolevel                Skip autolevel analysis
  -h, --help                    Show this message and exit.
```

### `pdf`

PDF operation toolset.

```text
Usage: nmanga pdf [OPTIONS] COMMAND [ARGS]...

  PDF operation toolsets

Commands
  expand  Expand a PDF page bounding box by a fixed amount and write a new PDF
  wide    Detect spread pages cropped down to a fraction of the MediaBox and expand the box back out
```

#### `pdf expand`

Expand selected PDF page boxes by a fixed amount.

```text
Usage: nmanga pdf expand [OPTIONS] ARCHIVE_FILE

  Expand a PDF page bounding box by a fixed amount and write a new PDF

Output Options
  -o, --output FILE  Output file (Required)

Expansion Options
  -e, --expand [x0 / y0 / x1 / y1]
                     Expansion in PDF points (72pt = 1 inch). Accepts 1 to 4
                     CSS-like values: `10`, `10/20`, `10/20/30`, or
                     `10/20/30/40`.

Input Options
  -p, --pages 1-5,10,odd,even,...
                     Pages to expand, such as `1`, `1,3`, `2-5`, `odd`,
                     `even`, or `odd,10-12` (default: all pages)
  -b, --box [crop|media|bleed|trim|art]
                     PDF box to expand (Default: crop)
  -f, --force         Force overwrite or move existing files

Arguments
  ARCHIVE_FILE  (Required)

Options
  -h, --help  Show this message and exit.
```

#### `pdf wide`

Detect spread pages cropped to a fraction of the MediaBox and expand them back out.

```text
Usage: nmanga pdf wide [OPTIONS] ARCHIVE_FILE

  Detect spread pages cropped down to a fraction of the MediaBox and expand the box back out

Output Options
  -o, --output FILE  Output file (Required)

Expansion Options
  -s, --side [left|right]       Side to expand toward (Default: right)
  -fc, --factor FLOAT RANGE x>1.0
                                A page is wide when MediaBox is at least this
                                many times wider than its box (Default: 2.0)

Input Options
  -p, --pages 1-5,10,odd,even,...
                                Pages to check, such as `1`, `1,3`, `2-5`,
                                `odd`, `even`, or `odd,10-12` (default: all pages)
  -b, --box [crop|media|bleed|trim|art]
                                PDF box to check and expand (Default: crop)
  -f, --force                   Force overwrite or move existing files

Arguments
  ARCHIVE_FILE  (Required)

Options
  -h, --help  Show this message and exit.
```
