## `manualsplit` command

Manually split volumes into chapters using multiple modes.

```text
Usage: nmanga manualsplit [OPTIONS] ARCHIVE_FILE

Arguments
  ARCHIVE_FILE  PATH  (Required)

Options
  -vol, --volume INTEGER  The volume number for the archive
  -h, --help              Show this message and exit.
```

`--volume` marks the archive file with its volume number.

The command then asks which mode to use:

```text
[?] Select mode: Page number mode (all filename must be page number)
 > Page number mode (all filename must be page number)
   Regex mode (Enter regex that should atleast match the page number!)
   Page number mode with custom page number mapping
   Regex mode with custom page number mapping
```

- `Page number mode`: use when image filenames contain only page numbers, such as `000.jpg`.
- `Regex mode`: use a custom regex to match page numbers, such as `i-000.jpg`.
- Custom page number mapping: map names such as `cover.jpg` to page 0.

After selecting a mode, the command asks questions for chapter mapping.
