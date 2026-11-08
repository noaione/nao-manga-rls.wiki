## `lookup` command

Lookup information from files or directories.

Lookup commands either report information or separate files for later
processing:

- `imagesize` reports the dimensions found inside an archive or folder and can
  recurse through multiple archives.
- `nongray` checks the image mode. Anything not in Pillow's `L` or `LA` modes
  is treated as non-grayscale and copied or moved to the output directory.
- `colorama` classifies image content with an OGSOV/OGSOX model and splits the
  detected color pages into a separate folder. A color model is required.
- `broken-images` verifies that Pillow can open and fully load each image. It
  only reports failures and does not delete them.

Use `nongray` for a fast image-mode check. Use `colorama` when RGB files may
still contain grayscale artwork and content-based detection is needed.

```text
Usage: nmanga lookup [OPTIONS] COMMAND [ARGS]...

  Lookup information from files or directories

Commands
  broken-images  Lookup for broken images inside a folder
  colorama       Find color images inside a folder, then split them into a separate folder
  imagesize      Lookup image sizes inside a manga archive or folder
  nongray        Lookup non-L/LA images inside a folder, then split them into a separate folder
```

### `lookup imagesize`

Groups images by width and height, then prints the number of images in each
group. With global verbose logging enabled, it also prints the filenames in
each group. It is useful for finding inconsistent page dimensions before
rescaling or packing. The argument is an archive file or a folder.

```text
Usage: nmanga lookup imagesize [OPTIONS] PATH_OR_ARCHIVE

  Lookup image sizes inside a manga archive or folder

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)

Arguments
  PATH_OR_ARCHIVE  PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `lookup nongray`

Find non-L/LA images and move them into a separate output folder.

This is a mode check, not a visual color detector. RGB or RGBA files are
classified as non-grayscale even when their three channels contain identical
values. By default files are copied; `--force` moves them and overwrites an
existing destination file. Recursive mode creates a corresponding output
subdirectory for each discovered folder.

```text
Usage: nmanga lookup nongray [OPTIONS] FOLDER_PATH

  Lookup non-L/LA images inside a folder, then split them into a separate folder

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)
  -f, --force      Force overwrite or move existing files

Performance Options
  -t, --threads INTEGER RANGE x>0
                    How many pages to process at once: worker threads for the
                    Pillow paths, open PNG write requests for the VapourSynth
                    ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `lookup colorama`

Find color images inside a folder and split them into a separate output
folder. The argument must be a folder; this command does not accept an archive.

A color model is always required. `--color-model` points at the OGSOV/OGSOX
weights or lookup file, and `--method` selects the implementation: `ogsov` and
`ogsox` run the Python detector, while `vs-ogsov` and `vs-ogsox` run the same
models through VapourSynth. The `ogsox` method additionally requires
`--classifier-model`.

Pass `--method` explicitly: the command's built-in default is not one of
the accepted choices, so omitting the option fails validation instead of
picking a method.

`--opt-fast` switches the Python detector to its faster feature computation and
only works with `ogsov` and `ogsox`. `--gpu` moves the VapourSynth methods to
the GPU and is only valid with the `vs-*` methods; `--threads` is likewise used
only by those methods, as the decode prefetch. `--force-gray` converts a page
that is detected as non-color but is still stored in a color mode; only lossless
PNG, BMP, and TIFF files are converted in place.

Detected color pages are copied to the output by default, or moved with
`--force`. Recursive mode creates a matching output subdirectory per folder.

```text
Usage: nmanga lookup colorama [OPTIONS] FOLDER_PATH

  Find color images inside a folder, then split them into a separate folder

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given
  -f, --force             Force overwrite or move existing files

Performance Options
  -t, --threads INTEGER RANGE x>0
                          How many pages to process at once: worker threads for
                          the Pillow paths, open PNG write requests for the
                          VapourSynth ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -clm, --color-model FILE
                          Path to the color model file for lookup (Required)
  -csm, --classifier-model FILE
                          Path to the classifier model file for lookup; only
                          used in ogsox mode
  -m, --method [ogsov|ogsox|vs-ogsov|vs-ogsox]
                          The method to use for lookup; vs-* uses VapourSynth
  --gpu                   Use GPU for VapourSynth processing; only works with
                          vs-* methods
  -fm, --opt-fast         Use the fast method for Python processing; only works
                          with ogsov and ogsox methods
  -gr, --force-gray       Force convert all images to grayscale for image that
                          is detected as non-color and is not gray yet
  -h, --help              Show this message and exit.
```

### `lookup broken-images`

Find broken images inside a folder.

The command opens each image and calls `load()` so truncated or unreadable
files are caught rather than merely checking their filename extension. It
prints each failure and leaves all files in place, making it safe as a
preflight check before processing or packing.

```text
Usage: nmanga lookup broken-images [OPTIONS] FOLDER_PATH

  Lookup for broken images inside a folder

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)

Performance Options
  -t, --threads INTEGER RANGE x>0
                    How many pages to process at once: worker threads for the
                    Pillow paths, open PNG write requests for the VapourSynth
                    ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```
