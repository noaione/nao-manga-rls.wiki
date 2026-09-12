## Image utility commands

### `forcegray`

Convert images to grayscale with ImageMagick.

```text
Usage: nmanga forcegray [OPTIONS] FOLDER_PATH

  Force convert all images in a directory to grayscale using ImageMagick

Output Options
  -o, --output DIRECTORY  Output directory

Executable Path
  -me, --magick-exec TEXT  Path to magick executable (Default: magick)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          Number of processing threads (Default: 6)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `posterize`

Posterize images to a fixed bit depth with Pillow.

```text
Usage: nmanga posterize [OPTIONS] FOLDER_PATH

  Force posterize images to a specific bit depth using Pillow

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
  -b, --bits INTEGER RANGE 1<=x<=8
                          Target bit depth (1-8) (Default: 4)
  -ssim, --use-ssimulacra2
                          Try to detect and fix bad posterization using
                          VapourSynth
  -smin, --ssim-min FLOAT RANGE 0.0<=x<=100.0
                          Minimum SSIM score for an image to be considered
                          good (Default: 80.0)
  -h, --help              Show this message and exit.
```

### `rescale`

Resize images with a selected kernel and target mode.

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
                          Number of processing threads (Default: 6)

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

### `jpegify`

Convert images to JPEG with cjpegli.

```text
Usage: nmanga jpegify [OPTIONS] FOLDER_PATH

  Convert images to JPEG to save space

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Executable Path
  -cje, --cjpegli-exec TEXT  Path to cjpegli executable (Default: cjpegli)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          Number of processing threads (Default: 6)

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

```text
Usage: nmanga jxlify [OPTIONS] FOLDER_PATH

  Convert images to JXL to save space

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Executable Path
  -cjxe, --cjxl-exec TEXT  Path to cjxl executable (Default: cjxl)

Performance Options
  -t, --threads INTEGER RANGE x>0
                          Number of processing threads (Default: 6)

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

### `imops`

Image operations toolset.

```text
Usage: nmanga imops [OPTIONS] COMMAND [ARGS]...

  Image operations toolsets

Commands
  chop  Chop/crop images in a directory
```

#### `imops chop`

```text
Usage: nmanga imops chop [OPTIONS] FOLDER_PATH

  Chop/crop images in a directory

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given
  -f, --force             Force overwrite or move existing files

Performance Options
  -t, --threads INTEGER RANGE x>0
                          Number of processing threads (Default: 6)

Arguments
  FOLDER_PATH  (Required)

Options
  -tp, --top INTEGER RANGE x>=0     Pixels to remove from top (Default: 0)
  -bm, --bottom INTEGER RANGE x>=0  Pixels to remove from bottom (Default: 0)
  -lt, --left INTEGER RANGE x>=0    Pixels to remove from left (Default: 0)
  -rt, --right INTEGER RANGE x>=0   Pixels to remove from right (Default: 0)
  -h, --help                       Show this message and exit.
```
