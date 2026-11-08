## `tag` command

Tag images with EXIF metadata. Supported formats: `.jpg`, `.jpeg`, `.png`, `.webp`, `.tiff`, `.avif`, and `.jxl`.

`tag` writes release metadata into each supported image without changing its
pixels or filename. It needs either `--volume` or `--chapter` to construct the
release name stored in EXIF. Use [`rawtag`](release-utilities#rawtag) when you
only need caller-provided title metadata and do not want release numbering.

The command requires ExifTool and processes a directory in place. Unsupported
image formats are skipped.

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

Options:

- `--title`: series title.
- `--year`: series year, used for EXIF tagging.
- `--volume`: volume number; supports omnibus ranges such as `1-2`.
- `--chapter`: chapter number.
- `--publication-type`: `digital`, `magazine`, `scan`, `web`, `digital-raw`, `magazine-raw`, `mix`, or `none`.
- `--credit`: ripper or group name.
- `--email`: email used for EXIF tagging.
- `--revision`: release revision number, minimum `1`.
- `--extra-meta`: metadata added to archive filename before publication type.
- `--bracket-type`: bracket used around ripper name.
- `--exiftool-exec`: path to exiftool executable.
- `--threads`: number of pages processed at once; default is half the CPU thread count.

Command finds valid images and applies EXIF metadata.

Provide `--volume` or `--chapter` to change packed filename format:

- `--volume`: `Manga Title vXX (20xx) (Digital) (XXX)`
- `--chapter`: `Manga Title XXX (20xx) (Digital) (XXX)`

Use publication type `none` to omit `[dig]` from image filenames.

`--extra-meta` is inserted before publication type:

`Manga Title vXX (20xx) (EXTRA META HERE) (Digital) (XXX)`
