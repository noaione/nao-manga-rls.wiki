## Packing utility commands

Use [`pack`](pack#pack-command) `--mode epub` for an image folder, `packepub` for an
extracted EPUB directory, and `packcomment` to change only the archive comment.

### `packepub`

Pack an extracted EPUB directory into an EPUB archive.

It writes the archive next to the input using the title, volume, source, and credit
fields; a volume is required because it appears in the filename. Image-only
directories are rejected — use `nmanga pack -m epub` instead.

```text
Usage: nmanga packepub [OPTIONS] FOLDER_PATH

  Pack a release to an epub archive.

Release Options
  -t, --title TEXT  Title of the series (Required)
  -s, --source TEXT  Source where release was ripped from (Required)
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                    Volume; supports omnibus range like `1-2`
  -c, --credit TEXT  Ripper credit (Default: nao)

Archive Options
  -cl, --compression-level INTEGER RANGE 0<=x<=9
                    Compression level (0-9) (Default: 7)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `packcomment`

Set or remove an archive comment. Provide `--comment` to replace it or `--remove`
to clear it; one of the two is required.

```text
Usage: nmanga packcomment [OPTIONS] ARCHIVE_FILE

  Comment an archive file.

Arguments
  ARCHIVE_FILE  (Required)

Options
  -c, --comment TEXT  Comment for this file
  --remove            Remove the comment from the archive
  -h, --help          Show this message and exit.
```
