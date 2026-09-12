## Image operations commands

`imops` contains image operations that do not fit the main conversion commands.

```text
Usage: nmanga imops [OPTIONS] COMMAND [ARGS]...

  Image operations toolsets

Commands
  chop  Chop/crop images in a directory
```

### `imops chop`

Chops/crops images by removing pixels from selected edges. Writes output to a separate directory.

```text
Usage: nmanga imops chop [OPTIONS] FOLDER_PATH

  Chop/crop images in a directory

Output Options
  #  -o,--output  DIRECTORY  The output directory/file to save the results
                             (Required)

Input Options
  -r,--recursive  Recursively lookup in subdirectories (only when a folder is
                  given)
  -f,--force      Force overwrite or move existing files

Performance Options
  -t,--threads  INTEGER RANGE [x>0]  The number of threads to use for
                                     processing (Default: 6)

Arguments
  #  PATH_OR_ARCHIVE  FOLDER_PATH  (Required)

Options
  -tp,--top     INTEGER RANGE [x>=0]  (Default: 0)
  -bm,--bottom  INTEGER RANGE [x>=0]  (Default: 0)
  -lt,--left    INTEGER RANGE [x>=0]  (Default: 0)
  -rt,--right   INTEGER RANGE [x>=0]  (Default: 0)
  -h,--help                            Show this message and exit.
```
