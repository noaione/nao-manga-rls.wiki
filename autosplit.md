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

`--title` tries to match the volume filename and image filename.

`--inner-title` overrides the image filename matching pattern.

`--publisher` is needed to add a chapter title when a chapter title exists.

`--is-oneshot` marks the series as one-shot, without volume information.

`--limit-to` limits the regex to a certain group or ripper.

The regex should match patterns such as:

- `Manga Title - c001 (v01) - p001 [dig] [Chapter Title] [Publisher Name?] [Group] {HQ}.jpg` (`danke/nao`)
- `Manga Title - c001 (v01) - p000 [Cover] [dig] [Chapter Title] [Publisher Name?] [Group] {HQ}.jpg` (`danke/nao`)
- `Manga Title - c001 (v01) - p000 [Cover] [dig] [Publisher Name?] [Group] {HQ}.jpg` (`danke/LuCaZ/nao`)
- `Manga Title - c001 (v01) - p001 [dig] [Publisher Name?] [Group] {HQ}.jpg` (`danke/LuCaZ/nao`)
- `Manga Title - c001 (v01) - p001 [Publisher Name?] [Group] {HQ}.jpg` (`1r0n`)
- `Manga Title - c001x1 (c001.1) (v01) - p001 [dig] [Publisher Name?] [Group] {HQ}.jpg`

The `{HQ}` marker is optional. The last pattern cannot include a chapter name.

Output examples:

- With `[Chapter Title]` and `--publisher`: `01.001 - Chapter Title.cbz`
- Without `[Chapter Title]` and with `--publisher`: `01.001.cbz`
- Without `--publisher`: `01.001.cbz`
- With `--is-oneshot`, sometimes: `00.001.cbz`
- With `#1`, `x1`, or similar after chapter number: `01.001.5.cbz`
- With `(c001.1)` after chapter number: `01.001.1.cbz`

Report unexpected results in the [Issues](https://github.com/noaione/nao-manga-rls/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc).
