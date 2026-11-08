## Image utility commands

Transform pixels or encoding into a separate output directory; the source stays
in place. The key differences:

- `forcegray` normalizes to grayscale; in-place runs move originals to `backup`.
- `posterize` uses one fixed bit depth, `posterize2` can choose per page, and
  [autoposterize](auto-processing) picks from shade analysis.
- `rescale` uses one kernel; `rescale2` uses separate colour and gray kernels.
- `jpegify`/`jxlify` are lossy encoders; `mixmatch` keeps the smaller of two
  matching pages.

### `forcegray`

Converts every image to grayscale PNG and drops alpha. Without `--output` it
writes beside the source and moves originals to `<input>/backup`; with a
different output, originals stay.

```text
Usage: nmanga forcegray [OPTIONS] FOLDER_PATH

  Force convert all images in a directory to grayscale using ImageMagick

Options
  -o, --output DIRECTORY  Output directory
  -me, --magick-exec TEXT  Path to magick executable (Default: magick)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `posterize`

Maps every page to `--bits` and always writes PNG. `--method` picks `even` or
`lloyd` (default); lower bits shrink files but can band. With
`--use-ssimulacra2`, pages scoring below `--ssim-min` are copied from the
source instead.

```text
Usage: nmanga posterize [OPTIONS] FOLDER_PATH

  Force posterize images to a specific bit depth using Pillow

Options
  -o, --output DIRECTORY  Output directory (Required)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -b, --bits INTEGER RANGE 1<=x<=8  Target bit depth (Default: 4)
  -m, --method [even|lloyd]  Posterization method (Default: lloyd)
  -ssim, --use-ssimulacra2  Score with VapourSynth; failing pages are copied
  -smin, --ssim-min FLOAT RANGE 0.0<=x<=100.0  Minimum acceptable SSIM score (Default: 80.0)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `posterize2`

One depth posterizes every page; several (`2-5`, `2,3,4`, `1-2,4`) are scored
and the least degraded passing depth is kept per page. A page that passes
nothing is copied from the source, and a single depth with `--metrics` scores
only that depth. `--metrics` names the scorers
(`ssimulacra2`, `butteraugli`, `cvvdp`); `--metric-min` sets `metric=value`
thresholds; a metric without one is reported but never decides. Without
`--bits-policy`, a comma list keeps your order and a range means fewest bits.
Requires `xyz.n4o.nimages` and `xyz.n4o.imgseqs`, plus `com.lumen.vship` when
scoring.

```text
Usage: nmanga posterize2 [OPTIONS] FOLDER_PATH

  Force posterize images to a specific bit depth using VapourSynth (experimental)

Options
  -o, --output DIRECTORY  Output directory (Required)
  -p, --prefetch INTEGER RANGE x>=0  Frames to decode ahead (Default: 16; 0 disables)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -b, --bits TEXT  One depth (1-8) or several, e.g. 2-5 or 2,3,4 (Default: 4)
  -m, --method [even|lloyd]  Posterization method (Default: lloyd)
  --metrics TEXT  Comma separated metrics, e.g. ssimulacra2,butteraugli
  --metric-min TEXT  Per metric thresholds, e.g. ssimulacra2=80,butteraugli=1
  --bits-policy [fewest|order]  Fewest passing bits, or the first in the order given
  --chunk INTEGER RANGE 1<=x<=512  Pages scored and written together (Default: 16)
  --cache INTEGER RANGE 64<=x<=8192  VapourSynth frame cache in MiB (Default: 512)
  --gpu  Run posterize on the GPU; needs vapoursynth-nimages 0.2.1+ and Vulkan 1.4 (fails, no fallback)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `rescale`

Requires `--kernel` and either a factor or target dimensions. `Exact` fixes both
sides, `Width`/`Height` preserves the other, `Fit` fits inside the bounds, and
`Multiply` scales by the factor. `Lanczos` is a safe default for photos;
`Nearest` preserves pixel art.

```text
Usage: nmanga rescale [OPTIONS] FOLDER_PATH

  Rescale images in a directory using various algorithms.

