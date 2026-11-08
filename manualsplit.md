## `manualsplit` command

Manually split volumes into chapters using multiple modes.

`manualsplit` is the interactive fallback for archives whose filenames do not
match the patterns expected by [`autosplit`](autosplit). The input can be an
archive or a folder of images. It maps each image to a page number, asks for
the chapter ranges, and writes a CBZ for each range that has pages. The
source is never deleted.

Unlike `autosplit`, no chapter or volume convention is required in the
filenames: page numbers can come from bare filenames, the standard
`p001`/`p001-002` naming, a custom regex, or a custom filename mapping.

```text
Usage: nmanga manualsplit [OPTIONS] PATH_OR_ARCHIVE_FILE

  Manually split volumes into chapters using multiple modes

Output Options
  -o, --output DIRECTORY
                    The output directory to save the results

Input Options
  -f, --force       Force overwrite or move existing files

Arguments
  PATH_OR_ARCHIVE_FILE  PATH  (Required)

Options
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                    The volume number for the source, use `1-2` for an omnibus
                    range
  -pcv, --per-chapter-volume
                    Ask for a volume for each chapter range (useful for omnibus
                    volumes)
  -h, --help        Show this message and exit.
```

`PATH_OR_ARCHIVE_FILE` accepts a CBZ, CBR, CB7, or TAR archive, or a directory
of images.

### Input and output

`--output` selects the directory that receives the chapter archives. When it is
omitted, the output folder is derived from the source: a directory named after
the volume (`v01`) beside the source when `--volume` is given, or `v00`
otherwise. An omnibus volume keeps its range in the folder name (`v01-02`).

`--volume` describes the whole source. It accepts an integer, a float, or an
omnibus range such as `1-2`, and sets the default output folder and the volume
part of the generated chapter filenames. `--per-chapter-volume` asks for a
volume for every chapter range instead, which is useful when one archive
contains several volumes. A chapter range's own volume overrides the
command-level default for that chapter's filename; the folder still defaults
to `--volume` (or `v00`).

Each archive is named with the volume, when known, and the three-digit chapter
number, for example `01.005.cbz`, plus the chapter title when one was entered.
Existing chapter archives are skipped unless `--force` is supplied. Pages that
fall outside every chapter range are reported and skipped.

### Page numbering

The command asks which mode to use:

```text
[?] Select mode:
 > Page number mode (bare `001`, or the standard `p001`/`p001-002` naming)
   Regex mode (custom regex with two capture groups for the page number)
   Page number mode with custom page number mapping
   Regex mode with custom page number mapping
```

- Page number mode: reads a bare page number (`001` or a spread such as
  `003-004`, when the stem is only the number) or the standard
  `p001`/`p001-002` naming anywhere in the filename.
- Regex mode: uses a custom regex whose first two capture groups are the page
  number, or the first and last page of a spread. This replaces the built-in
  detection, and is needed when the filenames use neither standard form.
- Custom page number mapping: maps filename fragments to fixed page numbers,
  such as `cover` to `1` or `credits` to `2`. It can be combined with either
  mode.

### Chapter ranges

After the mode, the command asks whether the volume has chapter titles, then
collects each chapter's number and page range. A chapter number may be an
integer or a float such as `12.5`. The page range accepts:

- `21`: page 21 through the end of the source.
- `1-20`: pages 1 through 20.
- `1,5-20`: page 1 and pages 5 through 20, skipping pages 2 to 4.

A comma means the pages were picked by hand, so a bare number inside a list is
only that page and never opens up to the end of the source. An image named for
a spread (`p003-004`) belongs to the range that owns its first page.

### GUI mode

`nmanga-gui` is an optional PySide6 front-end for the same chapter split core.
Install it with the `gui` extra (`uv sync --extra gui` or
`pip install 'nmanga[gui]'`), then run `nmanga-gui`.

The window loads a folder of images or an archive, either through the
Folder/Archive chooser or by dragging one from the file manager and dropping it
anywhere on the window. It shows the pages as a thumbnail grid and lets you:

- drag-select pages and add them as a chapter range, or point the selected
  chapter row at the selection;
- edit the chapter table directly — number, title, pages, and per-chapter
  volume — reorder or remove rows, or split the loaded pages evenly over a
  number of chapters;
- use the same range syntax as the CLI, including comma lists such as `1,5-20`
  to skip pages and a volume of `1-2` for an omnibus;
- see which chapter owns each page on the grid, with uncovered, overlapping, or
  missing pages listed in the status bar;
- set the default volume, output folder, and overwrite behaviour, plus an
  optional page regex and custom page mapping under the advanced options.

The output folder is prefilled with the source's parent directory when it is
empty, and must be set before splitting. The Split into chapters button
writes the archives through the same code as the CLI.
