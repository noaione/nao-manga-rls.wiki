## `releasesch` command

Create a release for one chapter and format its filenames.

`releasesch` is the chapter-specific counterpart to [`releases`](releases).
It requires `--chapter`, optionally accepts an associated `--volume`, and
formats every page in one directory with chapter metadata. Like `releases`, it
renames files in place and can tag or optimize them; it does not create the
final archive.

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

Options:

- `--title`: series title.
- `--year`: series year, used for EXIF tagging.
- `--publisher`: publisher.
- `--chapter`: chapter number.
- `--chapter-title`: chapter title, inserted between publication type and publisher.
- `--volume`: associated volume; a single volume only — omnibus ranges such as `1-2` are rejected; defaults to `(NA)` when omitted.
- `--publication-type`: `digital`, `magazine`, `scan`, `web`, `digital-raw`, `magazine-raw`, `mix`, or `none`.
- `--credit`: ripper or group name.
- `--email`: email used for EXIF tagging.
- `--revision`: release revision number, minimum `1`.
- `--extra-meta`: metadata added to archive filename before publication type.
- `--is-high-quality`: deprecated; use `--quality`.
- `--quality`: image quality marker, `HQ`, `LQ`, or `auto`.
- `--tag`/`--no-tag`: enable or disable EXIF tagging.
- `--optimize`/`--no-optimize`: enable or disable pingo optimization.
- `--bracket-type`: bracket used around ripper name.
- `--exiftool-exec`: path to exiftool executable.
- `--pingo-exec`: path to pingo executable.
- `--threads`: number of pages processed at once; default is half the CPU thread count.

Examples:

- `nmanga releasesch -t "The Necromancer Maid" -pub "Comikey" -ch 26 -pt web -cht "Princess Chloe" ./c026`
  - `The Necromancer Maid - c026 (NA) - p000 [web] [Princess Chloe] [Comikey] [RIPPER]`
- `nmanga releasesch -t "The Necromancer Maid" -pub "Comikey" -vol 3 -ch 26 -pt web -cht "Princess Chloe" ./c026`
  - `The Necromancer Maid - c026 (v03) - p000 [web] [Princess Chloe] [Comikey] [RIPPER]`

Input filenames need at least one of these patterns:

- `pXXX`
- `pXXX-YYY`

Other filename text is ignored and retained in final filename.

Use publication type `none` to omit `[dig]` from image filenames.

Use `releasesch` when all pages belong to one known chapter. Use `releases`
when filenames contain volume and chapter information that nmanga should parse
across a series or volume directory.
