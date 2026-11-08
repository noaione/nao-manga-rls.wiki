## Machine-learning processing commands

Two experimental groups: `ort` runs ONNX models on ONNX Runtime, and `torch` runs a checkpoint on PyTorch or exports it to ONNX.

Both need the `denoiser` extra; `ort` also needs a runtime: `denoiser-ort` (stock, CoreML on macOS), `denoiser-nvidia` (CUDA/TensorRT), `denoiser-intel` (OpenVINO, adds on top of either), `denoiser-wgpu`, or `denoiser-mlx` (Apple). `denoiser-nvidia` conflicts with `denoiser-ort`/`denoiser-mlx`; there is no AMD extra, so `amdgpu` is reserved.

## `ort` command group

```text
Usage: nmanga ort [OPTIONS] COMMAND [ARGS]...

  (Experimental) Run ONNX models with ONNX Runtime, on the backend of your choice

Commands
  backends  Show which inference backends this machine can actually run.
  infer     (Experimental) Denoise or upscale images by running an ONNX model over them.
```

- `auto` — first available of trt, cuda, migraphx, openvino, mlx, coreml, webgpu.
- `trt-rtx` — TensorRT RTX, keeps the declared precision, engine compiled on first use.
- `trt` — TensorRT, cached engine per optimization profile.
- `cuda`, `migraphx` (ROCm), `openvino` (CPU/GPU/NPU), `coreml`, `mlx`, `webgpu`, `amdgpu` (reserved).

### `nmanga ort backends`

Prints the runtime version, backend status, and what `auto` would pick; `--raw` adds provider and device names.

```text
Usage: nmanga ort backends [OPTIONS]

  Show which inference backends this machine can actually run.

Options
  --raw       Also list the raw ONNX Runtime provider and plugin device names
  -h, --help  Show this message and exit.
```

### `nmanga ort infer`

Denoise with a `1x` model (dimensions unchanged) or upscale with `x2`/`x4`; the input must be a folder. Output is PNG named after the source stem, and `--recursive` mirrors subfolders without leaf-name collisions. TensorRT builds and caches an engine on first use, which can take 20-25 minutes.

```text
Usage: nmanga ort infer [OPTIONS] FOLDER_PATH

  (Experimental) Denoise or upscale images by running an ONNX model over them.

Options
  -o, --output DIRECTORY  Output directory/file (Required)
  -r, --recursive  Recurse into subdirectories (folder input only)
  -m, --model FILE  ONNX model; x1 denoises, x2/x4 upscales (Required)
  -d, --device INTEGER RANGE x>=0  GPU device ID (Default: 0)
  -be, --backend [auto|trt-rtx|trt|cuda|amdgpu|migraphx|openvino|coreml|mlx|webgpu]
      Inference backend; naming one makes it mandatory (Default: auto)
  -b, --batch-size INTEGER RANGE x>0  Batch size; higher uses more VRAM (Default: 64)
  -t, --tile-size INTEGER RANGE x>0  Tile size; higher uses more VRAM (Default: 128)
  -to, --tile-overlap INTEGER RANGE x>=0  Total overlap between neighbouring tiles (Default: 0)
  -cs, --contrast-stretch  Apply contrast stretching; can worsen some results
  --tta  Average each batch over its 8 flips/rotations; about 8x slower
  -bg, --background [black|white]  Padding background, non-overlapping runs only (Default: black)
  -qs, --quant-size [fp16|fp32|bf16]  Engine precision (Default: fp16)
  -ws, --workspace-size INTEGER RANGE x>0  TensorRT workspace in MiB (Default: 75% of GPU memory)
  -cg, --cuda-graph / --no-cuda-graph  CUDA graph replay for TensorRT RTX (Default: enabled)
  -sep, --strict-ep  Fail when `auto` cannot use the picked backend instead of falling back
  --no-cpu  Disable CPU fallback
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

- Tiling uses the waifu2x overlap-add: `--tile-overlap` is the total overlap between two tiles, so the stride is `tile - overlap` and it must be smaller than the tile size.
- Overlapping runs replicate the page edge instead of padding with `--background`, so the outer tiles don't pick up a black/white border; `--background` only applies to non-overlapping runs.
- `--tta` averages each batch over its 8 flips/rotations (test-time augmentation), for about 8x the inference time.
- The model is fed the precision it declares (fp16/fp32), and a short final batch is padded up to a static model's declared batch.
- Naming `--backend` makes it mandatory; `auto` never picks `trt-rtx`.
- `--workspace-size` and `--cuda-graph` only apply to TensorRT.
- [orchestra](orchestra) `denoise`/`upscale` use the same settings.

## `torch` command group

```text
Usage: nmanga torch [OPTIONS] COMMAND [ARGS]...

  (Experimental) Run Machine Learning models directly with PyTorch, or export them to ONNX

Commands
  infer    (Experimental) Upscale images with a PyTorch checkpoint model, without ONNX Runtime.
  to-onnx  Export torch model or safetensors model to ONNX format
```

### `nmanga torch infer`

Runs a `.safetensors` or `.pth` checkpoint through PyTorch in FP32 at batch 1, without ONNX Runtime. `--preset fast` applies the lean FDAT rewrite; `original` runs the checkpoint untouched. The resolved architecture, dtypes and tiling are printed first; output is PNG named after the source stem.

```text
Usage: nmanga torch infer [OPTIONS] FOLDER_PATH

  (Experimental) Upscale images with a PyTorch checkpoint model, without ONNX Runtime.

Options
  -o, --output DIRECTORY  Output directory/file (Required)
  -r, --recursive  Recurse into subdirectories (folder input only)
  -m, --model FILE  Safetensors checkpoint; `.pth` also accepted (Required)
  -d, --device [auto|cpu|cuda:N]  Device; auto picks CUDA when available (Default: auto)
  --preset [fast|original]  `fast` applies the lean rewrites; `original` runs as loaded (Default: fast)
  -c, --compile / --no-compile  Wrap with torch.compile (CUDA `fast` only) (Default: no-compile)
  -t, --tile-size INTEGER RANGE x>0  Fixed tile size (Default: 256)
  -to, --tile-overlap INTEGER RANGE x>=0  Total overlap; stride = tile - overlap (Default: 32)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

- JaNai tiling: edge tiles are replicate-padded, so 256/32 uses a 224px stride. The ONNX tiler now uses the same `tile - overlap` stride, but the two still differ in how tiles are blended.
- `--compile` is CUDA/`fast` only and needs Triton; on out-of-memory, lower `--tile-size` or drop it (the error lists the resolved settings).

### `nmanga torch to-onnx`

Exports `.pt`, `.pth` or `.safetensors` models to ONNX; it does not process images. Files are written next to the source as `<name>_<quant>_op<opset>.onnx` (`_dynamo` with `--dynamo`), and existing output is skipped.

```text
Usage: nmanga torch to-onnx [OPTIONS] PATH_OR_ARCHIVE_FILE

  Export torch model or safetensors model to ONNX format

Options
  -qs, --quant-size [fp32|fp16|bf16]  Torch dtype to load and export (Default: fp32)
  --dynamo  Optimize with torch dynamo before export
  -op, --opset INTEGER RANGE x>0  ONNX opset version (Default: 20)
  -h, --help  Show this message and exit.

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)
```
