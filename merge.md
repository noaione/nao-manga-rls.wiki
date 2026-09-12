## `merge` command

`merge` concatenates the image entries from two or more manga archives in the
order given and writes a new CBZ. It keeps each entry's basename, so duplicate
filenames can collide; rename inputs first when their page names overlap.

If `--output` is omitted, the generated CBZ replaces the first input archive.
If it is supplied, only its stem is used and the result is written as a `.cbz`
beside the first input. The command deletes every input archive after it has
read it, including the first archive when no output path was supplied. Keep a
backup when the source files must remain available.

```text
Usage: nmanga merge [OPTIONS] ARCHIVE_FILES

Output Options
  -o, --output FILE  The output directory/file to save the results

Arguments
  ARCHIVE_FILES  (Required)

Options
  -h, --help  Show this message and exit.
```

`--output` sets the output filename. Without it, the command uses the first
archive name.

Examples:

- `nmanga merge a.cbz b.cbz` writes to `a.cbz`.
- `nmanga merge -o test.cbz a.cbz b.cbz` writes to `test.cbz`.

`ARCHIVE_FILES` can contain as many archives as needed, but at least two are
required. Archives are read and merged in argument order.
