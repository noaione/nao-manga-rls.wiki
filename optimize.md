## `optimize` command

Optimize images with pingo.

`optimize` rewrites supported images in place using Pingo's lossless or
near-lossless optimization settings. Its optimization pass can strip metadata,
so run it before [`tag`](tag) if EXIF metadata must remain.
It does not rename files or create an archive.

```text
Usage: nmanga optimize [OPTIONS] FOLDER_PATH

Executable Path
  -pe, --pingo-exec TEXT  Path to the pingo executable (Default: pingo)

Arguments
  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -ax, --aggressive  (Default: False)
  -h, --help         Show this message and exit.
```

`--aggressive` trades quality for a smaller file: it selects `-jpgtype=1`
on alpha builds, and near-lossless `-q=97` for JPG or `-webp` mode for WEBP on
stable builds.

`--pingo-exec` sets the path to the pingo executable.

The command detects relevant images and applies opinionated optimization. The
flags depend on whether pingo reports itself as an alpha build:

- Alpha pingo: `-strip`, with `-s0` for JPG, `-sb` for PNG, and `-s9` for WEBP.
- Stable pingo: `-notime -lossless -s4`; `--aggressive` replaces `-lossless`
  with `-q=97` for JPG or with `-webp` for WEBP.

Run this before tagging images. Keep a backup if preserving existing metadata
or exact binary files matters.
