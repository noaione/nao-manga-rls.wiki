## `tag` command

Tag images with EXIF metadata in place, without changing pixels or filenames.
Requires `--volume` or `--chapter` and ExifTool; supported formats are `.jpg`,
`.jpeg`, `.png`, `.webp`, `.tiff`, `.avif`, and `.jxl`, and others are skipped.

```text
Usage: nmanga tag [OPTIONS] FOLDER_PATH

Release Options
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                                The volume of the series release, supports
                                omnibus range like `1-2`
  -ch, --chapter INT_OR_FLOAT   The chapter of the series release
  -y, --year INTEGER            The year of the series release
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

Executable Path
  -ee, --exiftool-exec TEXT     Path to the exiftool executable (Default:
                                exiftool)

Performance Options
  -th, --threads INTEGER RANGE x>0
                                How many pages to process at once: worker
                                threads for the Pillow paths, open PNG write
                                requests for the VapourSynth ones
                                (Default: half the CPU thread count)

Arguments
  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -t, --title TEXT  The title of the series (Required)
  -h, --help        Show this message and exit.
```

- `--volume` gives `Manga Title vXX (20xx) (Digital) (XXX)`; `--chapter` gives
  `Manga Title XXX (20xx) (Digital) (XXX)`.
- `--publication-type none` omits `[dig]`; `--extra-meta` goes before the type.
- Use [`rawtag`](release-utilities#rawtag) for caller-provided title metadata
  without release numbering.
