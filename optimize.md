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

`--aggressive` uses `-jpgtype=1` for JPEG files.

`--pingo-exec` sets the path to the pingo executable.

Command detects relevant images and applies opinionated optimization:

- JPG: `-s0 -strip`, plus `-jpgtype=1` with `--aggressive`.
- PNG: `-sb -strip`.
- WEBP: `-s9 -strip`.

Run this before tagging images. Keep a backup if preserving existing metadata
or exact binary files matters.
