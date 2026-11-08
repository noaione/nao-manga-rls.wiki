## `nmanga orchestra`

`orchestra` runs an ordered JSON workflow for one or more volumes. It validates the
whole configuration before processing and runs every action for every volume in order.

Schema: [orchestrator.jsonschema](https://github.com/noaione/nao-manga-rls/blob/master/orchestrator.jsonschema) (also accepted by editors for completion).

### Command tree

```text
Usage: nmanga orchestra [OPTIONS] COMMAND [ARGS]...

Commands:
  gen         Generate a default orchestrator configuration file
  run         Run the orchestrator with the given configuration file
  run-target  Run the orchestrator action chain on a single target directory
  validate    Validate the orchestrator configuration file
```

#### `orchestra gen`

```text
Usage: nmanga orchestra gen [OPTIONS] OUTPUT_FILE
```

Creates a starter configuration; `OUTPUT_FILE` must not exist yet.

- `--title` and `--publisher` are required. `--credit` defaults to `nao`, `--email` to `noaione@protonmail.ch`.
- `--bracket-type` is `square` (default), `round`, or `curly`.
- `--volume` accepts a positive integer only. Floats and omnibus ranges are rejected; omit it for a single volume.
- `--quality` is `LQ` or `HQ`.

```sh
nmanga orchestra gen workflow.json --title "Example Manga" --publisher "Publisher" --volume 3
```

The generated file contains `$schema`, `base_path: "source"`, the volume paths (`v01`, `v02`, ...), and an initial `shift_rename` and `rename` action.

#### `orchestra run`

```text
Usage: nmanga orchestra run [OPTIONS] INPUT_FILE
```

Loads and strictly validates `INPUT_FILE`, checks that the required tools exist, then processes each configured volume. Volume directories that are missing or not directories are warned about and skipped.

Executable overrides: `--magick-exec` (default `magick`), `--pingo-exec` (default `pingo`), `--exiftool-exec` (default `exiftool`), `--cjpegli-exec` (default `cjpegli`).

A missing tool aborts the run before any image is processed.

#### `orchestra validate`

```text
Usage: nmanga orchestra validate [OPTIONS] INPUT_FILE
```

Validates the JSON and the model constraints without processing images. `--simulate` also prints the resolved first-volume workflow and dry-runs every action. Simulation only covers the first volume.

#### `orchestra run-target`

```text
Usage: nmanga orchestra run-target [OPTIONS] TARGET_DIR

Release Options
  -vol, --volume INTEGER|FLOAT|RANGE (e.g. 1-2)
                        Volume number of the target; omnibus ranges are allowed.
                        When omitted, the target is treated as a oneshot.
  -oshot, --is-oneshot  Treat the target as a oneshot
  -r, --revision INTEGER RANGE x>=1
                        Release revision (Default: 1)
  -ex, --extra-meta TEXT
                        Extra metadata for the archive filename

Execution Options
  --dry-run             Print what every action would do, without touching files

Executable Path
  -me, --magick-exec TEXT    Path to the magick executable (Default: magick)
  -pe, --pingo-exec TEXT     Path to the pingo executable (Default: pingo)
  -ee, --exiftool-exec TEXT  Path to the exiftool executable (Default: exiftool)
  -cje, --cjpegli-exec TEXT  Path to the cjpegli executable (Default: cjpegli)

Arguments
  TARGET  DIRECTORY  (Required)

Options
  --config CONFIG_FILE  Path to the orchestrator configuration file (Required)
  -h, --help            Show this message and exit.
```

Runs the configured action chain on one directory instead of the listed volumes. The target must be inside the configured `base_path` (relative to the config file) and cannot be `base_path` itself.

The target becomes an ephemeral volume: `--volume` sets its number (omnibus ranges such as `1-2` are accepted), and omitting it treats it as a oneshot. `--is-oneshot` forces oneshot naming even with a volume.

`rename` and `spreads` are refused because a target has no chapter, spread, or color-page metadata. Use `orchestra run` for those workflows.

### Execution model

Each volume starts in:

```text
<directory containing INPUT_FILE>/<base_path>/<volume.path>
```

Actions are named by kind and occurrence (`autolevel-1`, `optimize-1`, `pack-1`, ...). These names are what `volume.skip_actions` targets, so reordering actions changes them.

- Actions that write output use `<base_path>/<volume.path>` below the config directory.
- `autolevel`, `level`, `posterize`, `rescale`, `denoise`, and `upscale` make their output directory the current directory for the next action.
- `change_cwd` changes the current directory; `move_color` and `color_jpegify` do not.
- `color_jpegify` reads from `source_path/<volume.path>` and writes to the current directory unless `base_path` is set.
- `spreads` works in the current directory and moves originals to `backup/<volume directory name>`.
- `pack` uses `source_dir` if given, otherwise the current directory, and writes the archive beside that directory. A relative `source_dir` depends on the process working directory; use an absolute path when that matters.

`orchestra run-target` follows the same layout: the target's path relative to `base_path` becomes the volume path, and the resolved output directory must match the target exactly.

### Top-level JSON shape

```json
{
    "$schema": "https://raw.githubusercontent.com/noaione/nao-manga-rls/refs/heads/master/orchestrator.jsonschema",
    "title": "Example Manga",
    "publisher": "Example Publisher",
    "credit": "nao",
    "email": "noaione@protonmail.ch",
    "volumes": [
        { "path": "v01", "number": 1 }
    ],
    "actions": [
        { "kind": "rename" }
    ]
}
```

Required: `title`, `publisher`, `credit`, `email`.

Optional:

- `bracket_type`: `square`, `round`, or `curly`; default `round`. Controls credit formatting (`[nao]`, `(nao)`, `{nao}`).
- `base_path`: root directory for volumes, relative to the config file; default `source`.
- `volumes`: non-empty array of volume objects.
- `actions`: non-empty array of actions.
- `metafields`: series-wide overrides; default `{}`.

`$schema` is an editor hint and is ignored when the config is loaded.

`actions` is a discriminated union: `kind` selects the model, and action fields sit beside it.

```json
{
    "kind": "rescale",
    "rescale": { "mode": "multiply", "factor": 2 },
    "kernel": "lanczos"
}
```

Allowed `kind` values:

```text
shift_rename, spreads, rename, denoise, upscale, rescale,
autolevel, level, posterize, optimize, tagging, move_color,
color_jpegify, color_detect, pack, pause, interrupt, change_cwd
```

Nested action models reject unknown fields. Keep the exact spellings shown below, including the existing `aggresive` and `contrast_strectch`.

## Volume configuration

- `path` **required**: directory relative to `base_path`, such as `v01`.
- `number` **required**: non-negative integer or decimal, or a pair such as `[1, 2]` for an omnibus. Range endpoints are sorted ascending and must differ.
- `title`: volume title; falls back to the series title.
- `year`: four-digit year (`1000`-`9999`); default is the current year in JST.
- `oneshot`: default `false`; omits the volume number from filenames.
- `spreads`: inclusive page pairs, such as `[[2, 3], [18, 19]]`.
- `colors`: page list, `"auto"`, or `null`. `"auto"` needs `metafields.color_model` when the workflow has color-aware actions; `null` means "unknown, detect on the fly".
- `meta_naming`: `{ "tag": "Cover", "page": 0 }` entries. `page` may be an integer or an array; duplicate pages are rejected.
- `chapters`: required by `rename`.
- `extra_text`: extra filename text such as `Omnibus Edition`.
- `revision`: integer at least `1`; default `1`.
- `quality`: `LQ`, `HQ`, `auto`, or `null`; default `auto`.
- `pub_type`: default `digital`; one of `digital`, `magazine`, `scan`, `web`, `digital-raw`, `magazine-raw`, `mix`, `none`.
- `skip_actions`: per-page skip rules; see below.
- `metafields`: volume-level overrides.

### Chapters

```json
"chapters": [
    { "number": 1, "title": "Opening", "start": 0 },
    { "number": 2, "title": "Encounter", "start": 42 },
    { "number": 2.5, "title": "Bonus", "start": 78 }
]
```

`number` is non-negative and may be decimal. `start` is a zero-based page number. Starts must be unique and sorted. Each chapter ends before the next start; the last chapter is represented by its start page for renaming.

### Metadata naming

```json
"meta_naming": [
    { "tag": "Cover", "page": 0 },
    { "tag": "ToC", "page": [4, 5] },
    { "tag": "Colophon", "page": 180 }
]
```

Tags become filename metadata during `rename`.

### Series and volume metafields

```json
"metafields": {
    "quality_maps": { "LQ": 1500, "HQ": 2000 },
    "color_model": "models/ogsov.npz"
}
```

- `quality_maps`: height thresholds for LQ/HQ suffixes; defaults `1500` and `2000`.
- `color_model`: ML color-detection model; required when `colors` is `"auto"` and a color-aware action exists.

Volume `metafields` currently supports a rescale override:

```json
"metafields": {
    "rescale": { "mode": "height", "height": 2400 }
}
```

It is used by `rescale` and by the optional post-upscale rescale; the action's kernel still applies.

### Per-page skip rules

```json
"skip_actions": [
    { "step": "autolevel-1", "action": "copy", "pages": [0, 4] }
]
```

- `step`: generated action name, such as `autolevel-1`.
- `action`: `ignore` (drop the page), `copy` (copy unchanged), or `move` (move unchanged).
- `pages`: non-empty list of page numbers.

Consumed by `autolevel`, `level`, `posterize`, `rescale`, `denoise`, `upscale`, and `color_jpegify`. Other actions accept the field but ignore it.

## Conditional action schema

Every action accepts optional `conditions`:

```json
"conditions": {
    "op": "condition",
    "field": "some_context_value",
    "operator": "==",
    "value": true
}
```

Rule forms: `condition` (`field`/`operator`/`value`), `and`, `or`, and `not` (with a nested `rule`). `and`/`or` need at least one rule and can nest. Operators: `==`, `is`, `!=`, `not is`, `>`, `<`, `>=`, `<=`, `in`, `not in`. A value starting with `ctx:` is a context-variable reference.

**Not evaluated yet:** `orchestra run` iterates every action regardless of `conditions`. Treat them as reserved syntax.

## Action reference

All actions accept `conditions`. Omitted fields use the defaults below. Where an action has `threads`, it defaults to the machine's CPU count.

### `shift_rename`

Renumbers images in the current directory in place (does not change the current directory).

- `start`: starting index, default `0`.
- `title`: optional title override.
- `reverse`: number pages bottom up; default `false`.
- `spreads_aware`: keep spread ranges together; default `false`.

```json
{
    "kind": "shift_rename",
    "start": 0,
    "reverse": false,
    "spreads_aware": true
}
```

The action computes a safe rename order itself (right shifts descending, left shifts ascending), validates the whole plan first, never replaces an existing file, and rolls back a partial failure. If no safe order exists, nothing is renamed.

### `spreads`

Joins the pairs in `volume.spreads` in the current directory, then moves the originals to `backup/<volume directory name>`.

- `direction`: `ltr` or `rtl`; default `ltr`.
- `quality`: `1`-`100`; default `100`.
- `output_fmt`: `auto`, `jpg`, or `png`; default `auto`.
- `pillow`: use Pillow instead of ImageMagick; default `false`.
- `threads`: at least `1`; default CPU count.

Requires `magick` unless `pillow` is true.

```json
{
    "kind": "spreads",
    "direction": "rtl",
    "output_fmt": "png",
    "pillow": true,
    "threads": 4
}
```

### `rename`

Renames images in place using the daiz-like release scheme (chapters, metadata names, quality, publication).

- `title`: optional title override.
- `volume_filename`: default `true`. Uses the volume number in the source filename when available, otherwise `volume.number_fallback`. Oneshot volumes omit the volume number. `false` always uses `number_fallback`.

Filenames must match nmanga's expected page/chapter pattern. Missing chapters, regex mismatches, or filename conflicts abort the action.

```json
{ "kind": "rename", "title": null, "volume_filename": true }
```

### `denoise`

Denoises with `nmanga ort infer`, writes PNG, and makes `base_path/<volume.path>` the current directory. Uses the ONNX Runtime backend selected by `backend`.

Required: `model` (ONNX file).

- `device_id`: default `0`.
- `batch_size`: at least `1`; default `64`.
- `tile_size`: at least `64`; default `128`.
- `tile_overlap`: total overlap between neighbouring tiles (stride is `tile_size - tile_overlap`); default `0`; must be smaller than `tile_size`.
- `background`: `black` or `white`; default `black`. Only pads non-overlapping runs; overlapping runs replicate the page edge.
- `contrast_strectch`: default `false` (schema spelling).
- `tta`: average each batch over its 8 flips/rotations (test-time augmentation); default `false`, about 8x slower.
- `backend`: `auto` (default) or `trt-rtx`, `trt`, `cuda`, `amdgpu`, `migraphx`, `openvino`, `coreml`, `mlx`, `webgpu`.
- `data_type`: `fp32`, `fp16`, or `bf16`; default `fp16`.
- `workspace_size`: TensorRT workspace in MiB; default `null` (75% of GPU memory).
- `enable_cuda_graph`: default `true` (TRT-RTX only).
- `strict_ep`: fail instead of falling back to another provider; default `false`.
- `base_path`: default `denoised`.

Requires the `onnxruntime`, `einops`, and `numpy` packages; a backend's vendor runtime or plugin must be installed separately (see [ML processing](ml-processing)).

```json
{ "kind": "denoise", "model": "models/denoiser.onnx", "backend": "auto", "base_path": "denoised" }
```

### `upscale`

Upscales with `nmanga ort infer`, writes PNG, and makes `base_path/<volume.path>` the current directory. Shares the `denoise` fields.

- `base_path`: default `upscaled`.
- `rescale`: optional post-upscale `{ "target": ..., "kernel": ... }`.

```json
{
    "kind": "upscale",
    "model": "models/upscaler.onnx",
    "rescale": { "target": { "mode": "height", "height": 2400 }, "kernel": "lanczos" }
}
```

`volume.metafields.rescale` overrides `rescale.target` for that volume.

### `rescale`

Rescales with Pillow, writes PNG, and makes `base_path/<volume.path>` the current directory.

Required: `rescale` (target object) and `kernel` (see [kernels](#resize-kernels)).

- `base_path`: default `rescaled`.
- `threads`: at least `1`; default CPU count.
- `gray_kernel`: optional separate kernel for gray pages.
- `param_a` / `param_b`: optional kernel parameters.
- `gray_param_a` / `gray_param_b`: parameters for `gray_kernel`.

```json
{
    "kind": "rescale",
    "rescale": { "mode": "fit", "width": 1600, "height": 2400 },
    "kernel": "lanczos"
}
```

### `autolevel`

Applies automatic levels. `v1`/`v2` use Pillow; `v3` runs the same decisions in VapourSynth and is much faster. Black-and-white pages are converted to gray; color pages keep color and are levelled per plane. Makes `base_path/<volume.path>` the current directory.

- `base_path`: default `leveled`.
- `upper_limit`: `1`-`255`; default `60`.
- `peak_offset`: `-20`-`20`; default `0`.
- `min_peak_pct`: `0`-`100` or `null`; default `0.25`.
- `min_prominence_pct`: `0`-`100` or `null`; default `null`.
- `skip_white`: default `true`.
- `skip_color`: copy color pages without leveling; default `false`.
- `algorithm`: `v1`, `v2`, `v3`; default `v2`.
- `cache_mb`: `64`-`8192`; default `512` (`v3` only).
- `prefetch`: `0` or more; default `16` (`v3` only; `0` disables).
- `dump_stats`: write `<volume.path>.autolevel.json`; default `false`.
- `threads`: at least `1`; default CPU count.

`v1`/`v2` need `numpy` and `scipy`; `v3` needs `vapoursynth`, `xyz.n4o.nimages`, and `xyz.n4o.imgseqs`.

```json
{
    "kind": "autolevel",
    "base_path": "leveled",
    "skip_color": true,
    "threads": 4
}
```

### `level`

Applies fixed levels with Pillow, writes PNG, and updates the current directory.

- `black_level` **required**: `0`-`255`.
- `white_level`: `0`-`255`; default `255`.
- `base_path`: default `leveled`.
- `skip_color`: copy color pages; default `false`.
- `threads`: at least `1`; default CPU count.

### `posterize`

Reduces black-and-white pages to a bit depth; color pages are copied. Writes PNG and updates the current directory.

- `base_path`: default `posterized`.
- `bpc`: `1`-`8` or `"auto"`; default `4`.
- `threshold`: `0`-`1`; default `0.01` (for `auto`).
- `mode`: `pillow` (default), `magick`, or `vapoursynth`.
- `method`: `even` or `lloyd`; default `lloyd`.
- `cache_mb`: `64`-`8192`; default `512` (`vapoursynth` only).
- `prefetch`: `0` or more; default `16` (`vapoursynth` only).
- `ssimulacra2`: optional `{ "enabled": bool, "minimum": 0..100 }`; failing pages are copied from the source. Used by `pillow` and `vapoursynth`.
- `threads`: at least `1`; default CPU count.

`magick` mode needs `magick`; `vapoursynth` mode needs `vapoursynth`, `xyz.n4o.nimages`, and `xyz.n4o.imgseqs`; the SSIMULACRA2 check also needs `com.lumen.vship`.

```json
{
    "kind": "posterize",
    "bpc": "auto",
    "mode": "vapoursynth",
    "ssimulacra2": { "enabled": true, "minimum": 80 }
}
```

### `optimize`

Optimizes images in the current directory in place with Pingo. Does not change the current directory.

- `aggresive`: default `false` (schema spelling). Pingo aggressive mode can force grayscale.
- `limiter`: optional suffix limiter such as `.png` or `.jpg`; default `null`.

Requires `pingo`.

### `tagging`

Writes release metadata into images in the current directory with ExifTool. Title and metadata come from the series/volume config unless overridden.

- `title`: optional title override.
- `threads`: at least `1`; default CPU count.

Requires `exiftool`.

### `move_color`

Moves detected color pages into `base_path/<volume.path>` (default `colors`). This is a move, not a copy, and the current directory does not change.

- `base_path`: default `colors`.

Color pages come from `volume.colors`, `color_detect`, or the configured color model.

### `color_jpegify`

Converts detected color pages to JPEG with `cjpegli`. Reads `source_path/<volume.path>` (default `colors`); writes to the current directory unless `base_path` is set.

- `base_path`: output base path; default `null` (current directory).
- `quality`: `1`-`100`; default `95`.
- `source_path`: default `colors`.
- `threads`: at least `1`; default CPU count.

Requires `cjpegli`. Originals stay in the source directory.

### `color_detect`

Detects color pages and stores the page numbers for later color-aware actions. Produces no image output and has no action-specific fields. Run it before actions that need the detected pages.

- `volume.colors` list: used as-is.
- `"auto"`: ML detection with `metafields.color_model`.
- `null`: detect on the fly.

### `pack`

Packs the volume. The archive is written beside the source directory, using series/volume metadata; the configured email becomes the archive comment.

- `output_mode`: `folder`, `cbz`, `cb7`, or `epub`; default `cbz`.
- `source_dir`: path override; default `null` (current directory).
- `compress_level`: `0`-`9`; default `7`.

### `change_cwd`

Changes the directory used by later actions:

```text
<config directory>/<directory>/<volume.path>
```

`directory` is required.

### `pause`

Pauses until the user confirms (`Continue the action chain?`). A negative answer repeats the prompt. `message` is an optional line logged before the prompt. Simulation logs it without waiting.

### `interrupt`

Interactive checkpoint that can stop the chain (`Do you want to interrupt the action chain?`). `whole_chain` (default `true`) also stops the remaining volumes; `false` continues with the next volume. Simulation logs it without waiting.

## Rescale targets

`rescale` and `upscale.rescale.target` use a `mode`-discriminated object:

```json
{ "mode": "exact", "width": 1600, "height": 2400 }
```

- `exact`: `width` and `height` required, each at least `1`.
- `width`: `width` required; height keeps aspect ratio.
- `height`: `height` required; width keeps aspect ratio.
- `fit`: maximum `width` and `height`; aspect ratio preserved.
- `multiply`: positive `factor`, such as `0.5` or `2`.

### Resize kernels

```text
nearest, box, bicubic, bilinear, catmull_rom, mitchell,
gaussian, lanczos, lanczossharp, hamming, hanning, hermite,
blackman, quadratic, jinc, sinc, sincfast, kaiser, welsh,
parzen, bohman, bartlett, lagrange, robidoux, robidouxsharp,
cosine, spline
```

## Complete workflow example

Joins spreads, levels black-and-white pages, moves and JPEGifies color pages, optimizes, renames, tags, and packs:

```json
{
    "$schema": "https://raw.githubusercontent.com/noaione/nao-manga-rls/refs/heads/master/orchestrator.jsonschema",
    "title": "Example Manga",
    "publisher": "Example Publisher",
    "credit": "nao",
    "email": "noaione@protonmail.ch",
    "bracket_type": "round",
    "base_path": "source",
    "volumes": [
        {
            "path": "v01",
            "number": 1,
            "year": 2026,
            "spreads": [[2, 3], [18, 19]],
            "colors": [0, 1, 2],
            "chapters": [
                { "number": 1, "title": "Opening", "start": 0 },
                { "number": 2, "title": "Encounter", "start": 42 }
            ],
            "meta_naming": [
                { "tag": "Cover", "page": 0 },
                { "tag": "ToC", "page": 4 }
            ],
            "skip_actions": [
                { "step": "autolevel-1", "action": "copy", "pages": [0] }
            ]
        }
    ],
    "actions": [
        { "kind": "spreads", "direction": "ltr", "pillow": true, "threads": 4 },
        { "kind": "autolevel", "base_path": "final", "skip_color": true, "threads": 4 },
        { "kind": "move_color", "base_path": "colors" },
        {
            "kind": "color_jpegify",
            "source_path": "colors",
            "base_path": "final",
            "quality": 98,
            "threads": 4
        },
        { "kind": "optimize", "limiter": ".png" },
        { "kind": "rename" },
        { "kind": "tagging" },
        { "kind": "pack", "output_mode": "cbz", "compress_level": 7 }
    ]
}
```

```sh
nmanga orchestra validate workflow.json --simulate
nmanga orchestra run workflow.json
```
