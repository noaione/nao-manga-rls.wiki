## Image utility commands

These commands transform image pixels or encoding. Most write to a required
output directory, so the source directory remains available for comparison.
The main choices are:

- `forcegray` converts every image to grayscale PNG and, when run in place,
  moves originals into `backup`.
- `posterize` reduces every image to one fixed bit depth; `posterize2` does
  the same through VapourSynth and can instead pick the least degraded depth
  per page; `autoposterize` in [automatic processing](auto-processing)
  chooses the depth per image.
- `rescale` changes dimensions and requires a resize kernel plus a target mode.
  `rescale2` takes two kernels so color and gray pages can be resampled
  differently.
- `jpegify` and `jxlify` change image encoding to save space. They are not
  interchangeable quality controls: JPEG uses a quality percentage, while
  JPEG XL defaults to visual distance and also exposes encoder effort.
- `mixmatch` combines matching image names from two directories into a new
  directory.

### `forcegray`

Convert images to grayscale with ImageMagick.

`forcegray` disables alpha and converts every discovered image to grayscale
PNG. If `--output` is omitted, it writes the PNG beside the source and moves
the original files into `<input>/backup`; supplying a different output keeps
the originals where they are. This is useful for normalizing RGB files that
contain only monochrome artwork.

```text
Usage: nmanga forcegray [OPTIONS] FOLDER_PATH

  Force convert all images in a directory to grayscale using ImageMagick

Output Options
  -o, --output DIRECTORY  Output directory

Executable Path
  -me, --magick-exec TEXT  Path to magick executable (Default: magick)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `posterize`

Posterize images to a fixed bit depth with Pillow.

`posterize` maps each image to the requested number of bits per channel and
always writes PNG output. `--method` selects the `even` mapping or `lloyd`
(the default). Lower values reduce file size and shade count but can
introduce banding. With `--use-ssimulacra2`, VapourSynth scores each
posterized result and the source page is copied instead when the score falls
below `--ssim-min` (default `80.0`).

```text
Usage: nmanga posterize [OPTIONS] FOLDER_PATH

  Force posterize images to a specific bit depth using Pillow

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
  -b, --bits INTEGER RANGE 1<=x<=8
                          Target bit depth (1-8) (Default: 4)
  -m, --method [even|lloyd]
                          Posterization method (Default: lloyd)
  -ssim, --use-ssimulacra2
                          Try to detect and fix bad posterization using
                          VapourSynth
  -smin, --ssim-min FLOAT RANGE 0.0<=x<=100.0
                          Minimum SSIM score for an image to be considered
                          good (Default: 80.0)
  -h, --help              Show this message and exit.
```

### `posterize2`

VapourSynth posterization with optional metric-guided bit-depth selection.

`posterize2` always writes PNG output. `--bits` is the candidate set: one
depth posterizes every page to it, while several depths (`2-5`, `2,3,4`, or
a mix such as `1-2,4`) are scored and the least degraded passing depth is kept
per page. When no candidate passes the thresholds the source page is copied
unchanged, so a degraded page never reaches the output. A single depth with
`--metrics` is the old single-depth gate; a single depth without metrics is a
fixed-depth posterize.

`--metrics` names the scorers (`ssimulacra2`, `butteraugli`, `cvvdp`) and
`--metric-min` overrides their thresholds with `metric=value` pairs. A metric
without a threshold is reported but does not decide. `--bits-policy` picks
between `fewest` bits that pass and the first one in the `order` given;
without it, a comma list keeps the order you typed and a range means fewest
bits. `--chunk` sizes how many pages have their candidates scored and written
together.

```text
Usage: nmanga posterize2 [OPTIONS] FOLDER_PATH

  Force posterize images to a specific bit depth using VapourSynth (experimental)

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
  -b, --bits TEXT         Bit depth (1-8), or several to choose between, e.g.
                          2-5 or 2,3,4 (Default: 4)
  -m, --method [even|lloyd]
                          Posterization method (Default: lloyd)
  --metrics TEXT          Comma separated metrics to score the candidates with,
                          e.g. ssimulacra2,butteraugli
  --metric-min TEXT       Per metric thresholds, e.g.
                          ssimulacra2=80,butteraugli=1. A metric with no
                          threshold is reported but never decides.
  --bits-policy [fewest|order]
                          How a passing candidate is picked: fewest bits that
                          passes, or the first one in the order given
  --chunk INTEGER RANGE 1<=x<=512
                          Pages whose candidates are scored and written
                          together, sized against the frame cache (Default: 16)
  --cache INTEGER RANGE 64<=x<=8192
                          VapourSynth frame cache in MiB (Default: 512)
  --gpu                   Run the posterize passes on the GPU; needs
                          vapoursynth-nimages 0.2.1 or newer and a Vulkan 1.4
                          device, and fails loudly instead of falling back
  -h, --help              Show this message and exit.
