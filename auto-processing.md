## Automatic processing commands

### `autolevel`

Adjust image levels with ImageMagick using histogram peak analysis.

```text
Usage: nmanga autolevel [OPTIONS] FOLDER_PATH

  Automatically adjust the levels of images in a directory using ImageMagick

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          Number of processing threads (Default: 6)

Executable Path
  -me, --magick-exec TEXT  Path to magick executable (Default: magick)

Arguments
  FOLDER_PATH  (Required)

Options
  -ul, --upper-limit INTEGER RANGE 1<=x<=255
                          Upper limit for finding local peaks (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0
                          Minimum percentage of pixels for a valid peak
                          (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0
                          Minimum prominence relative to nearby shades for a
                          peak.
  -po, --peak-offset INTEGER RANGE -100<=x<=100
                          Offset added to detected black-level percentage
                          (Default: 0)
  -f, --format [auto|png|jpg]
                          Output image format; `auto` detects input format
                          (Default: auto)
  --no-white              Do not adjust white level, only black level
  --legacy                Use legacy autolevel analysis
  -h, --help              Show this message and exit.
```

### `autolevel2`

Experimental Pillow-based level adjustment.

```text
Usage: nmanga autolevel2 [OPTIONS] FOLDER_PATH

  Automatically adjust the levels of images in a directory using Pillow (experimental)

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          Number of processing threads (Default: 6)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given

Arguments
  FOLDER_PATH  (Required)

Options
  -ul, --upper-limit INTEGER RANGE 1<=x<=255
                          Upper limit for finding local peaks (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0
                          Minimum percentage of pixels for a valid peak
                          (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0
                          Minimum prominence relative to nearby shades for a
                          peak.
  -po, --peak-offset INTEGER RANGE -100<=x<=100
                          Offset added to detected black-level percentage
                          (Default: 0)
  -gr, --force-gray       Force non-autoleveled images to grayscale
  -kc, --keep-colorspace  Keep original colorspace instead of converting to grayscale
  -f, --format [png|jpg]  Output image format (Default: png)
  --no-white              Do not adjust white level, only black level
  --legacy                Use legacy autolevel analysis
  -h, --help              Show this message and exit.
```

### `autoposterize`

Experimental Pillow-based analysis and posterization to an optimal bit depth.

```text
Usage: nmanga autoposterize [OPTIONS] FOLDER_PATH

  (Experimental) Analyze and posterize images to optimal bit depth using Pillow

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          Number of processing threads (Default: 6)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given

Arguments
  FOLDER_PATH  (Required)

Options
  -th, --threshold FLOAT RANGE 0.0<=x<=100.0
                          Threshold percentage for significant shades
                          (Default: 0.01)
  -pm, --palette-mode     Use palette mode instead of direct color mapping;
                          may produce better results
  -h, --help              Show this message and exit.
```
