## Machine-learning processing commands

The ML commands provide three processing paths:

- `denoise` is the older Waifu2x-based workflow. It uses the configured
  Waifu2x-TensorRT system and its fixed denoise-level model family.
- `denoise-trt` uses a more fixed TensorRT workflow. The model is expected to
  be pre-compiled for TensorRT, so there is little room to change model or
  inference behavior from the command line.
- `upscale-trt` is the preferred TensorRT workflow for new model-based
  processing. It accepts an ONNX model, builds the TensorRT runtime
  automatically, and caches the compiled result for later runs.

Despite its name, `upscale-trt` also supports denoising: use a model with a
`1x` scale factor. In that case it improves the image without changing its
dimensions.

Use `identify-quality` before `denoise` when selecting denoise strength from a
JPEG-heavy source. Use `to-onnx` when a Torch or safetensors model must be
converted before it can be used by the experimental TensorRT commands. Batch
size, tile size, and tile overlap trade GPU memory against throughput and
seam quality; reduce them when the model does not fit in VRAM.

### `denoise`

Denoise images with Waifu2x-TensorRT.

`denoise` is the older Waifu2x-based wrapper. It requires an explicit denoise
level from `0` to `3`, writes processed images to a separate directory, and
uses the executable configured by `w2x_trt_path` unless `--w2x-trt-exec`
overrides it. `--tta` can improve results but increases processing time.
Larger batches and tiles can improve throughput, but consume more VRAM.

Use this command when existing Waifu2x settings or denoise levels are part of
the workflow. For a new ONNX model, prefer `upscale-trt` instead.

```text
Usage: nmanga denoise [OPTIONS] FOLDER_PATH

  Denoise all images in a directory using Waifu2x-TensorRT

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Executable Path
  -w2exe, --w2x-trt-exec TEXT  Path to waifu2x-tensorrt executable

Arguments
  FOLDER_PATH  (Required)

Options
  -dn, --denoise-level INTEGER RANGE 0<=x<=3
                              Denoise level based on waifu2x-tensorrt levels
                              (Required)
  -b, --batch-size INTEGER RANGE x>0
                              Batch size; higher values use more VRAM
                              (Default: 32)
  -t, --tile-size [64|128|256|400|640]
                              Tile size; higher values use more VRAM
                              (Default: 256)
  -p, --precision [fp16|tf32]
                              Inference precision; `tf32` requires a more
                              powerful GPU (Default: fp16)
  -tta, --tta                 Use TTA for better quality, but slower processing
  -h, --help                  Show this message and exit.
```

### `denoise-trt`

Experimental TensorRT/ONNX Runtime denoising with a supplied ONNX model.

`denoise-trt` is a more fixed TensorRT path. Its model is prepared ahead of
time, leaving limited control over model and inference behavior. It is useful
when a known pre-compiled TensorRT model must be run exactly as provided, but
it is less flexible than `upscale-trt` for trying different ONNX models or
runtime settings.

It supports recursive folder processing, GPU selection, overlapping tiles,
optional contrast stretching, and black or white padding. Contrast stretching
can improve weak input data but can also make some results worse, so compare
representative pages before processing a full release.

```text
Usage: nmanga denoise-trt [OPTIONS] FOLDER_PATH

  (Experimental) Denoise all images using TensorRT/ONNX Runtime

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given

Arguments
  FOLDER_PATH  (Required)

Options
  -m, --model FILE        ONNX model file for denoising (Required)
  -d, --device INTEGER RANGE x>=0
                          GPU device ID (Default: 0)
  -b, --batch-size INTEGER RANGE x>0
                          Batch size; higher values use more VRAM (Default: 64)
  -t, --tile-size INTEGER RANGE x>0
                          Tile size; higher values use more VRAM (Default: 128)
  -to, --tile-overlap INTEGER RANGE x>=0
                          Tile overlap (Default: 0)
  -cs, --contrast-stretch Apply contrast stretching during preprocessing; may
                          make some results worse
  -bg, --background [black|white]
                          Padding background color (Default: black)
  -h, --help              Show this message and exit.
```

### `upscale-trt`

Experimental TensorRT image upscaling with an ONNX model.

`upscale-trt` is the preferred TensorRT path for flexible model processing. It
accepts an ONNX model, automatically builds the required TensorRT runtime, and
caches compiled engines using the model and runtime settings. The first run
can take much longer while TensorRT compiles; later runs reuse the cache when
those inputs and settings match.

It shares tiling and preprocessing controls with `denoise-trt`.
`--quant-size` selects the inference data type and `--with-nvrtx` enables the
RTX-specific inference path. A model with a scale factor above `1x` changes
resolution. A `1x` model performs denoising while preserving source
dimensions, so the command name does not limit it to upscaling.

```text
Usage: nmanga upscale-trt [OPTIONS] FOLDER_PATH

  (Experimental) Upscale images using TensorRT models.

Output Options
  -o, --output DIRECTORY  Output directory (Required)

Input Options
  -r, --recursive         Recurse into subdirectories when a folder is given

Arguments
  FOLDER_PATH  (Required)

Options
  -m, --model FILE        ONNX model file (Required)
  -d, --device INTEGER RANGE x>=0
                          GPU device ID (Default: 0)
  -b, --batch-size INTEGER RANGE x>0
                          Batch size; higher values use more VRAM (Default: 64)
  -t, --tile-size INTEGER RANGE x>0
                          Tile size; higher values use more VRAM (Default: 128)
  -to, --tile-overlap INTEGER RANGE x>=0
                          Tile overlap (Default: 0)
  -cs, --contrast-stretch Apply contrast stretching during preprocessing; may
                          make some results worse
  -bg, --background [black|white]
                          Padding background color (Default: black)
  -qs, --quant-size [fp16|fp32|bf16]
                          Inference quantization size (Default: fp16)
  -rtx, --with-nvrtx      Use RTX for inference
  -h, --help              Show this message and exit.
```

### `to-onnx`

Export a Torch or safetensors model to ONNX.

`to-onnx` converts a model file for use by ONNX Runtime or TensorRT. It does
not process images. `--opset` selects the ONNX operator-set version, while
`--quant-size` controls the exported data type. `--dynamo` enables Torch
Dynamo-based optimization before export when the model supports it.

```text
Usage: nmanga to-onnx [OPTIONS] PATH_OR_ARCHIVE_FILE

  Export torch model or safetensors model to ONNX format

Arguments
  PATH_OR_ARCHIVE_FILE  (Required)

Options
  -qs, --quant-size [fp32|fp16|bf16]
  --dynamo                Use Torch Dynamo to optimize model before export
  -op, --opset INTEGER RANGE x>0
                          ONNX opset version (Default: 20)
  -h, --help              Show this message and exit.
```
