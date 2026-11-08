## `pack` command

Pack an image folder into a new archive (`cbz` by default; `cb7` and `epub` are
supported). It does not preserve an existing EPUB's XHTML or OPF — see
[`packepub`](packing-utilities#packepub) for that.

Requires `--volume` or `--chapter` (`--volume` wins if both); `raw` is rejected.

```text
Usage: nmanga pack [OPTIONS] FOLDER_PATH

Release Options
  -t, --title TEXT              The title of the series (Required)
  -y, --year INTEGER            The year of the series release
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                                The volume of the series release, supports
                                omnibus range like `1-2`
  -ch, --chapter INT_OR_FLOAT   The chapter of the series release
  -pt, --publication-type [digital|magazine|scan|web|digital-raw|magazine-raw|mix|none]
                                The publication type for this series, use none
                                to remove it from image filename (Default:
                                digital)
  -c, --credit TEXT             The ripper credit for this series (Default: nao)
  -e, --email TEXT              The ripper email for this series (Default:
                                noaione@protonmail.ch)
  -r, --revision INTEGER RANGE x>=1
                                The revision of the release, if the number 1
                                provided it will not put in the filename
                                (Default: 1)
  -ex, --extra-meta TEXT        Extra metadata to add to the pack filename
  -br, --bracket-type [square|round|curly]
                                Bracket to use to surround the ripper name
                                (Default: square)

Archive Options
  -m, --mode [raw|cbz|cb7|epub] The output mode for the archive packing
                                (Default: cbz)
  -cl, --compression-level INTEGER RANGE 0<=x<=9
                                The compression level to use for packing the
                                archive (0-9) (Default: 7)

Arguments
  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

- `--volume` gives `Manga Title vXX (20xx) (Digital) (XXX)`; `--chapter` gives
  `Manga Title XXX (20xx) (Digital) (XXX)`. `--volume` accepts an omnibus range.
- The email is stored as the archive comment.
- `--publication-type none` omits `[dig]`; `--extra-meta` goes before the type.
