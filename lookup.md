## `lookup` command

Lookup information from files or directories.

Lookup commands either report information or separate files for later
processing:

- `imagesize` reports the dimensions found inside an archive or folder and can
  recurse through multiple archives.
- `nongray` checks the image mode. Anything not in Pillow's `L` or `LA` modes
  is treated as non-grayscale and copied or moved to the output directory.
- `colorama` analyzes actual image content to find color pages. It can use the
  built-in detector or a supplied color model and may convert lossless images
  that are visually non-color but stored in a non-grayscale mode.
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
rescaling or packing.

```text
Usage: nmanga lookup imagesize [OPTIONS] PATH_OR_ARCHIVE_FILE

  Lookup image sizes inside a manga archive or folder

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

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
                    Number of processing threads (Default: 6)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `lookup colorama`

Find color images and move them into a separate output folder.

Without `--color-model`, the command uses nmanga's built-in color heuristic.
With `--color-model`, it uses the supplied OGSOV model; `--fast` changes feature
calculation to use more memory with similar accuracy. Detected color pages are
copied by default or moved with `--force`. Lossless files that are detected as
non-color but are not stored as grayscale may be converted to grayscale in
place.

```text
Usage: nmanga lookup colorama [OPTIONS] FOLDER_PATH

  Find color images inside a folder, then split them into a separate folder

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)
  -f, --force      Force overwrite or move existing files

Arguments
  FOLDER_PATH  (Required)

Options
  -cm, --color-model FILE  Path to color model file for lookup
  --fast                   Use faster image-feature computation; uses more memory
  -h, --help               Show this message and exit.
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
                    Number of processing threads (Default: 6)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```
