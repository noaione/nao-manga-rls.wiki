## `calc` command

`calc` converts between pixel resolution, physical page size, and DPI. It is a
calculator only: it reads no files and writes none.

```text
Usage: nmanga calc [OPTIONS] COMMAND [ARGS]...

  Calculate image and book measurements

Options
  -h, --help  Show this message and exit.

Commands
  dpi   Calculate DPI from pixel resolution and physical page size
  size  Calculate pixel dimensions from DPI and physical page size
```

Both commands take a `PAGE_SIZE` as physical width x height followed by a unit:
`in` (also `inch` and `inches`), `cm`, or `mm`. The unit is required. The `x` in
both arguments can also be written as `×` or `,`, and spaces around it are
ignored. `RESOLUTION` in `calc dpi` must be whole pixels; `DPI` in `calc size`
may be fractional. Every dimension and DPI value must be greater than zero.

### `calc dpi`

Calculate the horizontal and vertical DPI of a pixel resolution at a physical
page size.

```text
Usage: nmanga calc dpi [OPTIONS] RESOLUTION PAGE_SIZE

  Calculate DPI from pixel resolution and physical page size

Arguments
  RESOLUTION  TEXT  Pixel width x height, for example 2400x3300 (Required)
  PAGE_SIZE   TEXT  Physical width x height followed by in, cm, or mm,
                    for example 5.83x8.27in (Required)

Options
  -h, --help  Show this message and exit.
```

Both axes are reported separately and rounded to two decimals:

```text
Horizontal DPI: 411.66
Vertical DPI:   399.03
```

```sh
# DPI of a 2400x3300 scan of a 5.83x8.27in page
nmanga calc dpi 2400x3300 5.83x8.27in
```

### `calc size`

Calculate image pixel dimensions from a DPI and a physical page size. `DPI` can
be one value used for both axes, or `width x height` when the axes differ.

```text
Usage: nmanga calc size [OPTIONS] DPI PAGE_SIZE

  Calculate pixel dimensions from DPI and physical page size

Arguments
  DPI        TEXT  DPI as one value or width x height, for example 300 or
                   300x300 (Required)
  PAGE_SIZE  TEXT  Physical width x height followed by in, cm, or mm,
                   for example 5.83x8.27in (Required)

Options
  -h, --help  Show this message and exit.
```

The result is one line, rounded to the nearest whole pixel:

```text
Image size: 1748x2480 px
```

```sh
# A5 (148x210mm) at 300 DPI
nmanga calc size 300 148x210mm

# A 5.83x8.27in page at 300 DPI
nmanga calc size 300 5.83x8.27in

# Different horizontal and vertical DPI
nmanga calc size 300x310 148x210mm
```
