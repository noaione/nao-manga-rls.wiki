## `autosplit` command

Automatically split volumes into chapters using regex.

### Arguments

`PATH_OR_ARCHIVE_FILE` — input volume directory or archive file. Required.

```text
Usage: nmanga autosplit [OPTIONS] PATH_OR_ARCHIVE_FILE

Arguments
  PATH_OR_ARCHIVE_FILE  PATH  (Required)

Options
  -t, --title TEXT         The title of the series (used on volume filename,
                           and inner filename) (Required)
  -pub, --publisher TEXT   The publisher of the series (used on inner
                           filename)
  -it, --inner-title TEXT  The title of the series (used on inner filename,
                           will override --title)
  -lt, --limit-to TEXT     Limit the volume regex to certain ripper only.
  -oshot, --is-oneshot     Mark the series as oneshot
  -h, --help               Show this message and exit.
```

- `--title` seeds volume-folder and inner names; `--inner-title` overrides only the
  image name; `--publisher` is needed to append a chapter title.
- `--limit-to` restricts the volume regex to one group/ripper; `--is-oneshot`
  drops volume information.

Filenames should match patterns such as these (`{HQ}` is optional; the last cannot include a chapter name):

- `Manga Title - c001 (v01) - p001 [dig] [Chapter Title] [Publisher Name?] [Group] {HQ}.jpg` (`danke/nao`)
- `Manga Title - c001 (v01) - p001 [Publisher Name?] [Group] {HQ}.jpg` (`1r0n`)

Output is `<volume>.<chapter>.cbz` (`01.001.cbz`). A chapter title plus `--publisher` appends
`- Chapter Title`; `#1`/`x1` yields `.5`, `(c001.1)` yields `.1`; one-shots use `00.001.cbz`.

Report unexpected results in the [Issues](https://github.com/noaione/nao-manga-rls/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc).
