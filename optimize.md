## `optimize` command

Optimize images in place with pingo. It does not rename files or create an
archive. Its pass can strip metadata, so run it before [`tag`](tag) when EXIF
must remain. Keep a backup when exact files matter.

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

- `--aggressive` trades quality for size: alpha builds use `-jpgtype=1`; stable
  builds drop `-lossless` for `-q=97` (JPG) or `-webp` (WEBP).
- Alpha pingo uses `-strip` (`-s0` for JPG, `-sb` for PNG, `-s9` for WEBP); stable
  pingo uses `-notime -lossless -s4`. `--pingo-exec` sets the pingo binary.
