## `lookup` command

Lookup information from files or directories.

```text
Usage: nmanga lookup [OPTIONS] COMMAND [ARGS]...

  Lookup information from files or directories

Commands
  broken-images  Lookup for broken images inside a folder
  colorama       Find color images inside a folder, then split them into a separate folder
  imagesize      Lookup image sizes inside a manga archive or folder
  nongray        Lookup non-L/LA images inside a folder, then split them into a separate folder
```

### `lookup imagesize`

```text
Usage: nmanga lookup imagesize [OPTIONS] PATH_OR_ARCHIVE_FILE

  Lookup image sizes inside a manga archive or folder

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

Options
  -h, --help  Show this message and exit.
```

### `lookup nongray`

Find non-L/LA images and move them into a separate output folder.

```text
Usage: nmanga lookup nongray [OPTIONS] FOLDER_PATH

  Lookup non-L/LA images inside a folder, then split them into a separate folder

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)
  -f, --force      Force overwrite or move existing files

Performance Options
  -t, --threads INTEGER RANGE x>0
                    Number of processing threads (Default: 6)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```

### `lookup colorama`

Find color images and move them into a separate output folder.

```text
Usage: nmanga lookup colorama [OPTIONS] FOLDER_PATH

  Find color images inside a folder, then split them into a separate folder

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)
  -f, --force      Force overwrite or move existing files

Arguments
  FOLDER_PATH  (Required)

Options
  -cm, --color-model FILE  Path to color model file for lookup
  --fast                   Use faster image-feature computation; uses more memory
  -h, --help               Show this message and exit.
```

### `lookup broken-images`

Find broken images inside a folder.

```text
Usage: nmanga lookup broken-images [OPTIONS] FOLDER_PATH

  Lookup for broken images inside a folder

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)

Performance Options
  -t, --threads INTEGER RANGE x>0
                    Number of processing threads (Default: 6)

Arguments
  FOLDER_PATH  (Required)

Options
  -h, --help  Show this message and exit.
```
