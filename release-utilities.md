## Release utility commands

### `rawtag`

Tag images with caller-provided metadata. Unlike `tag`, this does not build release metadata from volume, chapter, or publication options.

Use `rawtag` when title and email are enough, or when another tool already
decided the release filename. It writes EXIF metadata to images but does not
rename them or create an archive. `tag` is the better choice when filename
metadata such as volume, chapter, publication type, and revision should be
generated together.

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

`shiftname` is a filename-only utility. It walks images in sorted order and
renames them with zero-padded page numbers, starting at `0` by default. Use
`--start` when the first page should have another number, `--reverse` to run
the numbering in reverse order, and `--spreads-aware` to keep two-page spread
ranges together. The optional title and volume identify the release context
used by the renamer; they do not create an archive.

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

This changes filesystem metadata in place, not image EXIF metadata. It accepts
either a directory or an archive path and applies the same timestamp to the
target. Convert the desired date to Unix seconds before passing `--timestamp`.

```text
Usage: nmanga timewizard [OPTIONS] PATH_OR_ARCHIVE_FILE

  Uh oh, a time wizard is here to modify your file timestamp

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

Options
  -t, --timestamp INTEGER  Timestamp to set (Required)
  -h, --help               Show this message and exit.
```
