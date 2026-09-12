## Release utility commands

### `rawtag`

Tag images with caller-provided metadata. Unlike `tag`, this does not build release metadata from volume, chapter, or publication options.

```text
Usage: nmanga rawtag [OPTIONS] FOLDER_PATH

  Tag images with provided metadata

Release Options
  -e, --email TEXT  Ripper email (Default: noaione@protonmail.ch)

Executable Path
  -ee, --exiftool-exec TEXT  Path to exiftool executable (Default: exiftool)

Performance Options
  -th, --threads INTEGER RANGE x>0
                            Number of processing threads (Default: 6)

Arguments
  FOLDER_PATH  (Required)

Options
  -t, --title TEXT  Title of the series (Required)
  -h, --help        Show this message and exit.
```

### `shiftname`

Rename images using padded numbers.

```text
Usage: nmanga shiftname [OPTIONS] FOLDER_PATH

  Quickly do renaming using padded start number

Release Options
  -t, --title TEXT  Title of the series
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                    Volume of the series release; supports omnibus range like `1-2`

Arguments
  FOLDER_PATH  (Required)

Options
  -s, --start INTEGER RANGE x>=0
                    Starting index (Default: 0)
  -r, --reverse      Reverse renaming direction
  -sa, --spreads-aware
                    Consider spreads when renaming
  -h, --help         Show this message and exit.
```

Renaming starts at `0` unless `--start` is supplied. `--spreads-aware` keeps spread page ranges together.

### `timewizard`

Set file timestamps from Unix epoch seconds. On Windows, creation time is also changed.

```text
Usage: nmanga timewizard [OPTIONS] PATH_OR_ARCHIVE_FILE

  Uh oh, a time wizard is here to modify your file timestamp

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

Options
  -t, --timestamp INTEGER  Timestamp to set (Required)
  -h, --help               Show this message and exit.
```
