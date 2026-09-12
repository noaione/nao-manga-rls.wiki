## Packing utility commands

There are two EPUB packing paths:

- Use [`pack`](pack#pack-command) with `--mode epub` when the input is an
  image folder and nmanga should generate a new EPUB package from those images.
- Use `packepub` when the input is already a fully extracted EPUB directory and
  you need to preserve its XHTML, OPF metadata, spine, and asset layout after
  editing it.

`packcomment` changes only the archive comment; it does not modify image
content or rebuild the archive's page sequence.

### `packepub`

Pack an extracted EPUB directory into an EPUB archive.

`packepub` repackages a directory that still contains `META-INF`, the EPUB
package document, spine pages, and assets. It writes the resulting archive next
to the input directory using the title, volume, source, and credit fields. A
volume is required because it is part of the generated EPUB filename. The
command writes the `mimetype` entry first and stored, then verifies that the
result has the expected ZIP and EPUB markers.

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

Example:

```sh
nmanga packepub extracted-book -t "Example Manga" -s "Digital" -vol 2 -c nao
```

Use this after editing an extracted EPUB. If you only have loose images, use
`nmanga pack -m epub` instead; `packepub` will reject an image-only directory.

### `packcomment`

Set or remove an archive comment.

The comment is stored as archive metadata and is independent of the files
inside the archive. Provide `--comment` to replace it, or `--remove` to clear
it. One of those options is required.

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
