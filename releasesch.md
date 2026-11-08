## `releasesch` command

Create a release for one chapter and format its filenames. Requires `--chapter`;
`--volume` is a single volume only — omnibus ranges such as `1-2` are rejected.
It renames in place and can tag or optimize, but does not create the final
archive.

```text
Usage: nmanga releasesch [OPTIONS] FOLDER_PATH

Release Options
  -t, --title TEXT              The title of the series (Required)
  -y, --year INTEGER            The year of the series release
  -pub, --publisher TEXT        The publisher of the series (Required)
  -ch, --chapter INT_OR_FLOAT   The chapter of the series release
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                                The volume of the series release (a single
                                volume; omnibus ranges are rejected)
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
  -mq, --quality [LQ|HQ|auto]   Image quality of this release.
  -br, --bracket-type [square|round|curly]
                                Bracket to use to surround the ripper name
                                (Default: square)

Deprecated Options
  -hq, --is-high-quality        Whether this is a high quality release
                                (Deprecated; use `-mq` or `--quality`)

Executable Path
  -ee, --exiftool-exec TEXT     Path to the exiftool executable (Default:
                                exiftool)
  -pe, --pingo-exec TEXT        Path to the pingo executable (Default: pingo)

Performance Options
  -th, --threads INTEGER RANGE x>0
                                How many pages to process at once: worker
                                threads for the Pillow paths, open PNG write
                                requests for the VapourSynth ones
                                (Default: half the CPU thread count)

Arguments
  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -cht, --chapter-title TEXT    Chapter title included between publication type
                                and publisher
  --tag/--no-tag                Do exif metadata tagging on the files. (Default:
                                tag)
  --optimize/--no-optimize      Optimize the images using pingo. (Default:
                                no-optimize)
  -h, --help                    Show this message and exit.
```

- Without `--volume`, filenames use `(NA)`; with `-vol 3`, `(v03)`.
- Input names need `pXXX`/`pXXX-YYY` (other text kept); `--publication-type none` omits `[dig]`.

Examples:

```sh
nmanga releasesch -t "The Necromancer Maid" -pub "Comikey" -ch 26 -pt web -cht "Princess Chloe" ./c026
# -> The Necromancer Maid - c026 (NA) - p000 [web] [Princess Chloe] [Comikey] [RIPPER]

nmanga releasesch -t "The Necromancer Maid" -pub "Comikey" -vol 3 -ch 26 -pt web -cht "Princess Chloe" ./c026
# -> The Necromancer Maid - c026 (v03) - p000 [web] [Princess Chloe] [Comikey] [RIPPER]
```