```

`--gpu` needs `vapoursynth-nimages` 0.2.1 or newer and a Vulkan 1.4 device; the
plugin refuses at node creation rather than silently using the host. The
`xyz.n4o.nimages` and `xyz.n4o.imgseqs` plugins are required, and scoring with
`--metrics` additionally needs `com.lumen.vship`.

### `rescale`

Resize images with a selected kernel and target mode.

`rescale` requires a kernel and either a factor or target dimensions. `Exact`
uses both width and height as fixed dimensions, `Width` or `Height` preserves
the other dimension, `Fit` fits within the supplied bounds, and `Multiply`
uses a scale factor. `Lanczos` is a common high-quality choice; `Nearest` is
useful when preserving hard-edged pixel art matters more than smoothness.

```text
Usage: nmanga rescale [OPTIONS] FOLDER_PATH

  Rescale images in a directory using various algorithms.

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given
  -f, --force             Force overwrite or move existing files

Performance Options
  -th, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -k, --kernel [Nearest|Box|Bicubic|Bilinear|CatmullRom|Mitchell|Gaussian|Lanczos|LanczosSharp|Hamming|Hanning|Hermite|Blackman|Quadratic|Jinc|Sinc|SincFast|Kaiser|Welsh|Parzen|Bohman|Bartlett|Lagrange|Robidoux|RobidouxSharp|Cosine|Spline]
                          Rescaling kernel (Required)
  -fr, --factor INT_OR_FLOAT
                          Scaling factor, such as `2` for 2x upscaling
  -w, --width INTEGER RANGE x>0
                          Target width
  -ht, --height INTEGER RANGE x>0
                          Target height
  -m, --mode [Exact|Height|Width|Fit|Multiply]
                          Resizing mode when width and height are specified
                          (Default: fit)
  -a, --param-a INT_OR_FLOAT
                          Additional kernel parameter A, such as Lanczos taps
                          or bicubic `a`
  -b, --param-b INT_OR_FLOAT
                          Additional kernel parameter B, such as bicubic `b`
                          or Lanczos blur
  -h, --help              Show this message and exit.
```

Use the required `--kernel` plus a factor or target dimensions as appropriate for the selected mode.

### `rescale2`

Resize colour and gray pages with separate kernels.

`rescale2` uses the same factor/width/height/mode options as
[`rescale`](#rescale), but requires both `--color-kernel` and `--gray-kernel`.
Pages are classified as gray or colour before resizing and use the matching
kernel; each kernel also has its own optional `param-a`/`param-b` pair. Like
`rescale`, it writes PNG and skips existing output unless `--force` is given.

```text
Usage: nmanga rescale2 [OPTIONS] FOLDER_PATH

  Rescale images using separate kernels for color and gray pages.

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given
  -f, --force             Force overwrite or move existing files

