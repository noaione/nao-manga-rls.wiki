## Automatic processing commands

Apply automatic level or posterization changes to a separate output directory.
Four commands:

- `autolevel3` — VapourSynth, PNG output, colour by default.
- `autolevel2` — Pillow; preferred for most workflows.
- `autolevel` — ImageMagick; for pipeline compatibility.
- `autoposterize` — per-image bit depth from shade analysis.

Use `analyze-peaks` to inspect level decisions first.

### `autolevel`

ImageMagick level adjustment from histogram peaks. Writes
`autolevel_debug.json`, asks for confirmation, and copies pages that need no
adjustment. `--format auto` keeps the input format; `--no-white` changes only
black. Prefer [`autolevel2`](#autolevel2) unless you need the ImageMagick
pipeline.

```text
Usage: nmanga autolevel [OPTIONS] FOLDER_PATH

  Automatically adjust the levels of images in a directory using ImageMagick

Options
  -o, --output DIRECTORY  Output directory (Required)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -me, --magick-exec TEXT  Path to magick executable (Default: magick)
  -ul, --upper-limit INTEGER RANGE 1<=x<=255  Upper limit for finding local peaks (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0  Minimum percentage of pixels for a valid peak (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0  Minimum prominence relative to nearby shades for a peak
  -po, --peak-offset INTEGER RANGE -100<=x<=100  Offset added to the black-level percentage (Default: 0)
  -f, --format [auto|png|jpg]  Output image format; auto detects input (Default: auto)
  --no-white  Do not adjust white level, only black level
  --legacy  Use legacy autolevel analysis
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `autolevel2`

Pillow-based; faster than ImageMagick with near-identical output. Adjusted pages
become grayscale unless `--keep-colorspace`; unchanged pages are copied unless
`--force-gray`. `--use-magick` applies the levels with ImageMagick instead of
Pillow.

```text
Usage: nmanga autolevel2 [OPTIONS] FOLDER_PATH

  Automatically adjust the levels of images in a directory using Pillow (experimental)

Options
  -o, --output DIRECTORY  Output directory (Required)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -ul, --upper-limit INTEGER RANGE 1<=x<=255  Upper limit for finding local peaks (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0  Minimum percentage of pixels for a valid peak (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0  Minimum prominence relative to nearby shades for a peak
  -po, --peak-offset INTEGER RANGE -100<=x<=100  Offset added to the black-level percentage (Default: 0)
  -gr, --force-gray  Force non-autoleveled images to grayscale
  -kc, --keep-colorspace  Keep original colorspace instead of converting to grayscale
  -f, --format [png|jpg]  Output image format (Default: png)
  --no-white  Do not adjust white level, only black level
  --legacy  Use legacy autolevel analysis
  -um, --use-magick  Use ImageMagick for level adjustment instead of Pillow
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `autolevel3`

VapourSynth leveling; PNG only. `--color` (default) keeps each page's colour,
while `--gray` writes one plane, skipped pages included. Pages that need no
adjustment are copied byte-for-byte when already in the output mode and
re-encoded otherwise.
`--peak-offset` is a code value here, not a percentage. `--keep-colorspace`,
`--force-gray`, and `-f/--format` are gone. `--gpu` needs
`vapoursynth-nimages` 0.2.1+ and Vulkan 1.4 and fails instead of falling back.
Requires the `xyz.n4o.nimages` and `xyz.n4o.imgseqs` plugins.

```text
Usage: nmanga autolevel3 [OPTIONS] FOLDER_PATH

  Automatically adjust the levels of images in a directory using VapourSynth (experimental)

Options
  -o, --output DIRECTORY  Output directory (Required)
  -p, --prefetch INTEGER RANGE x>=0  VapourSynth frames to decode ahead (Default: 16; 0 disables)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -ul, --upper-limit INTEGER RANGE 1<=x<=255  Upper limit for finding local peaks (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0  Minimum percentage of pixels for a valid peak (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0  Minimum prominence relative to nearby shades for a peak
  -po, --peak-offset INTEGER RANGE -100<=x<=100  Offset added to the black level, as a code value (Default: 0)
  --color / --gray  Write in colour (default), or convert every page to grayscale (Default: --color)
  --no-white  Do not adjust white level, only black level
  --cache INTEGER RANGE 64<=x<=8192  VapourSynth frame cache in MiB (Default: 512)
  --gpu  Run analysis and leveling on the GPU; needs vapoursynth-nimages 0.2.1+ and Vulkan 1.4 (fails, no fallback)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `autoposterize`

Chooses a bit depth from each page's shade distribution; always writes PNG.
`--threshold` (0.01) decides significant shades; `--palette-mode` uses Pillow
palette mapping, which may suit some artwork better.

```text
Usage: nmanga autoposterize [OPTIONS] FOLDER_PATH

  (Experimental) Analyze and posterize images to optimal bit depth using Pillow

Options
  -o, --output DIRECTORY  Output directory (Required)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -th, --threshold FLOAT RANGE 0.0<=x<=100.0  Threshold percentage for significant shades (Default: 0.01)
  -pm, --palette-mode  Use palette mode instead of direct color mapping
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```
