## Image operations commands

`imops` groups image operations that do not fit the conversion commands.

```text
Usage: nmanga imops [OPTIONS] COMMAND [ARGS]...

  Image operations toolsets

Commands
  chop     Chop/crop images in a directory
  deblur   Deblur/sharpen images in a directory
  deblur2  Deblur/sharpen images in a directory using VapourSynth

Options
  -h, --help  Show this message and exit.
```

### `imops chop`

Removes pixels from the named edges and writes to a separate output directory.

```text
Usage: nmanga imops chop [OPTIONS] FOLDER_PATH

  Chop/crop images in a directory

Options
  -o, --output DIRECTORY  Output directory (Required)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -tp, --top INTEGER RANGE x>=0  (Default: 0)
  -bm, --bottom INTEGER RANGE x>=0  (Default: 0)
  -lt, --left INTEGER RANGE x>=0  (Default: 0)
  -rt, --right INTEGER RANGE x>=0  (Default: 0)
  -h, --help  Show this message and exit.

Arguments
  PATH_OR_ARCHIVE FOLDER_PATH  (Required)
```

### `imops deblur`

CPU-based Pillow/NumPy sharpening; inputs are untouched. Output is PNG named
from the source stem (`page-001.jpg` → `page-001.png`); existing files are
skipped unless `--force`, and `--recursive` mirrors subfolders.

- `deconv` (default) recovers more detail but can ring with high strength or
  overshoot.
- `edge` is cheaper and more conservative; `--iterations` is ignored.

```text
Usage: nmanga imops deblur [OPTIONS] FOLDER_PATH

  Deblur/sharpen images in a directory

Options
  -o, --output DIRECTORY  Output directory (Required)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -dm, --method [deconv|edge]  Deblurring method (Default: deconv)
  -ra, --radius FLOAT RANGE 0.1<=x<=10.0  Gaussian blur radius in pixels (Default: 0.8)
  -s, --strength FLOAT RANGE 0.0<=x<=5.0  Correction strength (Default: 0.65 deconv, 0.85 edge)
  -it, --iterations INTEGER RANGE x>=0  Deconv refinement passes (Default: 6; ignored by edge)
  -et, --threshold FLOAT RANGE 0.0<=x<=255.0  Edge threshold in 8-bit gray levels (Default: 2.0)
  -ov, --overshoot FLOAT RANGE 0.0<=x<=255.0  Allowed overshoot in 8-bit levels (Default: 0.0)
  -h, --help  Show this message and exit.

Arguments
  PATH_OR_ARCHIVE FOLDER_PATH  (Required)
```

Parameter guidance:

- `--radius`: lower targets fine lines, higher targets coarse softness.
- `--strength`: start at the default and raise it gradually.
- `--threshold`/`--overshoot`: lower threshold includes faint edges; non-zero
  overshoot can halo.

```sh
nmanga imops deblur ./pages -o ./pages-deblurred
nmanga imops deblur ./pages -o ./pages-sharpened --method edge --strength 0.85
```

### `imops deblur2`

VapourSynth version: same controls, but `--radius` is 0.1–16.0 and output is
always PNG; a 16-bit source becomes a 16-bit PNG. Colour is kept: only luma
moves, with an equal offset applied to R, G and B. Existing files are skipped
unless `--force`. Requires `xyz.n4o.nimages` and `xyz.n4o.imgseqs`.

```text
Usage: nmanga imops deblur2 [OPTIONS] FOLDER_PATH

  Deblur/sharpen images in a directory using VapourSynth

Options
  -o, --output DIRECTORY  Output directory (Required)
  -p, --prefetch INTEGER RANGE x>=0  VapourSynth frames to decode ahead (Default: 16; 0 disables)
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -dm, --method [deconv|edge]  Deblurring method (Default: deconv)
  -ra, --radius FLOAT RANGE 0.1<=x<=16.0  Gaussian blur radius in pixels (Default: 0.8)
  -s, --strength FLOAT RANGE 0.0<=x<=5.0  Correction strength (Default: 0.65 deconv, 0.85 edge)
  -it, --iterations INTEGER RANGE x>=0  Deconv refinement passes (Default: 6; ignored by edge)
  -et, --threshold FLOAT RANGE 0.0<=x<=255.0  Edge threshold in 8-bit gray levels (Default: 2.0)
  -ov, --overshoot FLOAT RANGE 0.0<=x<=255.0  Allowed overshoot in 8-bit levels (Default: 0.0)
  --cache INTEGER RANGE 64<=x<=8192  VapourSynth frame cache in MiB (Default: 512)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```
