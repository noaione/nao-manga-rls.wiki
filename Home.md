## Welcome to `nmanga` wiki!

This wiki documents `nmanga` CLI commands, setup, and orchestration workflows.

Before you start, make sure you have `nmanga` installed:
```sh
pip install -U git+https://github.com/noaione/nao-manga-rls.git
```

Make sure you have [`git`](https://git-scm.com/) installed so `pip` can install from a Git repository.

### Configuration

See [`nmanga config`](configuration) for defaults and executable paths.

### CLI documentation

Use sidebar for individual command pages. Grouped docs:

- [Analysis](analysis)
- [Calculation](calc)
- [Lookup](lookup)
- [Automatic processing](auto-processing)
- [Machine-learning processing](ml-processing)
- [EPUB processing](epub)
- [PDF processing](pdf)
- [Release utilities](release-utilities)
- [Packing utilities](packing-utilities)
- [Image utilities](image-utilities)
- [Image operations](imops)
- [Orchestration](orchestra)

The CLI groups commands into panels. `nmanga --help` shows every panel and its commands:

- **Analyze**: `analyze-peaks`, `analyze-shades`, `lookup`, `calc`
- **Auto Processing**: `orchestra`, `autolevel`, `autolevel2`, `autolevel3`, `autoposterize`
- **ML Processing**: `ort` (`infer`, `backends`), `torch` (`infer`, `to-onnx`)
- **Archive Processing**: `epub`, `pdf`
- **Release Management**: `releases`, `releasesch`, `tag`, `rawtag`, `strip`, `shiftname`, `timewizard`
- **Packing Utilities**: `pack`, `packepub`, `packcomment`
- **Splitting Utilities**: `autosplit`, `manualsplit`, `merge`
- **Image Utilities**: `forcegray`, `posterize`, `posterize2`, `rescale`, `rescale2`, `jpegify`, `jxlify`, `spreads`, `optimize`, `mixmatch`, `imops`
- **Configuration**: `config`, `install-completion`, `version`

Individual pages cover splitting, release, packing, image optimization, spread
joining, tagging, measurement, machine-learning inference, and configuration
commands.

### Global options

```text
Usage: nmanga [OPTIONS] COMMAND [ARGS]...

Options
  -V, --version  Show the version and exit.
  -v, --verbose  Enable debug/verbose mode.
  -h, --help     Show this message and exit.
```

Commands that accept `-t/--threads` (or `-th/--threads`) default it to half the
machine's CPU thread count. The short `-t` flag means something else on a few
commands (for example the title on `tag` and `pack`), so check the command's help
before using it.
