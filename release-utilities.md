## Release utility commands

### `rawtag`

Tag images with caller-provided metadata. Writes EXIF in place without renaming
or archiving; unsupported formats are skipped.

```text
Usage: nmanga rawtag [OPTIONS] FOLDER_PATH

  Tag images with provided metadata

Release Options
  -e, --email TEXT  Ripper email (Default: noaione@protonmail.ch)

Executable Path
  -ee, --exiftool-exec TEXT  Path to exiftool executable (Default: exiftool)

Performance Options
  -th, --threads INTEGER RANGE x>0
                            How many pages to process at once: worker threads
                            for the Pillow paths, open PNG write requests for
                            the VapourSynth ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -t, --title TEXT  Title of the series (Required)
  -h, --help        Show this message and exit.
```

### `strip`

Strip all metadata from images in a folder. Removes EXIF, IPTC, XMP, and comments
in place; requires ExifTool and skips unsupported formats. `-k/--keep-colorspace`
copies ICC/`ColorSpace` tags back, avoiding colour shifts when a profile matters.

```text
Usage: nmanga strip [OPTIONS] FOLDER_PATH

  Strip all metadata from images

Metadata Options
  -k, --keep-colorspace  Keep colour-space related tags (ICC profile,
                         ColorSpace, etc.); removing them may shift the
                         colours of the image

Executable Path
  -ee, --exiftool-exec TEXT  Path to the exiftool executable (Default: exiftool)

Performance Options
  -th, --threads INTEGER RANGE x>0
                            How many pages to process at once: worker threads
                            for the Pillow paths, open PNG write requests for
                            the VapourSynth ones (Default: half the CPU thread count)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `shiftname`

Rename images to zero-padded page numbers (`p000.jpg`; three digits minimum),
starting at `0`. `-r/--reverse` numbers pages bottom up, `-sa/--spreads-aware`
keeps spread ranges together, and `-t`/`-vol` prefix the names. No archive is created.

- Order is automatic: right shifts descending, left shifts ascending.
- The plan is validated first; existing destinations are never replaced (atomic where supported).
- A partial failure is rolled back; with no safe order, nothing is renamed and
  the command exits non-zero.
- `-n/--dry-run` prints the planned order without renaming.

```text
Usage: nmanga shiftname [OPTIONS] FOLDER_PATH

  Quickly do renaming using padded start number

Release Options
  -t, --title TEXT  The title of the series
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                    The volume of the series release, supports omnibus range
                    like `1-2`

Arguments
  FOLDER_PATH  (Required)

Options
  -s, --start INTEGER RANGE x>=0
                    The starting index to rename the files to (Default: 0)
  -r, --reverse     Number the pages bottom up, so the last file becomes the
                    first page
  -sa, --spreads-aware
                    Consider spreads when renaming
  -n, --dry-run     Show the order the files would be renamed in, without
                    renaming anything
  -h, --help        Show this message and exit.
```

### `timewizard`

Set a file's atime/mtime from Unix epoch seconds; on Windows, creation time too.
A folder applies to every image inside, an archive path to the archive itself.

```text
Usage: nmanga timewizard [OPTIONS] PATH_OR_ARCHIVE_FILE

  Uh oh, a time wizard is here to modify your file timestamp

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

Options
  -t, --timestamp INTEGER  Timestamp to set (Required)
  -h, --help               Show this message and exit.
```
