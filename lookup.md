## `lookup` command

Report information or split files from a folder or archive:

- `imagesize` — page dimensions and group counts.
- `nongray` — non-`L`/`LA` mode check; copies or moves.
- `colorama` — OGSOV/OGSOX colour detection; requires `--color-model`.
- `broken-images` — open/load check; reports only.

```text
Usage: nmanga lookup [OPTIONS] COMMAND [ARGS]...

  Lookup information from files or directories

Commands
  broken-images  Lookup for broken images inside a folder
  colorama       Find color images inside a folder, then split them into a separate folder
  imagesize      Lookup image sizes inside a manga archive or folder
  nongray        Lookup non-L/LA images inside a folder, then split them into a separate folder

Options
  -h, --help  Show this message and exit.
```

### `lookup imagesize`

Groups pages by width x height and prints the count per group; verbose mode
lists filenames. Works on an archive or a folder.

```text
Usage: nmanga lookup imagesize [OPTIONS] PATH_OR_ARCHIVE

  Lookup image sizes inside a manga archive or folder

Options
  -r, --recursive  Recurse into subdirectories
  -h, --help  Show this message and exit.

Arguments
  PATH_OR_ARCHIVE  PATH  (Required)
```

### `lookup nongray`

Mode check, not colour detection: RGB/RGBA counts as non-grayscale even when
the channels are identical. Copies by default, moves and overwrites with
`--force`; recursive runs mirror subfolders.

```text
Usage: nmanga lookup nongray [OPTIONS] FOLDER_PATH

  Lookup non-L/LA images inside a folder, then split them into a separate folder

Options
  -o, --output DIRECTORY  Output directory (Required)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `lookup colorama`

Folder only; not an archive. Requires `--color-model`, and `--method` selects
`ogsov`/`ogsox` (Python) or `vs-ogsov`/`vs-ogsox` (VapourSynth); `ogsox` also
needs `--classifier-model`. Pass `--method` explicitly: the built-in default is
not an accepted choice, so omitting it fails validation. `--opt-fast` only
affects the Python methods; `--gpu` and `--threads` only the VapourSynth ones.
Detected colour pages are copied, or moved with `--force`; `--force-gray`
converts non-colour PNG/BMP/TIFF pages in place.

```text
Usage: nmanga lookup colorama [OPTIONS] FOLDER_PATH

  Find color images inside a folder, then split them into a separate folder

Options
  -o, --output DIRECTORY  Output directory (Required)
  -r, --recursive  Recurse into subdirectories
  -f, --force  Force overwrite or move existing files
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -clm, --color-model FILE  Path to the color model file for lookup (Required)
  -csm, --classifier-model FILE  Classifier model; only used in ogsox mode
  -m, --method [ogsov|ogsox|vs-ogsov|vs-ogsox]  Lookup method; vs-* uses VapourSynth
  --gpu  Use GPU for VapourSynth processing; only works with vs-* methods
  -fm, --opt-fast  Fast Python processing; only works with ogsov and ogsox
  -gr, --force-gray  Convert detected non-color pages that are not gray to grayscale
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `lookup broken-images`

Opens and loads every image, catching truncated files; reports failures and
leaves everything in place.

```text
Usage: nmanga lookup broken-images [OPTIONS] FOLDER_PATH

  Lookup for broken images inside a folder

Options
  -r, --recursive  Recurse into subdirectories
  -t, --threads INTEGER RANGE x>0  Pages processed at once (Default: half the CPU thread count)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```
