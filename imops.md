## Image operations commands

`imops` contains image operations that do not fit the main conversion commands.

```text
Usage: nmanga imops [OPTIONS] COMMAND [ARGS]...

  Image operations toolsets

Commands
  chop    Chop/crop images in a directory
  deblur  Deblur/sharpen images in a directory
  deblur2  Deblur/sharpen images in a directory using VapourSynth
```

### `imops chop`

Chops/crops images by removing pixels from selected edges. Writes output to a separate directory.

```text
Usage: nmanga imops chop [OPTIONS] FOLDER_PATH

  Chop/crop images in a directory

Output Options
  #  -o,--output  DIRECTORY  The output directory/file to save the results
                             (Required)

Input Options
  -r,--recursive  Recursively lookup in subdirectories (only when a folder is
                  given)
  -f,--force      Force overwrite or move existing files

Performance Options
  -t,--threads  INTEGER RANGE [x>0]  How many pages to process at once: worker
                                     threads for the Pillow paths, open PNG
                                     write requests for the VapourSynth ones
                                     (Default: half the CPU thread count)

Arguments
  #  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -tp,--top     INTEGER RANGE [x>=0]  (Default: 0)
  -bm,--bottom  INTEGER RANGE [x>=0]  (Default: 0)
  -lt,--left    INTEGER RANGE [x>=0]  (Default: 0)
  -rt,--right   INTEGER RANGE [x>=0]  (Default: 0)
  -h,--help                            Show this message and exit.
```

### `imops deblur`

Deblur or sharpen images with a CPU-based Pillow/NumPy operation. The source
images are left unchanged. Every processed image is written as a PNG using the
source filename stem, so `page-001.jpg` becomes `page-001.png` in the output
directory. Existing output files are skipped unless `--force` is supplied.

Use `--recursive` to process nested image folders. Recursive results are placed
under a matching subdirectory in the output directory.

Two methods are available:

- `deconv` performs iterative deconvolution and is the default. It can recover
  more detail, but takes longer and is more likely to create ringing when
  strength or overshoot is too high.
- `edge` uses an edge-masked unsharp mask. It is cheaper and more conservative
  when only fine edge sharpening is needed. `--iterations` has no effect in
  this mode.

```text
Usage: nmanga imops deblur [OPTIONS] FOLDER_PATH

  Deblur/sharpen images in a directory

Output Options
  -o,--output  DIRECTORY  The output directory/file to save the results
                          (Required)

Input Options
  -r,--recursive  Recursively lookup in subdirectories (only when a folder is
                  given)
  -f,--force      Force overwrite or move existing files

Performance Options
  -t,--threads  INTEGER RANGE [x>0]  How many pages to process at once: worker
                                     threads for the Pillow paths, open PNG
                                     write requests for the VapourSynth ones
                                     (Default: half the CPU thread count)

Arguments
  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -dm,--method      [deconv|edge]  Deblurring method (Default: deconv)
  -ra,--radius      FLOAT RANGE 0.1<=x<=10.0  Gaussian blur radius in pixels
                                             (Default: 0.8)
  -s,--strength     FLOAT RANGE 0.0<=x<=5.0  Correction strength
                                             (Default: 0.65 for deconv,
                                              0.85 for edge)
  -it,--iterations  INTEGER RANGE [x>=0]     Deconv refinement passes
                                             (Default: 6; ignored by edge)
  -et,--threshold   FLOAT RANGE 0.0<=x<=255.0  Edge threshold in 8-bit gray
                                               levels (Default: 2.0)
  -ov,--overshoot   FLOAT RANGE 0.0<=x<=255.0  Allowed overshoot in 8-bit
                                               levels (Default: 0.0)
  -h,--help         Show this message and exit.
```

Parameter guidance:

- `--radius` controls the scale of softness being corrected. Lower values
  target fine lines; higher values target coarser softness.
- `--strength` controls how strongly the correction is applied. Start with the
  default and raise it gradually.
- `--iterations` affects only `deconv`; higher values can recover more detail
  at the cost of processing time.
- `--threshold` controls which edges receive sharpening. Lower values include
  faint edges and texture; higher values focus on stronger edges.
- `--overshoot` permits values to exceed local extremes. It can look crisper,
  but non-zero values may introduce halos or ringing.

Examples:

```sh
# Default iterative deconvolution
nmanga imops deblur ./pages -o ./pages-deblurred

# Faster, conservative edge sharpening
nmanga imops deblur ./pages -o ./pages-sharpened --method edge --strength 0.85

# Process nested folders and replace existing PNG output
nmanga imops deblur ./releases -o ./processed --recursive --force
```

### `imops deblur2`

VapourSynth version of `deblur`. It takes the same `-dm/--method`,
`-ra/--radius`, `-s/--strength`, `-it/--iterations`, `-et/--threshold`, and
`-ov/--overshoot` controls as [`deblur`](#imops-deblur), with a wider
`--radius` range of `0.1`-`16.0`. Output is always PNG, and a 16-bit source is
written as a 16-bit PNG, so it no longer fails with an unsupported data type.
Existing output is skipped unless `--force` is given.

The sharpening runs inside the `nimages` VapourSynth plugin, one clip per
directory. `--prefetch` sizes the decoder lookahead, `--threads` bounds the
open PNG write requests rather than Python threads, and `--cache` sets the
frame cache size. Unlike the Pillow `deblur`, the colour planes are kept: only
the luma moves, and the change is carried onto R, G, and B as an equal offset.

```text
Usage: nmanga imops deblur2 [OPTIONS] FOLDER_PATH

  Deblur/sharpen images in a directory using VapourSynth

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
  -f, --force             Force overwrite or move existing files

Arguments
  FOLDER_PATH  (Required)

Options
  -dm, --method [deconv|edge]
                          Deblurring method (Default: deconv)
  -ra, --radius FLOAT RANGE 0.1<=x<=16.0
                          Gaussian blur radius in pixels (Default: 0.8)
  -s, --strength FLOAT RANGE 0.0<=x<=5.0
                          Correction strength (Default: 0.65 for deconv;
                          0.85 for edge)
  -it, --iterations INTEGER RANGE x>=0
                          Deconv refinement passes (Default: 6; ignored by edge)
  -et, --threshold FLOAT RANGE 0.0<=x<=255.0
                          Edge threshold in 8-bit gray levels (Default: 2.0)
  -ov, --overshoot FLOAT RANGE 0.0<=x<=255.0
                          Allowed overshoot in 8-bit levels (Default: 0.0)
  --cache INTEGER RANGE 64<=x<=8192
                          VapourSynth frame cache in MiB (Default: 512)
  -h, --help              Show this message and exit.
```

The `xyz.n4o.nimages` and `xyz.n4o.imgseqs` plugins are required.
