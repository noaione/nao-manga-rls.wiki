## Machine-learning processing commands

### `denoise`

Denoise images with Waifu2x-TensorRT.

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
