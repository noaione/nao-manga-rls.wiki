## `spreads` command

Manage spreads from a directory of images.

```text
Usage: nmanga spreads [OPTIONS] COMMAND [ARGS]...

Options
  -h, --help  Show this message and exit.

Commands
  join   Join multiple spreads into a single image
  split  Split a joined spreads into two images
```

### `spreads join`

Join multiple spreads into one image. `-s` is repeatable (e.g. `-s 3-4 -s 99-100`);
`--use-pil` joins with Pillow instead of ImageMagick. Input names need a `pXXX`
marker (other text is kept), and joined sources move to `backup/`.

```text
Usage: nmanga spreads join [OPTIONS] FOLDER_PATH

Executable Path
  -me, --magick-exec TEXT  Path to the magick executable (Default: magick)

Arguments
  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -q, --quality FLOAT RANGE  1.0<=x<=100.0  The quality of the output image
                             (Default: 100.0)
  -s, --spreads A-B                        The spread information, can be
                                           repeated and must contain something
                                           like: 1-2 (Required)
  -r, --reverse                             Reverse the order of the spreads
                                           (manga mode)
  -f, --format [auto|png|jpg]               The format of the output image,
                                           auto will detect the format from the
                                           input images (Default: auto)
  -g, --gap INTEGER RANGE x>=0              The gap (in pixels) to add on each
                                           side of an image that touches another
                                           image. The visible gap between two
                                           adjacent images will be twice this
                                           value. (Default: 0)
  --use-pil                                 Use PIL to join images instead of
                                           ImageMagick (may use more memory)
  -h, --help                                Show this message and exit.
```

### `spreads split`

Split joined spreads; filenames need at least `pXXX-YYY` (other text is kept), and
merged sources move to `backup/`.

```text
Usage: nmanga spreads split [OPTIONS] FOLDER_PATH

Performance Options
  -t, --threads INTEGER RANGE x>0  How many pages to process at once: worker
                                  threads for the Pillow paths, open PNG write
                                  requests for the VapourSynth ones
                                  (Default: half the CPU thread count)

Arguments
  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -q, --quality FLOAT RANGE  1.0<=x<=100.0  The quality of the output image
                                          (Default: 100.0)
  -r, --reverse                             Reverse the order of the spreads
                                          (manga mode)
  -f, --format [auto|png|jpg]              The format of the output image, auto
                                          will detect the format from the input
                                          images (Default: auto)
  -g, --gap INTEGER RANGE x>=0             The gap (in pixels) to add on each
                                          side of an image that touches another
                                          image. The visible gap between two
                                          adjacent images will be twice this
                                          value. (Default: 0)
  -h, --help                               Show this message and exit.
```