Options
  -o, --output DIRECTORY  Output directory (Required)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -th, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -k, --kernel [Nearest|Box|Bicubic|Bilinear|CatmullRom|Mitchell|Gaussian|Lanczos|LanczosSharp|Hamming|Hanning|Hermite|Blackman|Quadratic|Jinc|Sinc|SincFast|Kaiser|Welsh|Parzen|Bohman|Bartlett|Lagrange|Robidoux|RobidouxSharp|Cosine|Spline]  Rescaling kernel (Required)
  -fr, --factor INT_OR_FLOAT  Scale factor, e.g. 2 for 2x
  -w, --width INTEGER RANGE x>0  Target width
  -ht, --height INTEGER RANGE x>0  Target height
  -m, --mode [Exact|Height|Width|Fit|Multiply]  Resizing mode when width and height are specified (Default: fit)
  -a, --param-a INT_OR_FLOAT  Kernel parameter A (e.g. Lanczos taps, bicubic a)
  -b, --param-b INT_OR_FLOAT  Kernel parameter B (e.g. bicubic b, Lanczos blur)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `rescale2`

Same target options as [`rescale`](#rescale), but both `--color-kernel` and
`--gray-kernel` are required; each has its own optional `param-a`/`param-b`.
Pages are classified as gray or colour and use the matching kernel. Writes PNG;
existing files are skipped unless `--force`.

```text
Usage: nmanga rescale2 [OPTIONS] FOLDER_PATH

  Rescale images using separate kernels for color and gray pages.

Options
  -o, --output DIRECTORY  Output directory (Required)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -th, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -ck, --color-kernel [Nearest|Box|Bicubic|Bilinear|CatmullRom|Mitchell|Gaussian|Lanczos|LanczosSharp|Hamming|Hanning|Hermite|Blackman|Quadratic|Jinc|Sinc|SincFast|Kaiser|Welsh|Parzen|Bohman|Bartlett|Lagrange|Robidoux|RobidouxSharp|Cosine|Spline]  Resampling kernel for colour pages (Required)
  -gk, --gray-kernel [Nearest|Box|Bicubic|Bilinear|CatmullRom|Mitchell|Gaussian|Lanczos|LanczosSharp|Hamming|Hanning|Hermite|Blackman|Quadratic|Jinc|Sinc|SincFast|Kaiser|Welsh|Parzen|Bohman|Bartlett|Lagrange|Robidoux|RobidouxSharp|Cosine|Spline]  Resampling kernel for gray pages (Required)
  -fr, --factor INT_OR_FLOAT  Scale factor, e.g. 2 for 2x
  -w, --width INTEGER RANGE x>0  Target width
  -ht, --height INTEGER RANGE x>0  Target height
  -m, --mode [Exact|Height|Width|Fit|Multiply]  Resizing mode when width and height are specified (Default: fit)
  -ca, --color-param-a INT_OR_FLOAT  Parameter A for the colour-page kernel
  -cb, --color-param-b INT_OR_FLOAT  Parameter B for the colour-page kernel
  -ga, --gray-param-a INT_OR_FLOAT  Parameter A for the gray-page kernel
  -gb, --gray-param-b INT_OR_FLOAT  Parameter B for the gray-page kernel
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `jpegify`

Writes JPEG with the same base names; `--quality` defaults to 98. JPEG is lossy
and drops alpha, so check transparent or line-art pages before replacing.

```text
Usage: nmanga jpegify [OPTIONS] FOLDER_PATH

  Convert images to JPEG to save space

Options
  -o, --output DIRECTORY  Output directory (Required)
  -cje, --cjpegli-exec TEXT  Path to cjpegli executable (Default: cjpegli)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -q, --quality INTEGER RANGE 1<=x<=100  Output JPEG quality (Default: 98)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `jxlify`

Writes `.jxl` with the same base names. `--distance 1.0` is the default and is
intended to be visually lossless; `--quality` and `--distance` are mutually
exclusive. Higher `--effort` spends more CPU for smaller files.

```text
Usage: nmanga jxlify [OPTIONS] FOLDER_PATH

  Convert images to JXL to save space

Options
  -o, --output DIRECTORY  Output directory (Required)
  -cjxe, --cjxl-exec TEXT  Path to cjxl executable (Default: cjxl)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -q, --quality INTEGER RANGE 1<=x<=100  Output JXL quality (1-100)
  -d, --distance FLOAT RANGE 0.0<=x<=25.0  Visual distance in JND; 1.0 is visually lossless (Default: 1.0)
  -e, --effort INTEGER RANGE 1<=x<=10  More computation for smaller output at the same quality (Default: 9)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `mixmatch`

Pairs the sorted image lists from two directories and copies the smaller file
per matching filename stem. Mismatches are skipped; neither input is modified.

```text
Usage: nmanga mixmatch [OPTIONS] FOLDER_PATH FOLDER_PATH

  Mix and match images from two directories

Options
  -o, --output DIRECTORY  Output directory (Required)
  -h, --help  Show this message and exit.

Arguments
  DIR_A  (Required)
  DIR_B  (Required)
```
