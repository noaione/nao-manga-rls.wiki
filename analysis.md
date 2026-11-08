## Analysis commands

The `Analyze` panel groups `analyze-peaks`, `analyze-shades`, `lookup`, and
`calc`. Analysis commands inspect images and report findings without being a
general processing pipeline, which makes them useful before choosing a
conversion or cleanup step. This page covers the two image-analysis commands;
see [lookup](lookup) and [calc](calc) for the others.

- `analyze-peaks` measures black and white histogram peaks used by autolevel
  processing and writes `<folder>_autolevel.json` in the current working
  directory.
- `analyze-shades` reports significant gray shades and the nearest useful bit
  depth. It is experimental and prints results instead of writing converted
  images.

Use `analyze-peaks` when tuning level correction and `analyze-shades` when
deciding whether posterization is safe. Use [lookup](lookup) to check image
modes, color pages, sizes, or broken files, and [calc](calc) to convert between
pixel resolution, physical page size, and DPI.

### `analyze-peaks`

Analyze image histograms and write peak-level results to a JSON file.

The JSON report contains one result per image, including the detected black
level, white level, gamma, and whether the image should be treated as grayscale.
`--no-white` limits the analysis to black-level adjustment, while `--legacy`
uses the older peak detector. The command is read-only with respect to the
input directory.

```text
Usage: nmanga analyze-peaks [OPTIONS] FOLDER_PATH

  Do a peak level analysis on images in a directory and output the results to a JSON file

Performance Options
  -t, --threads INTEGER RANGE x>0
                                How many pages to process at once: worker
                                threads for the Pillow paths, open PNG write
                                requests for the VapourSynth ones
                                (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -ul, --upper-limit INTEGER RANGE 1<=x<=255
                                Upper limit for finding local peaks in the
                                histogram (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0
                                Minimum percentage of pixels for a peak to be
                                considered valid (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0
                                Minimum prominence relative to nearby shades
                                to be considered a peak.
  -po, --peak-offset INTEGER RANGE -100<=x<=100
                                Offset to add to detected black-level
                                percentage (Default: 0)
  --no-white                    Do not adjust white level, only black level
  --legacy                      Use legacy autolevel analysis
  -h, --help                    Show this message and exit.
```

### `analyze-shades`

Experimental Pillow-based analysis of gray shades.

For each image, the command prints significant shades and the closest matching
bits-per-channel value. A threshold of `0.01` means a shade must account for
at least 0.01 percent of the image pixels to be reported. This command is an
inspection aid; it does not write posterized output.

```text
Usage: nmanga analyze-shades [OPTIONS] FOLDER_PATH

  (Experimental) Analyze and show the gray shades in images in a directory using Pillow

Arguments
  FOLDER_PATH  (Required)

Options
  -th, --threshold FLOAT RANGE 0.0<=x<=100.0
                                Threshold percentage for a shade to be
                                considered significant (0-100%) (Default: 0.01)
  -h, --help                    Show this message and exit.
```
