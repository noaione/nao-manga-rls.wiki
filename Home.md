## Welcome to this `nmanga` wiki!

This wiki documents `nmanga` CLI commands and setup. Orchestration documentation will be added separately.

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
- [Lookup](lookup)
- [Automatic processing](auto-processing)
- [Machine-learning processing](ml-processing)
- [Archive processing](archive)
- [Release utilities](release-utilities)
- [Packing utilities](packing-utilities)
- [Image utilities](image-utilities)

Individual pages cover splitting, release, packing, image optimization, spread, tagging, and configuration commands.

`orchestra` is intentionally not documented yet.

### Global options

```text
Usage: nmanga [OPTIONS] COMMAND [ARGS]...

Options
  -V, --version  Show the version and exit.
  -v, --verbose  Enable debug/verbose mode.
  -h, --help     Show this message and exit.
```
