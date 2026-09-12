## PDF processing commands

These commands modify PDF page-box metadata and write a new PDF. They do not
re-rasterize page content or crop image pixels. They are useful when a scan
contains more artwork than the visible page box currently exposes.

PDF pages can contain several rectangular boxes. The `MediaBox` describes the
full physical page area. The `CropBox` normally controls the area shown by a
viewer, while `BleedBox`, `TrimBox`, and `ArtBox` describe other print or
design boundaries. Both commands use `CropBox` by default; use `--box` when a
different boundary is the one that needs inspection or modification.

```text
Usage: nmanga pdf [OPTIONS] COMMAND [ARGS]...

  PDF operation toolsets

Commands
  expand  Expand a PDF page bounding box by a fixed amount and write a new PDF
  wide    Detect spread pages cropped down to a fraction of the MediaBox and expand the box back out
```

### Choosing between `expand` and `wide`

Use `expand` when you know how much space to reveal and want to apply the same
amount to selected pages. Use `wide` when pages may contain cropped-down
two-page spreads and you want nmanga to detect them from the relationship
between the selected box and the `MediaBox`.

Both commands read a `.pdf` file and require an output file. They leave the
input unchanged unless the output path is the same and `--force` is supplied.
Page selectors are one-based and accept values such as `1`, `1,3`, `2-5`,
`odd`, `even`, and `odd,10-12`.

### `pdf expand`

`expand` increases the selected page box by an explicit amount. It changes the
box coordinates only; it does not scale, redraw, or move the page content. If
the PDF contains artwork outside the current box, expanding the box makes that
artwork visible to readers and later conversion tools.

The `--expand` value uses top, right, bottom, left order and accepts one to
four numbers. The shorthand follows CSS conventions:

| Value | Applied expansion |
| --- | --- |
| `10` | 10 points on every side |
| `10/20` | 10 points top and bottom; 20 points left and right |
| `10/20/30` | 10 points top; 20 points left and right; 30 points bottom |
| `10/20/30/40` | 10, 20, 30, and 40 points top, right, bottom, and left |

One inch is 72 PDF points. The selected box is inherited from a parent page
when necessary; if it does not exist, nmanga falls back to the page's
`MediaBox`.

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

Examples:

```sh
# Reveal 18 points on every side of every page.
nmanga pdf expand input.pdf -o expanded.pdf -e 18

# Reveal more space on the right side of pages 1 through 5.
nmanga pdf expand input.pdf -o expanded-right.pdf -e 0/36/0/0 -p 1-5
```

`--box crop` is the normal choice for a scan whose visible area is too small.
Use `--box media`, `--box bleed`, `--box trim`, or `--box art` only when that
specific PDF boundary is the one consumed by your next tool. Existing output
files are rejected unless `--force` is supplied.

### `pdf wide`

`wide` is an automatic repair for pages that appear to be one side of a
two-page spread even though the PDF's `MediaBox` still contains the full
spread. For each selected page, nmanga compares the width of the selected
box with the width of the `MediaBox`:

```text
MediaBox width > selected box width × factor
```

Pages that meet this test are considered wide. The command expands the
selected box horizontally while keeping its vertical coordinates unchanged.
With the default `--side right`, it uses the visible left margin to infer how
far to reveal on the right. With `--side left`, it performs the mirrored
operation. Pages that do not meet the threshold remain unchanged.

This command is different from `expand`: it chooses pages automatically and
calculates the horizontal expansion from each page's existing boxes. It does
not inspect page artwork, OCR, or image content, so review its detected pages
before using the output as a final release.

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

Examples:

```sh
# Detect likely cropped spreads and reveal their right-hand side.
nmanga pdf wide input.pdf -o widened.pdf

# Use a stricter detection threshold and inspect only even pages.
nmanga pdf wide input.pdf -o widened-even.pdf --factor 2.5 --pages even

# Reveal the opposite side of a spread.
nmanga pdf wide input.pdf -o widened-left.pdf --side left
```

`--factor` defaults to `2.0`, so the selected box must be less than half the
`MediaBox` width to qualify. Lower values detect more pages; higher values
detect only more extreme crops. `--box` controls both the box used for the
comparison and the box expanded after detection. If no pages qualify, nmanga
writes an output copy and reports that no wide pages were detected.
