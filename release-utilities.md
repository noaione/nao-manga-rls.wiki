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

Strip all metadata from images.

`strip` removes the metadata tags from every supported image in a folder, in
place: EXIF, IPTC, XMP, comments, and similar. It is the cleanup counterpart
to [`tag`](tag) and [`rawtag`](release-utilities#rawtag) — it does not add
metadata, rename files, or create an archive. Unsupported image formats are
skipped, and the command requires ExifTool.

Removing all metadata also removes the colour-space tags. Pass
`--keep-colorspace` to copy the colour-space tags (ICC profile, `ColorSpace`,
and related tags) back from the original file after the strip, which avoids a
colour shift in images that depend on an embedded profile.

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

Rename images using padded numbers.

`shiftname` is a filename-only utility. It walks images in sorted order and
renames them to zero-padded page names such as `p000.jpg` and `p001.jpg`
(three digits minimum), starting at `0` by default. Use `--start` when the
first page should have another number, `--reverse` to number the pages bottom
up so the last file becomes the first page, and `--spreads-aware` to keep
two-page spread ranges together. An optional title and volume are prefixed to
each generated name, such as `Title - v01 - p000.jpg`; they do not create an
archive.

The order the files are renamed in is worked out automatically: a right shift
is renamed descending and a left shift ascending, so no file is overwritten by
another. The whole plan is validated before the first rename, a destination
held by an existing file is never replaced (the move is atomic no-replace
where the platform supports it), and a rename that fails partway is rolled
back. If no safe order exists — for example a cycle — nothing is renamed and
the command exits non-zero. Use `--dry-run` to print the planned order without
renaming anything.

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

When no images are found the command warns and leaves the folder untouched.

### `timewizard`

Set file timestamps from Unix epoch seconds. On Windows, creation time is also changed.

This changes filesystem metadata in place, not image EXIF metadata. Given a
folder, it sets the timestamp of every image inside it; given an archive
file, it sets the timestamp of the archive itself. Convert the desired date
to Unix seconds before passing `--timestamp`.

```text
Usage: nmanga timewizard [OPTIONS] PATH_OR_ARCHIVE_FILE

  Uh oh, a time wizard is here to modify your file timestamp

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

Options
  -t, --timestamp INTEGER  Timestamp to set (Required)
  -h, --help               Show this message and exit.
```
