## Machine-learning processing commands

The ML work is split into two command groups:

- `ort` runs ONNX models through ONNX Runtime. `ort infer` denoises with a `1x` model and upscales with a `x2` or `x4` model, while `ort backends` reports what this machine can actually run.
- `torch` runs a checkpoint directly on PyTorch, without ONNX Runtime, and exports a PyTorch or safetensors model to ONNX for the `ort` path.

Both groups are experimental and need the `denoiser` extra. `ort` also needs a runtime extra: `denoiser-ort` for the stock ONNX Runtime (CoreML on macOS, CPU everywhere else), `denoiser-nvidia` for CUDA, TensorRT and TensorRT RTX, `denoiser-intel` for OpenVINO, `denoiser-wgpu` for WebGPU, or `denoiser-mlx` for Apple MLX. `denoiser-nvidia` replaces the stock runtime, so it cannot be combined with `denoiser-ort` or `denoiser-mlx`; `denoiser-intel` can sit on top of either. `torch` needs only `denoiser`. There is no AMD extra yet: `amdgpu` is a reserved backend name, and no extra ships MIGraphX.

`ort infer` exposes batch size, tile size and tile overlap to trade VRAM against throughput and seam quality. `torch infer` runs FP32 at batch 1 and uses its own tiling. Reduce the tile size first when a model does not fit in VRAM.

## `ort` command group

Run ONNX models with ONNX Runtime on the backend of your choice.

```text
Usage: nmanga ort [OPTIONS] COMMAND [ARGS]...

  (Experimental) Run ONNX models with ONNX Runtime, on the backend of your choice

Commands
  backends  Show which inference backends this machine can actually run.
  infer     (Experimental) Denoise or upscale images by running an ONNX model over them.

Supported backends:
- auto — pick the best backend this machine offers, in this order: trt, cuda, migraphx, openvino, mlx, coreml, webgpu
- trt-rtx — NVIDIA TensorRT RTX (keeps the precision the model declares, compiles an engine on first use)
- trt — NVIDIA TensorRT (builds and caches one engine per optimization profile)
- cuda — NVIDIA CUDA
- amdgpu — native AMD provider, not implemented yet (use migraphx for AMD GPUs today)
- migraphx — AMD MIGraphX (ROCm)
- openvino — Intel OpenVINO (CPU, GPU or NPU)
- coreml — Apple CoreML
- mlx — Apple MLX
- webgpu — WebGPU
```

### `nmanga ort backends`

Show which inference backends this machine can actually run.

The command prints the installed ONNX Runtime version, then one row per backend with its availability and the raw provider behind it, and finishes with the backend `auto` would pick. `--raw` also lists the raw ONNX Runtime provider names and plugin device names, which is useful when a backend is missing.

```text
Usage: nmanga ort backends [OPTIONS]

  Show which inference backends this machine can actually run.

Options
  --raw       Also list the raw ONNX Runtime provider and plugin device names
  -h, --help  Show this message and exit.
```

### `nmanga ort infer`

Denoise or upscale images by running an ONNX model over them. The input must be a folder; archives are not accepted. A `1x` model denoises while keeping the page dimensions, and a `x2` or `x4` model upscales.

Output is always PNG named after the source stem, so `page-001.jpg` becomes `page-001.png` in the output directory. `--recursive` keeps the relative subdirectory layout, so two nested folders with the same leaf name cannot overwrite each other.

With a TensorRT backend, the engine is built and cached for the model and its settings on first use; the first run can take 20-25 minutes, and later runs reuse the cache when the model and settings match.

```text
Usage: nmanga ort infer [OPTIONS] FOLDER_PATH

  (Experimental) Denoise or upscale images by running an ONNX model over them.

Output Options
  -o, --output DIRECTORY  The output directory/file to save the results (Required)

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)

Arguments
  FOLDER_PATH  (Required)

Options
  -m, --model FILE                    The ONNX model file to run, a x1 model denoises and a
                                      x2/x4 model upscales (Required)
  -d, --device INTEGER RANGE x>=0     The GPU device ID to use for processing (Default: 0)
  -be, --backend [auto|trt-rtx|trt|cuda|amdgpu|migraphx|openvino|coreml|mlx|webgpu]
                                      The inference backend to use, naming one makes it
                                      mandatory (see `nmanga ort --help`) (Default: auto)
  -b, --batch-size INTEGER RANGE x>0  The batch size to use for processing images, higher
                                      values use more VRAM (Default: 64)
  -t, --tile-size INTEGER RANGE x>0   The tile size to use for processing images, higher
                                      values use more VRAM (Default: 128)
  -to, --tile-overlap INTEGER RANGE x>=0
                                      The tile overlap to use for processing images (Default: 0)
  -cs, --contrast-stretch             Apply contrast stretching in pre-processing; can make
                                      some results worse
  -bg, --background [black|white]     The background color to use for padding (Default: black)
  -qs, --quant-size [fp16|fp32|bf16]  The precision to build the engine for (Default: fp16)
  -ws, --workspace-size INTEGER RANGE x>0
                                      The TensorRT workspace limit in MiB, defaults to 75% of
                                      the total GPU memory
  -cg, --cuda-graph / --no-cuda-graph Enable CUDA graph replay for the TensorRT RTX engine
                                      (Default: enabled)
  -sep, --strict-ep                   Fail when `auto` cannot use the backend it picked,
                                      instead of running on whatever loaded
  --no-cpu                            Disable CPU fallback for execution provider
  -h, --help                          Show this message and exit.
```

