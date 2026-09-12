## Analysis commands

### `analyze-peaks`

Analyze image histograms and write peak-level results to a JSON file.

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
