## PDF processing commands

Adjusts PDF page-box metadata and writes a new PDF. Page content is not re-rasterized or cropped.

PDF pages have several boxes: `MediaBox` (full physical page), `CropBox` (what viewers normally show), and `BleedBox`/`TrimBox`/`ArtBox` for print boundaries; both commands use `CropBox` by default, and `--box` selects another.

```text
Usage: nmanga pdf [OPTIONS] COMMAND [ARGS]...

  PDF operation toolsets

Commands
  expand  Expand a PDF page bounding box by a fixed amount and write a new PDF
  wide    Detect spread pages cropped down to a fraction of the MediaBox and expand the box back out
```

- `expand` — you know how much to reveal and want the same amount on selected pages.
- `wide` — detect cropped two-page spreads from the selected box vs. `MediaBox` and expand them.

Both read a `.pdf` and require `-o`; the input is untouched unless the output path is the input path and `--force` is given. Page selectors are one-based: `1`, `1,3`, `2-5`, `odd`, `even`, `odd,10-12`.

### `pdf expand`

Increases the selected page box by an explicit amount. Only box coordinates change: content is not scaled, redrawn, or moved, and artwork outside the old box becomes visible.

`--expand` takes top, right, bottom, left order; 1–4 numbers as a CSS-like shorthand:

| Value | Applied expansion |
| --- | --- |
| `10` | 10 points on every side |
| `10/20` | 10 points top and bottom; 20 points left and right |
| `10/20/30` | 10 points top; 20 points left and right; 30 points bottom |
| `10/20/30/40` | 10, 20, 30, and 40 points top, right, bottom, and left |

One inch is 72 PDF points. The selected box is inherited from a parent page when needed; otherwise it falls back to the page's `MediaBox`. Use `--box crop` for a scan whose visible area is too small; pick another box only when your next tool consumes it.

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

```sh
nmanga pdf expand input.pdf -o expanded.pdf -e 18
```

### `pdf wide`

Automatic repair for pages that look like one side of a two-page spread while the `MediaBox` still contains the full spread. A page qualifies when:

```text
MediaBox width > selected box width × factor
```

- Qualifying pages get the selected box expanded horizontally; vertical coordinates are unchanged.
- `--side right` (default) infers the reveal from the visible left margin; `--side left` mirrors it.
- `--factor` defaults to `2.0`: the box must be under half the `MediaBox` width. Lower values detect more pages; higher values only extreme crops.
- `--box` controls both the comparison and the expansion. If no pages qualify, an output copy is still written and no wide pages are reported.
- It does not inspect artwork, OCR, or image content — review detected pages before a final release.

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

```sh
nmanga pdf wide input.pdf -o widened.pdf
nmanga pdf wide input.pdf -o widened-even.pdf --factor 2.5 --pages even
```
