## Welcome to `nmanga` wiki!

This wiki documents `nmanga` CLI commands, setup, and orchestration workflows.

Before you start, make sure you have `nmanga` installed:
```sh
pip install -U git+https://github.com/noaione/nao-manga-rls.git
```

Make sure you have [`git`](https://git-scm.com/) installed so `pip` can install from a Git repository.

### Optional extras

The base install covers most commands. Extras add optional runtimes and GUI
support, installed from the same git URL:

```sh
pip install -U "nmanga[gui] @ git+https://github.com/noaione/nao-manga-rls.git"
```

| Extra | Adds |
| --- | --- |
| `gui` | PySide6, for the `nmanga-gui` manual split GUI |
| `vapoursynth` | VapourSynth + `imageseqs`/`nimages`, for `autolevel3`, `posterize2`, `imops deblur2`, VapourSynth `lookup` methods, and the orchestra `v3`/`vapoursynth` actions |
| `epub-render` | Playwright, for `epub render` |
| `denoiser` | PyTorch/ONNX stack for `torch infer` and `torch to-onnx` |
| `denoiser-ort` | Stock ONNX Runtime: CoreML on macOS, CPU elsewhere |
| `denoiser-nvidia` | CUDA/TensorRT runtime and plugins; replaces `denoiser-ort` |
| `denoiser-intel` | OpenVINO plugin; stacks on `denoiser-ort` or `denoiser-nvidia` |
| `denoiser-wgpu` | WebGPU plugin |
| `denoiser-mlx` | Apple MLX plugin (macOS 14+, Apple Silicon) |
| `dev` | Test and lint tooling |

`ort infer` needs `denoiser` plus one runtime extra; `torch infer` and `torch to-onnx` need only `denoiser`. `denoiser-nvidia` conflicts with `denoiser-ort`/`denoiser-mlx` (so `uv sync --all-extras` fails). There is no AMD extra yet; `amdgpu` is reserved.

Install several extras in one bracket:

```sh
pip install -U "nmanga[denoiser,denoiser-nvidia] @ git+https://github.com/noaione/nao-manga-rls.git" --extra-index-url https://download.pytorch.org/whl/cu132
```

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

`nmanga --help` groups commands into panels: Analyze, Auto Processing, ML
Processing, Archive Processing, Release Management, Packing Utilities, Splitting
Utilities, Image Utilities, and Configuration.

The sidebar links every page; each page lists the commands in its group.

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
