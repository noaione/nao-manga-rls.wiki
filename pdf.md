## PDF processing commands

PDF operation toolset.

```text
Usage: nmanga pdf [OPTIONS] COMMAND [ARGS]...

  PDF operation toolsets

Commands
  expand  Expand a PDF page bounding box by a fixed amount and write a new PDF
  wide    Detect spread pages cropped down to a fraction of the MediaBox and expand the box back out
```

### `pdf expand`

Expands selected PDF page boxes by a fixed amount.

```text
Usage: nmanga pdf expand [OPTIONS] ARCHIVE_FILE

  Expand a PDF page bounding box by a fixed amount and write a new PDF

Output Options
  #  -o,--output  FILE  The output directory/file to save the results
                        (Required)

Expansion Options
  #  -e,--expand  [x0 / y0 / x1 / y1]  Amount to expand the box by, in PDF
                                       points (72pt = 1 inch). Accepts 1 to 4
                                       numbers as a CSS-like shorthand: `10`
                                       (all sides), `10/20` (top/bottom,
                                       left/right), `10/20/30` (top,
                                       left/right, bottom), or `10/20/30/40`
                                       (top, right, bottom, left) (Required)

Input Options
  -p,--pages  1-5,10,odd,even,...          Pages to expand, e.g. `1`, `1,3`,
                                          `2-5`, `odd`, `even`, `odd,10-12`
                                          (default: all pages)
  -b,--box    [crop|media|bleed|trim|art]  Which PDF box to expand (Default:
                                          crop)
  -f,--force                               Force overwrite or move existing
                                          files

Arguments
  #  PATH_OR_ARCHIVE  ARCHIVE_FILE  (Required)

Options
  -h, --help  Show this message and exit.
```

### `pdf wide`

Detects spread pages cropped to a fraction of the MediaBox and expands them back out.

```text
Usage: nmanga pdf wide [OPTIONS] ARCHIVE_FILE

  Detect spread pages cropped down to a fraction of the MediaBox and expand the box back out

Output Options
  #  -o,--output  FILE  The output directory/file to save the results
                        (Required)

Expansion Options
  -s,--side     [left|right]       Which side to expand towards on detected
                                  wide pages (Default: right)
  -fc,--factor  FLOAT RANGE x>1.0  A page is considered wide if its MediaBox is
                                  at least this many times wider than its box
                                  (Default: 2.0)

Input Options
  -p,--pages  1-5,10,odd,even,...          Pages to check, e.g. `1`, `1,3`,
                                          `2-5`, `odd`, `even`, `odd,10-12`
                                          (default: all pages)
  -b,--box    [crop|media|bleed|trim|art]  Which PDF box to check and expand
                                          (Default: crop)
  -f,--force                               Force overwrite or move existing
                                          files

Arguments
  #  PATH_OR_ARCHIVE  ARCHIVE_FILE  (Required)

Options
  -h, --help  Show this message and exit.
```
