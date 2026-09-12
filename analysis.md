## Analysis commands

Analysis commands inspect images and report findings without being a general
processing pipeline. They are useful before choosing a conversion or cleanup
step:

- `analyze-peaks` measures black and white histogram peaks used by autolevel
  processing and writes `<folder>_autolevel.json` in the current working
  directory.
- `analyze-shades` reports significant gray shades and the nearest useful bit
  depth. It is experimental and prints results instead of writing converted
  images.
- `identify-quality` scans JPEG quality levels and recommends a Waifu2x
  denoise level. It creates a JSON report but does not denoise anything.

Use `analyze-peaks` when tuning level correction, `analyze-shades` when
deciding whether posterization is safe, and `identify-quality` when screening
a release for possible JPEG damage or denoising candidates.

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
                                The number of threads to use for processing
                                (Default: 6)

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

### `identify-quality`

Find images that may benefit from denoising with Waifu2x-TensorRT.

This command examines JPEG files only. ImageMagick supplies each file's JPEG
quality estimate, and the command writes a uniquely named `*_identified.json`
report in the current working directory. It also prints a quality distribution
and a recommended denoise level from `0` through `3`. Use the result to choose
`denoise --denoise-level`; running this command alone does not modify images.

```text
Usage: nmanga identify-quality [OPTIONS] FOLDER_PATH

  Identify images that may benefit from denoising using Waifu2x-TensorRT

Executable Path
  -me, --magick-exec TEXT  Path to the magick executable (Default: magick)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```
