## Automatic processing commands

These commands apply automatic image analysis rather than requiring explicit
black and white levels for every image. The implementations differ:

- `autolevel2` uses Pillow for both analysis and conversion and is the preferred
  option for most workflows. It is much faster than the ImageMagick path and,
  in project testing, produces results that look nearly identical.
- `autolevel` uses ImageMagick for image conversion and remains useful when
  matching the established ImageMagick pipeline or comparing output.
- `autoposterize` chooses a bit depth from the shades present in each image and
  writes PNG output. It copies images that do not need posterization.

All three commands write to a separate output directory. Use `analyze-peaks`
when you want to inspect the level decisions without processing files.

### `autolevel`

Adjust image levels with ImageMagick using histogram peak analysis.

`autolevel` analyzes each image, writes diagnostic data to
`autolevel_debug.json` in the current working directory, and asks for
confirmation before applying changes. Images whose levels do not need
adjustment are copied to the output. Processed images use the requested
`--format`; `auto` preserves the input format, while `--no-white` changes only
the black level. Use [`autolevel2`](#autolevel2) first unless ImageMagick
compatibility is specifically required.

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

`autolevel2` follows the same peak-based idea but performs conversion through
Pillow instead of ImageMagick. It is the preferred implementation because it
is substantially faster in practice while producing nearly identical-looking
output in project testing. It is useful when a Python-only path is needed or
when recursive folder processing is convenient. Without
`--keep-colorspace`, adjusted images are converted to grayscale; unchanged
images are copied unless `--force-gray` is used. PNG is the default output
format.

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

`autoposterize` examines the distribution of shades in each image and selects
an appropriate bit depth instead of applying one fixed value to every file.
Images are always written as PNG. `--palette-mode` uses Pillow palette mapping
and may produce better results for some artwork, at the cost of different
color mapping behavior. A threshold of `0.01` is used by default to decide
which shades are significant.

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