- The tile overlap must be non-negative and less than half the tile size.
- Naming a backend with `--backend` makes it mandatory instead of letting `auto` pick the first available one.
- `auto` never picks `trt-rtx`; request it by name, since it compiles an engine on first use.
- `--workspace-size` only affects the TensorRT builders. `--cuda-graph` only affects the TensorRT RTX engine.
- `--strict-ep` fails instead of silently running on another execution provider when `auto` cannot use the backend it picked; `--no-cpu` removes the CPU fallback entirely.
- The [orchestra](orchestra) `denoise` and `upscale` actions run this command with the same runtime settings.

## `torch` command group

Run Machine Learning models directly with PyTorch, or export them to ONNX.

```text
Usage: nmanga torch [OPTIONS] COMMAND [ARGS]...

  (Experimental) Run Machine Learning models directly with PyTorch, or export them to ONNX

Commands
  infer    (Experimental) Upscale images with a PyTorch checkpoint model, without ONNX Runtime.
  to-onnx  Export torch model or safetensors model to ONNX format
```

### `nmanga torch infer`

Upscale images with a PyTorch checkpoint model, without ONNX Runtime. The checkpoint is loaded by resselt, which detects the architecture, so the stored dtypes come from the tensors rather than the filename. A `.safetensors` or `.pth` checkpoint is accepted. Inference is FP32 at batch 1, with no autocast.

`--preset fast` applies the adapted lean FDAT rewrites to an independent copy of the model; `--preset original` runs the untouched model as loaded by resselt. Tiling is the validated JaNai one, not the ONNX tiler: `--tile-overlap` is the total overlap between two neighbouring tiles, the stride is the tile size minus the overlap, and partial edge tiles are replicate-padded. A `--tile-size 256 --tile-overlap 32` run therefore uses a 224px stride, which is not the same page as the ONNX tiler's 192px stride.

`--compile` wraps the prepared model with `torch.compile`. It is validated only for the CUDA `fast` recipe and is refused with another preset or a non-CUDA device. Before processing starts, the command prints the detected architecture, scale factor, stored checkpoint dtypes, runtime dtype, device, recipe, memory layout and tiling. Output is PNG named after the source stem.

```text
Usage: nmanga torch infer [OPTIONS] FOLDER_PATH

  (Experimental) Upscale images with a PyTorch checkpoint model, without ONNX Runtime.

Output Options
  -o, --output DIRECTORY  The output directory/file to save the results (Required)

Input Options
  -r, --recursive  Recursively lookup in subdirectories (only when a folder is given)

Arguments
  FOLDER_PATH  (Required)

Options
  -m, --model FILE                   The safetensors checkpoint to run with PyTorch; `.pth`
                                     checkpoints are accepted too (Required)
  -d, --device [auto|cpu|cuda:N]     The device to run the model on: auto picks CUDA when it
                                     is available (Default: auto)
  --preset [fast|original]           The inference recipe: `fast` applies the adapted lean
                                     rewrites, `original` runs the untouched model as loaded
                                     by resselt (Default: fast)
  -c, --compile / --no-compile       Wrap the prepared model with torch.compile (CUDA `fast`
                                     recipe only) (Default: no-compile)
  -t, --tile-size INTEGER RANGE x>0  The fixed tile size used for inference, a different size
                                     needs its own validation (Default: 256)
  -to, --tile-overlap INTEGER RANGE x>=0
                                     Total overlap between two neighbouring tiles (stride is
                                     tile-size minus this), must be below the tile size (Default: 32)
  -h, --help                         Show this message and exit.
```

- The tile overlap must be smaller than the tile size.
- On an out-of-memory error, lower `--tile-size` or drop `--compile`; the command reports the resolved settings with the failure.
- The `denoiser` extra brings the Triton dependency that `torch.compile` needs on Windows and Linux.

### `nmanga torch to-onnx`

Export a Torch or safetensors model to ONNX format. It does not process images. The input can be a `.pt`, `.pth` or `.safetensors` model file, or a folder containing them.

Each model is exported next to its source as `<name>_<quant-size>_op<opset>.onnx`, with `_dynamo` appended when `--dynamo` is used. An existing output file is skipped instead of overwritten.

```text
Usage: nmanga torch to-onnx [OPTIONS] PATH_OR_ARCHIVE_FILE

  Export torch model or safetensors model to ONNX format

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

Options
  -qs, --quant-size [fp32|fp16|bf16]  The Torch dtype to load and export the model in
                                      (Default: fp32)
  --dynamo                            Use torch dynamo to optimize the model before exporting
                                      to ONNX
  -op, --opset INTEGER RANGE x>0      The ONNX opset version to use for exporting the model
                                      (Default: 20)
  -h, --help                          Show this message and exit.
```
