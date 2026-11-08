## `manualsplit` command

Manually split volumes into chapters using multiple modes.

Interactive fallback for archives whose filenames do not fit [`autosplit`](autosplit).
The input can be an archive or a folder of images. It asks for page-numbering
rules and chapter ranges, then writes one CBZ per range; the source is kept.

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

`PATH_OR_ARCHIVE_FILE` accepts a CBZ, CBR, CB7, or TAR archive, or an image folder.

### Input and output

- `-o/--output` picks the output directory; omitted, it derives from the source
  (`vXX` beside it, or `v00`; omnibus keeps its range such as `v01-02`).
- `-vol/--volume` accepts an integer, float, or omnibus range (`1-2`). It sets
  the default output folder and the volume in chapter filenames.
- `-pcv/--per-chapter-volume` asks per chapter range; that volume overrides the
  default in the filename, though the folder still uses `--volume` (or `v00`).
- Archives are `<volume>.<chapter>.cbz` (e.g. `01.005.cbz`), plus the title when
  entered; existing ones are skipped unless `-f/--force`, and stray pages are skipped.

### Page numbering

Four modes (page-number or regex, each with an optional custom mapping):

- Page number: bare `001`/`003-004` stems, or `p001`/`p001-002` anywhere in the name.
- Regex: two capture groups for the page(s); replaces built-in detection.
- Either mode plus a custom filename-fragment→page map (e.g. `cover` to `1`).

### Chapter ranges

Ranges accept `21` (to the end), `1-20`, or `1,5-20` (page 1 and 5–20, skipping 2–4);
a comma disables the open-ended bare form. A spread image belongs to the range
owning its first page. Chapter numbers may be floats (`12.5`).

### GUI mode

`nmanga-gui` is an optional PySide6 front end for the same split core; install
with the `gui` extra (`uv sync --extra gui` or `pip install 'nmanga[gui]'`).
The Split into chapters button writes the archives.

- Load a folder or archive via the chooser, or drop one anywhere on the window;
  pages appear as a thumbnail grid.
- Drag-select pages, then add a range or retarget the selected chapter row.
- Edit number/title/pages/volume per row, reorder or remove rows, or split
  evenly over N chapters; range syntax matches the CLI (`1,5-20`, `1-2`).
- The grid shows each page's owner; uncovered, overlapping, and missing pages are
  listed in the status bar. The output folder is prefilled from the source's parent.
