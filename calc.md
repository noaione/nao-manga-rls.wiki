## `calc` command

`calc` converts between pixel resolution, physical page size, and DPI. It is a calculator only: it reads no files and writes none.

```text
Usage: nmanga calc [OPTIONS] COMMAND [ARGS]...

  Calculate image and book measurements

Options
  -h, --help  Show this message and exit.

Commands
  dpi   Calculate DPI from pixel resolution and physical page size
  size  Calculate pixel dimensions from DPI and physical page size
```

Both commands take a `PAGE_SIZE` of width x height and a unit: `in` (also `inch`/`inches`), `cm`, or `mm` (required). The `x` may also be `×` or `,`, and spaces around it are ignored. Every value must be greater than zero; `RESOLUTION` is whole pixels, while `DPI` may be fractional.

### `calc dpi`

Calculates horizontal and vertical DPI separately, rounded to two decimals.

```text
Usage: nmanga calc dpi [OPTIONS] RESOLUTION PAGE_SIZE

  Calculate DPI from pixel resolution and physical page size

Options
  -h, --help  Show this message and exit.

Arguments
  RESOLUTION  TEXT  Pixel width x height, for example 2400x3300 (Required)
  PAGE_SIZE   TEXT  Physical width x height followed by in, cm, or mm,
                    for example 5.83x8.27in (Required)
```

```sh
nmanga calc dpi 2400x3300 5.83x8.27in
```

### `calc size`

Calculates pixel dimensions from one `DPI` value or `width x height`, rounded to whole pixels.

```text
Usage: nmanga calc size [OPTIONS] DPI PAGE_SIZE

  Calculate pixel dimensions from DPI and physical page size

Options
  -h, --help  Show this message and exit.

Arguments
  DPI        TEXT  DPI as one value or width x height, for example 300 or
                   300x300 (Required)
  PAGE_SIZE  TEXT  Physical width x height followed by in, cm, or mm,
                   for example 5.83x8.27in (Required)
```

```sh
nmanga calc size 300 148x210mm
```
