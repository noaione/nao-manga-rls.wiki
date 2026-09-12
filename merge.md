## `merge` command

Merge two or more archives into one archive.

```text
Usage: nmanga merge [OPTIONS] ARCHIVE_FILES

Output Options
  -o, --output FILE  The output directory/file to save the results

Arguments
  ARCHIVE_FILES  (Required)

Options
  -h, --help  Show this message and exit.
```

`--output` sets output directory or file. Without it, command uses first archive name.

Examples:

- `nmanga merge a.cbz b.cbz` writes to `a.cbz`.
- `nmanga merge -o test.cbz a.cbz b.cbz` writes to `test.cbz`.

`ARCHIVE_FILES` can be repeated as many times as needed.

The input archive files are deleted and replaced by merged output.
