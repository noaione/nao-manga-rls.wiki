## Automatic processing commands

These commands apply automatic image analysis rather than requiring explicit
black and white levels for every image. Four implementations are available:

- `autolevel3` runs the analysis and the leveling inside the VapourSynth
  `nimages` plugin, one clip per directory, and writes PNG output. It keeps
  colour pages in colour by default.
- `autolevel2` uses Pillow for both analysis and conversion and is the preferred
  option for most workflows. It is much faster than the ImageMagick path and,
  in project testing, produces results that look nearly identical.
- `autolevel` uses ImageMagick for image conversion and remains useful when
  matching the established ImageMagick pipeline or comparing output.
- `autoposterize` chooses a bit depth from the shades present in each image and
  writes PNG output. It copies images that do not need posterization.

All four commands write to a separate output directory. Use `analyze-peaks`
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
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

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
format. Add `--use-magick` to apply the detected levels with ImageMagick while
keeping Pillow's analysis.

```text
Usage: nmanga autolevel2 [OPTIONS] FOLDER_PATH

  Automatically adjust the levels of images in a directory using Pillow (experimental)

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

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
  -um, --use-magick       Use ImageMagick for level adjustment instead of Pillow
  -h, --help              Show this message and exit.
```

### `autolevel3`

Experimental VapourSynth level adjustment. The analysis and the leveling both
happen inside the `nimages` VapourSynth plugin, one clip per directory, and
VapourSynth schedules the pages across its own worker threads. The
`xyz.n4o.nimages` and `xyz.n4o.imgseqs` plugins must be installed.

Output is always PNG. `--color` is the default and writes every page in its own
colours; `--gray` writes one plane per page, a skipped page included. These two
modes replace the old `--keep-colorspace` and `--force-gray` pair, which are
gone along with `-f/--format`. A page whose levels do not need adjustment is
copied byte for byte when it is already in the chosen output mode, and
re-encoded from the analysed page when it is not.

```text
Usage: nmanga autolevel3 [OPTIONS] FOLDER_PATH

  Automatically adjust the levels of images in a directory using VapourSynth (experimental)

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Performance Options
  -p, --prefetch INTEGER RANGE x>=0
                          How many VapourSynth frames to decode ahead of the one
                          being processed, 0 disables it (Default: 16)
  -t, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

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
                          Offset added to the detected black level, as a code
                          value (Default: 0)
  --color / --gray        Write every page in its own colours (default), or
                          convert every page, a skipped one included, to
                          grayscale (Default: --color)
  --no-white              Do not adjust white level, only black level
  --cache INTEGER RANGE 64<=x<=8192
                          VapourSynth frame cache in MiB (Default: 512)
  --gpu                   Run the analysis and the leveling on the GPU; needs
                          vapoursynth-nimages 0.2.1 or newer and a Vulkan 1.4
                          device, and fails instead of falling back
  -h, --help              Show this message and exit.
```

`--peak-offset` is a code value added to the detected black level here, unlike
`autolevel` and `autolevel2` where the same option is a percentage.
`--prefetch` sizes the decoder lookahead, and `--threads` is the number of open
PNG write requests, not Python worker threads. `--gpu` is off by default; with a
host decoder and a host writer it costs an upload and a download per page. When
the plugin or a Vulkan 1.4 device is missing, the flag fails instead of falling
back to the host.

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
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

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