Performance Options
  -th, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -ck, --color-kernel [Nearest|Box|Bicubic|Bilinear|CatmullRom|Mitchell|Gaussian|Lanczos|LanczosSharp|Hamming|Hanning|Hermite|Blackman|Quadratic|Jinc|Sinc|SincFast|Kaiser|Welsh|Parzen|Bohman|Bartlett|Lagrange|Robidoux|RobidouxSharp|Cosine|Spline]
                          Resampling kernel for colour pages (Required)
  -gk, --gray-kernel [Nearest|Box|Bicubic|Bilinear|CatmullRom|Mitchell|Gaussian|Lanczos|LanczosSharp|Hamming|Hanning|Hermite|Blackman|Quadratic|Jinc|Sinc|SincFast|Kaiser|Welsh|Parzen|Bohman|Bartlett|Lagrange|Robidoux|RobidouxSharp|Cosine|Spline]
                          Resampling kernel for gray pages (Required)
  -fr, --factor INT_OR_FLOAT
                          Scaling factor, such as `2` for 2x upscaling
  -w, --width INTEGER RANGE x>0
                          Target width
  -ht, --height INTEGER RANGE x>0
                          Target height
  -m, --mode [Exact|Height|Width|Fit|Multiply]
                          Resizing mode when width and height are specified
                          (Default: fit)
  -ca, --color-param-a INT_OR_FLOAT
                          Additional parameter A for the colour-page kernel
  -cb, --color-param-b INT_OR_FLOAT
                          Additional parameter B for the colour-page kernel
  -ga, --gray-param-a INT_OR_FLOAT
                          Additional parameter A for the gray-page kernel
  -gb, --gray-param-b INT_OR_FLOAT
                          Additional parameter B for the gray-page kernel
  -h, --help              Show this message and exit.
```

### `jpegify`

Convert images to JPEG with cjpegli.

`jpegify` creates JPEG files with the same base names in the output directory.
Quality `98` is the default and is suitable when reducing size while keeping
high visual quality. Because JPEG is lossy and does not preserve alpha, review
transparent or line-art pages before replacing the originals.

```text
Usage: nmanga jpegify [OPTIONS] FOLDER_PATH

  Convert images to JPEG to save space

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Executable Path
  -cje, --cjpegli-exec TEXT  Path to cjpegli executable (Default: cjpegli)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given
  -f, --force             Force overwrite or move existing files

Arguments
  FOLDER_PATH  (Required)

Options
  -q, --quality INTEGER RANGE 1<=x<=100
                          Output JPEG quality (1-100) (Default: 98)
  -h, --help              Show this message and exit.
```

### `jxlify`

Convert images to JPEG XL with `cjxl`.

`jxlify` creates `.jxl` files with the same base names. By default it uses
`--distance 1.0`, which is intended to be visually lossless; `--quality` and
`--distance` are mutually exclusive. Higher `--effort` values spend more CPU
time to reduce output size at the same quality target.

```text
Usage: nmanga jxlify [OPTIONS] FOLDER_PATH

  Convert images to JXL to save space

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Executable Path
  -cjxe, --cjxl-exec TEXT  Path to cjxl executable (Default: cjxl)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given
  -f, --force             Force overwrite or move existing files

Arguments
  FOLDER_PATH  (Required)

Options
  -q, --quality INTEGER RANGE 1<=x<=100
                          Output JXL quality (1-100)
  -d, --distance FLOAT RANGE 0.0<=x<=25.0
                          Target visual distance in JND units. `1.0` is
                          visually lossless and takes priority over quality
                          (Default: 1.0)
  -e, --effort INTEGER RANGE 1<=x<=10
                          More computation can produce smaller output at the
                          same quality (Default: 9)
  -h, --help              Show this message and exit.
```

`--quality` and `--distance` are mutually exclusive. `--distance` is the default path.

### `mixmatch`

Mix and match images from two directories.

`mixmatch` pairs the sorted image lists from both input directories, requires
matching filename stems, and copies the smaller file from each pair to the
output directory. Use it when two encodes contain the same pages and you want
to keep the smaller file per page. Name mismatches are skipped and neither
input directory is modified.

```text
Usage: nmanga mixmatch [OPTIONS] FOLDER_PATH FOLDER_PATH

  Mix and match images from two directories

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Arguments
  DIR_A  (Required)
  DIR_B  (Required)

Options
  -h, --help  Show this message and exit.
```
