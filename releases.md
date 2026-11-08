## `releases` command

Create a release from `comix`-formatted filenames. It parses volume, chapter,
and page markers, renames images in place, and can tag or optimize them; it does
not create an archive — use [`pack`](pack) afterward.

If an image filename does not match the expected page pattern, processing stops
instead of guessing a page number.

```text
Usage: nmanga releases [OPTIONS] FOLDER_PATH

Release Options
  -t, --title TEXT              The title of the series (Required)
  -y, --year INTEGER            The year of the series release
  -pub, --publisher TEXT        The publisher of the series (Required)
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
  -oshot, --is-oneshot          Mark the series as oneshot, this will not add
                                volume to the filename
  -mq, --quality [LQ|HQ|auto]   Image quality of this release.
  --omni                        Combine all the auto-detected volume numbers
                                into an omnibus range (e.g. `v01-02`) for the
                                archive filename.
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
  --tag/--no-tag                Do exif metadata tagging on the files. (Default:
                                tag)
  --optimize/--no-optimize      Optimize the images using pingo. (Default:
                                no-optimize)
  -h, --help                    Show this message and exit.
```

- Renames the input directory in place. Tagging is on by default (when ExifTool
  is available); add `--optimize` for Pingo. Back up the originals first.
- Input names look like `Manga Title - vXX - pXXX`.
- `--extra-meta` goes before the publication type: `Manga Title vXX (20xx) (EXTRA META HERE) (Digital) (XXX)`.
- `--publication-type none` omits `[dig]` from image filenames.
