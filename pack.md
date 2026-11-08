## `pack` command

Pack a release into an archive. Default output is `.cbz`; `cb7` and `epub` are also supported.

`pack` starts with a directory of images and creates a new archive. It can
produce CBZ, CB7, or an image-based EPUB with `--mode`; it does not preserve an
existing EPUB's XHTML or OPF structure. For that use case, see
[`packepub`](packing-utilities#packepub), which repackages a full extracted
EPUB directory.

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

Options:

- `--title`: series title.
- `--year`: series year used in the archive filename.
- `--volume`: volume number; supports omnibus ranges such as `1-2`.
- `--chapter`: chapter number.
- `--publication-type`: `digital`, `magazine`, `scan`, `web`, `digital-raw`, `magazine-raw`, `mix`, or `none`.
- `--credit`: ripper or group name.
- `--email`: email stored as the archive comment.
- `--revision`: release revision number.
- `--extra-meta`: metadata added to archive filename before publication type.
- `--bracket-type`: bracket used around ripper name.
- `--mode`: archive output mode: `raw`, `cbz`, `cb7`, or `epub`; default `cbz`.
- `--compression-level`: archive compression level from `0` to `9`; default `7`.

The command packs images from folder and adds email to archive comment. `FOLDER_PATH` is required.

At least one of `--volume` or `--chapter` is required; the command errors when
neither is given. They change the packed filename format:

- `--volume`: `Manga Title vXX (20xx) (Digital) (XXX)`
- `--chapter`: `Manga Title XXX (20xx) (Digital) (XXX)`

If both are provided, `--volume` takes priority. `--volume` can represent an omnibus range.

`raw` appears in current mode choices but is rejected by `pack`; use an archive mode.

Use publication type `none` to omit `[dig]` from image filenames.

`--extra-meta` is inserted before publication type:

`Manga Title vXX (20xx) (EXTRA META HERE) (Digital) (XXX)`
