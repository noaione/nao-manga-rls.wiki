## `merge` command

Merge two or more archives, in argument order, into a new CBZ. Entry basenames
are kept, so duplicate page names can collide — rename inputs first.

```text
Usage: nmanga merge [OPTIONS] ARCHIVE_FILES

Output Options
  -o, --output FILE  The output directory/file to save the results

Arguments
  ARCHIVE_FILES  (Required)

Options
  -h, --help  Show this message and exit.
```

- Without `--output`, the result is renamed to the first input's name; with it,
  only its stem is used and the `.cbz` is written beside the first input.
- All inputs are deleted after being read, with or without `--output` — back up first.
- At least two archives are required; they are merged in argument order.

`nmanga merge a.cbz b.cbz` writes `a.cbz`; `nmanga merge -o test.cbz a.cbz b.cbz` writes `test.cbz`.
