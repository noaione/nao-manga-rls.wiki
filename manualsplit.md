## `manualsplit` command

Manually split volumes into chapters using multiple modes.

`manualsplit` is an interactive fallback for archives whose filenames do not
match the patterns expected by [`autosplit`](autosplit). It reads one archive,
maps each image to a page number, asks for chapter ranges, and writes new CBZ
files under a `vXX` directory beside the source archive. The source archive is
not deleted.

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
- `Regex mode`: use a custom regex whose capture groups contain the page number
  or page range, such as `i-(\d+)-(\d+).jpg` for a two-page spread.
- Custom page number mapping: map names such as `cover.jpg` to page 0. This can be combined with page-number or regex mode.

After selecting a mode, the command asks whether chapter titles exist and then
collects inclusive chapter ranges. A single page number starts a chapter at
that page; a range such as `1-20` assigns pages in that range. Pages outside
all ranges are skipped. Existing chapter CBZ files are skipped rather than
overwritten.
