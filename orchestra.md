## `nmanga orchestra`

`orchestra` runs an ordered JSON workflow against one or more manga volumes. It validates the complete configuration before processing, then runs every action for every volume in `actions` order.

Canonical generated schema: [orchestrator.jsonschema](https://github.com/noaione/nao-manga-rls/blob/master/orchestrator.jsonschema). The schema URL is also accepted by editors for completion and validation.

### Command tree

```text
Usage: nmanga orchestra [OPTIONS] COMMAND [ARGS]...

Commands:
  gen       Generate a default orchestrator configuration file
  run       Run the orchestrator with the given configuration file
  validate  Validate the orchestrator configuration file
```

#### `orchestra gen`

```text
Usage: nmanga orchestra gen [OPTIONS] OUTPUT_FILE
```

Creates a starter configuration. `OUTPUT_FILE` must not already exist.

```sh
nmanga orchestra gen workflow.json \
  --title "Example Manga" \
  --publisher "Example Publisher" \
  --volume 3 \
  --quality HQ
```

Options:

- `--title TEXT` and `--publisher TEXT` are required.
- `--credit TEXT` defaults to `nao`.
- `--email TEXT` defaults to `noaione@protonmail.ch`.
- `--bracket-type [square|round|curly]` defaults to `square`.
- `--volume INTEGER` creates volumes `1` through `N`; omit it to create one volume. The help text advertises float and range input, but current generator code rejects floats and omnibus ranges. Use a positive integer here.
- `--quality [LQ|HQ]` sets generated volume quality.

Generated file includes `$schema`, `base_path: "source"`, volume paths `v01`, `v02`, and so on, plus initial `shift_rename` and `rename` actions.

#### `orchestra run`

```text
Usage: nmanga orchestra run [OPTIONS] INPUT_FILE
```

Loads and strictly validates `INPUT_FILE`, detects required tools, then processes each configured volume. A missing or non-directory volume path is warned and skipped.

Executable overrides:

- `--magick-exec TEXT` defaults to `magick`.
- `--pingo-exec TEXT` defaults to `pingo`.
- `--exiftool-exec TEXT` defaults to `exiftool`.
- `--cjpegli-exec TEXT` defaults to `cjpegli`.

The runner detects binary tools from actions before processing volumes. It also checks Python packages required by ML and auto-level actions. A required tool missing from the system aborts the run before image processing starts.

#### `orchestra validate`

```text
Usage: nmanga orchestra validate [OPTIONS] INPUT_FILE
```

Validates JSON and Pydantic model constraints without processing images. `--simulate` additionally prints the resolved first-volume workflow and calls every action in dry-run mode. Simulation uses only the first volume; it does not validate the real output of every volume.

### Execution model

For each volume, the initial current directory is:

```text
<directory containing INPUT_FILE>/<base_path>/<volume.path>
```

The runner creates a fresh worker context per volume. Actions are named internally by their kind and one-based occurrence:

```text
autolevel-1
autolevel-2
optimize-1
pack-1
```

These names matter for `volume.skip_actions`. Reordering or adding an action can change later step numbers.

Actions that write to a `base_path` normally write to:

```text
<directory containing INPUT_FILE>/<base_path>/<volume.path>
```

Several image actions then make that output directory the current directory for the next action. `optimize`, `rename`, `tagging`, and `pack` otherwise operate on the current directory or an explicit source.

Important current path behavior:

- `autolevel`, `level`, `posterize`, `rescale`, `denoise`, and `upscale` update current directory to their output directory.
- `change_cwd` sets current directory to `<config directory>/<directory>/<volume.path>`.
- `move_color` moves images away from current directory but does not change current directory.
- `color_jpegify` reads `source_path/<volume.path>` and writes to current directory unless `base_path` is set; it does not change current directory.
- `spreads` joins images in current directory and moves originals to `backup/<current volume directory name>`.
- `pack` uses `source_dir` when supplied, otherwise current directory. Archive output is written beside that source directory.
- A later action sees earlier action output only when the earlier action updates current directory or the later action explicitly points to that output.
- `pack.source_dir` is passed directly as a `Path`; use an absolute path when its location must not depend on the process working directory.

### Top-level JSON shape

Minimal valid shape:

```json
{
    "$schema": "https://raw.githubusercontent.com/noaione/nao-manga-rls/refs/heads/master/orchestrator.jsonschema",
    "title": "Example Manga",
    "publisher": "Example Publisher",
    "credit": "nao",
    "email": "noaione@protonmail.ch",
    "volumes": [
        {
            "path": "v01",
            "number": 1
        }
    ],
    "actions": [
        {
            "kind": "rename"
        }
    ]
}
```

Required top-level fields:

- `title`: series title.
- `publisher`: publisher name.
- `credit`: ripper credit used in metadata and filenames.
- `email`: email written to archive/image metadata.

Optional top-level fields:

- `bracket_type`: `square`, `round`, or `curly`; default `round`. Controls credit formatting such as `[nao]`, `(nao)`, or `{nao}`.
- `base_path`: root directory for volume paths; default `source`.
- `volumes`: non-empty array of volume objects.
- `actions`: non-empty array of action objects.
- `metafields`: series-wide overrides; default is an empty object.

`$schema` is an editor hint included by `orchestra gen`. It is not an OrchestratorConfig field and is ignored when the configuration is loaded.

The `actions` array is a discriminated union. The `kind` value selects exactly one action model, so action-specific fields belong beside `kind`:

```json
{
    "kind": "rescale",
    "rescale": {
        "mode": "multiply",
        "factor": 2
    },
    "kernel": "lanczos"
}
```

The complete allowed `kind` list is:

```text
shift_rename, spreads, rename, denoise, upscale, rescale,
autolevel, level, posterize, optimize, tagging, move_color,
color_jpegify, color_detect, pack, pause, interrupt, change_cwd
```

Nested action models generally reject unknown fields. Use the exact spellings shown below, including existing schema spellings `aggresive` and `contrast_strectch`.

## Volume configuration

Each object in `volumes` describes one directory and its release metadata.

- `path` **required**: directory relative to `base_path`, for example `v01`.
- `number` **required**: non-negative integer or decimal, or a two-number array such as `[1, 2]` for an omnibus. Range endpoints are normalized into ascending order and must differ.
- `title`: optional volume title. Falls back to series `title` for renaming, tagging, and packing.
- `year`: four-digit year from `1000` to `9999`; default is current year in JST.
- `oneshot`: boolean, default `false`. Omits volume number from one-shot archive/tag names.
- `spreads`: array of inclusive page pairs, for example `[[2, 3], [18, 19]]`.
- `colors`: list of page numbers, or `"auto"`. `"auto"` requires `metafields.color_model` when the workflow contains color-aware actions.
- `meta_naming`: array of `{ "tag": "Cover", "page": 0 }` objects. `page` may be one integer or an integer array. Duplicate pages are rejected.
- `chapters`: array of chapter objects. Required by the `rename` action for chapter mapping.
- `extra_text`: optional filename text such as `Omnibus Edition` or `PNG4`.
- `revision`: integer at least `1`; default `1`.
- `quality`: `LQ`, `HQ`, `auto`, or `null`; default `auto`.
- `pub_type`: default `digital`; allowed values are `digital`, `magazine`, `scan`, `web`, `digital-raw`, `magazine-raw`, `mix`, and `none`.
- `skip_actions`: array of per-page skip rules; see below.
- `metafields`: optional volume-specific overrides.

### Chapters

```json
"chapters": [
    { "number": 1, "title": "Opening", "start": 0 },
    { "number": 2, "title": "Encounter", "start": 42 },
    { "number": 2.5, "title": "Bonus", "start": 78 }
]
```

`number` is non-negative and may be decimal. `start` is a zero-based page number and must be non-negative. Chapter starts must be strictly unique and already sorted. Chapter end is implicit: each chapter ends at the page before the next chapter start; the final chapter is represented by its start page for renaming purposes.

### Metadata naming

```json
"meta_naming": [
    { "tag": "Cover", "page": 0 },
    { "tag": "ToC", "page": [4, 5] },
    { "tag": "Colophon", "page": 180 }
]
```

These tags become filename metadata during `rename` and contribute to generated release names.

### Series and volume metafields

Series-level overrides:

```json
"metafields": {
    "quality_maps": {
        "LQ": 1500,
        "HQ": 2000
    },
    "color_model": "models/ogsov.npz"
}
```

- `quality_maps` changes height thresholds used to select LQ/HQ suffixes during renaming. Defaults are `LQ: 1500` and `HQ: 2000`.
- `color_model` is a file path for ML-based color detection. It is required when `colors` is `"auto"` and any color-aware action is present.

Volume-level metafields currently support a rescale target override:

```json
"metafields": {
    "rescale": {
        "mode": "height",
        "height": 2400
    }
}
```

This override is used by `rescale` and by the optional post-upscale rescale. The action's kernel is still used.

### Per-page skip rules

```json
"skip_actions": [
    {
        "step": "autolevel-1",
        "action": "copy",
        "pages": [0, 4]
    }
]
```

- `step`: generated action name, such as `autolevel-1` or `optimize-2`.
- `action`: `ignore`, `copy`, or `move`.
- `pages`: non-empty page-number list.

For supported image actions, `ignore` leaves the page out of output, `copy` copies the original unchanged, and `move` moves the original unchanged. Current action implementations that consume skip rules are `autolevel`, `level`, `posterize`, `rescale`, `denoise`, `upscale`, and `color_jpegify`. Other actions accept `skip_actions` in the volume schema but ignore matching rules.

## Conditional action schema

Every action model accepts optional `conditions`:

```json
"conditions": {
    "op": "condition",
    "field": "some_context_value",
    "operator": "==",
    "value": true
}
```

Supported rule forms:

- `condition`: `{ "op": "condition", "field": "name", "operator": "==", "value": "value" }`
- `and`: `{ "op": "and", "rules": [ ... ] }`
- `or`: `{ "op": "or", "rules": [ ... ] }`
- `not`: `{ "op": "not", "rule": { ... } }`

`and` and `or` require at least one nested rule. Rules may be nested recursively. Supported comparison operators are `==`, `is`, `!=`, `not is`, `>`, `<`, `>=`, `<=`, `in`, and `not in`. A string value beginning with `ctx:` is represented as a context-variable reference.

Current limitation: the schema and rule models exist, but `orchestra run` currently iterates every action without evaluating `conditions`. Treat conditions as reserved workflow syntax until runner evaluation is implemented.

## Action reference

All action objects may also include `conditions`, described above. Omitted fields use schema defaults. `threads` defaults to the machine's CPU count when the action defines it.

### `shift_rename`

Renames images in current directory using the simple shifted numbering scheme. Operates in place and does not change current directory.

Fields:

- `start`: non-negative starting index; default `0`.
- `title`: optional title override.
- `reverse`: reverse source ordering; default `false`.
- `spreads_aware`: preserve spread-aware numbering; default `false`.

```json
{
    "kind": "shift_rename",
    "start": 0,
    "reverse": false,
    "spreads_aware": true
}
```

### `spreads`

Joins image pairs/ranges listed in `volume.spreads`. Joined files stay in current directory. Original source images are moved to `backup/<current volume directory name>` after processing.

Fields:

- `direction`: `ltr` or `rtl`; default `ltr`.
- `quality`: output quality from `1` to `100`; default `100`.
- `output_fmt`: `auto`, `jpg`, or `png`; default `auto`. `auto` follows the parent image extension.
- `pillow`: use Python Pillow instead of ImageMagick; default `false`.
- `threads`: integer at least `1`; default CPU count.

ImageMagick `magick` is required when `pillow` is `false`.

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

Renames images in current directory using the daiz-like release naming scheme. It uses volume chapters, metadata naming, quality mapping, publication metadata, and series metadata. Operates in place.

Fields:

- `title`: optional title override.
- `volume_filename`: default `true`. When enabled, uses the volume number embedded in each source filename when available; otherwise uses `volume.number_fallback`. One-shot volumes omit the volume number. When `false`, always uses `volume.number_fallback`.

```json
{
    "kind": "rename",
    "title": null,
    "volume_filename": true
}
```

Input filenames must match nmanga's expected page/chapter naming pattern. Missing chapter ranges, regex mismatches, or generated filename conflicts abort the action.

### `denoise`

Denoises every image in current directory with Waifu2x/TensorRT and writes PNG output. Current directory becomes `base_path/<volume.path>` afterward.

Required field:

- `model`: existing ONNX model file path.

Fields:

- `device_id`: GPU/device index, default `0`.
- `batch_size`: at least `1`, default `64`.
- `tile_size`: at least `64`, default `128`.
- `tile_overlap`: non-negative, default `0`; must be less than half `tile_size`.
- `background`: `black` or `white`; default `black`.
- `contrast_strectch`: apply contrast stretch after denoising; default `false`. Spelling is part of current schema.
- `precompiled`: use precompiled TensorRT model; default `false`.
- `rtx_ep`: use TRT-RTX execution provider; default `false`.
- `data_type`: `fp32`, `fp16`, or `bf16`; default `null`. Required when `precompiled` is `false`.
- `base_path`: output directory name; default `denoised`.

Precompiled mode checks `onnxruntime`, `einops`, and `numpy`. Non-precompiled mode additionally needs TensorRT, PyTorch, and ONNX packages.

```json
{
    "kind": "denoise",
    "model": "models/denoiser.onnx",
    "precompiled": true,
    "device_id": 0,
    "base_path": "denoised"
}
```

### `upscale`

Upscales images with Waifu2x/TensorRT, writes PNG output, and moves current directory to `base_path/<volume.path>` afterward. Shared ML fields match `denoise`.

Fields in addition to the ML fields:

- `base_path`: default `upscaled`.
- `rescale`: optional post-upscale object with required `target` and `kernel`.

```json
{
    "kind": "upscale",
    "model": "models/upscaler.onnx",
    "precompiled": true,
    "rescale": {
        "target": {
            "mode": "height",
            "height": 2400
        },
        "kernel": "lanczos"
    }
}
```

If `volume.metafields.rescale` exists, its target overrides `rescale.target` for that volume.

### `rescale`

Rescales images with Pillow and writes PNG output to `base_path/<volume.path>`. Current directory becomes that output directory.

Required fields:

- `rescale`: one discriminated target object; see [rescale targets](#rescale-targets).
- `kernel`: one value from the [kernel list](#resize-kernels).

Other fields:

- `base_path`: default `rescaled`.
- `threads`: at least `1`; default CPU count.

```json
{
    "kind": "rescale",
    "rescale": {
        "mode": "fit",
        "width": 1600,
        "height": 2400
    },
    "kernel": "lanczos",
    "base_path": "rescaled"
}
```

### `autolevel`

Analyzes image histograms and automatically applies levels with Pillow. This orchestrator action is smarter than the standalone CLI action: grayscale conversion is forced for half-tone/black-and-white images, while tagged color images use keep-colorspace processing. Output goes to `base_path/<volume.path>` and current directory changes to it.

Fields:

- `base_path`: default `leveled`.
- `upper_limit`: peak search upper limit from `1` to `255`; default `60`.
- `peak_offset`: black-peak offset from `-20` to `20`; default `0`.
- `min_peak_pct`: minimum peak percentage from `0` to `100`, or `null`; default `0.25`.
- `min_prominence_pct`: minimum peak prominence from `0` to `100`, or `null`; default `null`.
- `skip_white`: skip white peaks during peak finding; default `true`.
- `skip_color`: copy color pages without leveling; default `false`.
- `legacy_mode`: use initial auto-level algorithm; default `false`.
- `dump_stats`: write leveling results to `<volume.path>.autolevel.json` in output directory; default `false`.
- `threads`: at least `1`; default CPU count.

```json
{
    "kind": "autolevel",
    "base_path": "leveled",
    "skip_color": true,
    "skip_white": true,
    "threads": 4
}
```

Requires Python `numpy` and `scipy` packages.

### `level`

Applies fixed black and white levels with Pillow. Writes PNG output to `base_path/<volume.path>` and updates current directory.

Required field:

- `black_level`: integer from `0` to `255`.

Fields:

- `white_level`: integer from `0` to `255`; default `255`.
- `base_path`: default `leveled`.
- `skip_color`: copy color pages unchanged; default `false`.
- `threads`: at least `1`; default CPU count.

```json
{
    "kind": "level",
    "black_level": 8,
    "white_level": 245,
    "skip_color": true
}
```

### `posterize`

Reduces black-and-white images to a selected bit depth. Uses ImageMagick by default or Pillow when `pillow` is `true`. Writes PNG output to `base_path/<volume.path>` and updates current directory. Color images are copied unchanged.

Fields:

- `base_path`: default `posterized`.
- `bpc`: integer from `1` to `8`, or `"auto"`; default `4`.
- `threshold`: auto-bit-depth threshold from `0` to `1`; default `0.01`.
- `pillow`: use Pillow instead of ImageMagick; default `false`.
- `ssimulacra2`: optional `{ "enabled": bool, "minimum": 0..100 }`; default `null`. The active SSIMULACRA2 check is used by the Pillow path.
- `threads`: at least `1`; default CPU count.

```json
{
    "kind": "posterize",
    "bpc": "auto",
    "pillow": true,
    "ssimulacra2": {
        "enabled": true,
        "minimum": 80
    }
}
```

ImageMagick `magick` is required when `pillow` is `false`.

### `optimize`

Optimizes images in current directory in place with Pingo. It does not change current directory.

Fields:

- `aggresive`: force aggressive mode; current schema spelling has one `g` after `a`; default `false`. Pingo aggressive mode can force grayscale conversion.
- `limiter`: optional suffix limiter such as `.png` or `.jpg`; default `null`.

```json
{
    "kind": "optimize",
    "aggresive": false,
    "limiter": ".png"
}
```

Requires the `pingo` executable.

### `tagging`

Writes release metadata into supported images in current directory using ExifTool. Title and archive metadata derive from series and volume configuration unless overridden.

Fields:

- `title`: optional metadata title override.
- `threads`: at least `1`; default CPU count.

```json
{
    "kind": "tagging",
    "threads": 4
}
```

Requires the `exiftool` executable.

### `move_color`

Moves detected/tagged color pages from current directory into `base_path/<volume.path>`. Default output base path is `colors`. This is a move, not a copy, and current directory remains unchanged after the action.

```json
{
    "kind": "move_color",
    "base_path": "colors"
}
```

Color pages come from `volume.colors`, `color_detect` context state, or the configured color detection path described in [Color detection](#color_detect).

### `color_jpegify`

Converts detected color pages to JPEG with `cjpegli`. Source defaults to `colors/<volume.path>` under the config directory. Output defaults to current directory; set `base_path` to write to another `<base_path>/<volume.path>` directory.

Fields:

- `base_path`: optional output base path; default `null` means current directory.
- `quality`: integer from `1` to `100`; default `95`.
- `source_path`: source base path; default `colors`.
- `threads`: at least `1`; default CPU count.

```json
{
    "kind": "color_jpegify",
    "source_path": "colors",
    "base_path": "leveled",
    "quality": 98,
    "threads": 4
}
```

Requires the `cjpegli` executable. Original source images remain in source directory.

### `color_detect`

Detects color pages and stores page numbers in the current worker context for later color-aware actions. It produces no image output and has no action-specific fields.

```json
{
    "kind": "color_detect"
}
```

If `volume.colors` is an integer list, that list is cached as the detected result. If `volume.colors` is `"auto"`, the configured `metafields.color_model` is used for ML-based detection. Put this action before actions that need the detected page list.

### `pack`

Packs a volume into an exporter output. Source defaults to current directory; output archive is placed beside the source directory. Filename and metadata use series/volume fields, and the configured email is written as the archive comment.

Fields:

- `output_mode`: `folder`, `cbz`, `cb7`, or `epub`; default `cbz`.
- `source_dir`: optional path override; default `null`, meaning current directory.
- `compress_level`: integer from `0` to `9`; default `7`.

```json
{
    "kind": "pack",
    "output_mode": "cbz",
    "compress_level": 7
}
```

### `change_cwd`

Changes the current directory used by later actions. The target is resolved as:

```text
<config directory>/<directory>/<volume.path>
```

```json
{
    "kind": "change_cwd",
    "directory": "final"
}
```

Use this when a later action must consume a directory not produced by the immediately preceding action.

### `pause`

Pauses the action chain in place until the user confirms continuation. Unlike `interrupt`, it never stops processing; a negative response repeats the prompt.

Fields:

- `message`: optional message logged before the confirmation prompt; default `null`.

Normal execution asks `Continue the action chain?` and remains paused until the answer is affirmative. Simulation logs the configured pause without waiting for input.

```json
{
    "kind": "pause",
    "message": "Review output before continuing"
}
```

### `interrupt`

Adds an interactive checkpoint that can stop the action chain. Normal execution asks `Do you want to interrupt the action chain?`.

Fields:

- `whole_chain`: whether interruption should stop all remaining volumes; default `true`.

If the user declines, processing continues. If confirmed, the current volume stops immediately. With `whole_chain: true`, remaining volumes also stop; with `whole_chain: false`, orchestration continues with the next volume. Simulation logs the configured interruption without waiting for input.

```json
{
    "kind": "interrupt",
    "whole_chain": true
}
```

## Rescale targets

`rescale` and `upscale.rescale.target` use a discriminated object selected by `mode`:

```json
{
    "mode": "exact",
    "width": 1600,
    "height": 2400
}
```

Supported modes:

- `exact`: required `width` and `height`; both at least `1` pixels.
- `width`: required `width`; height preserves aspect ratio.
- `height`: required `height`; width preserves aspect ratio.
- `fit`: required maximum `width` and `height`; aspect ratio is preserved.
- `multiply`: required positive `factor`, such as `0.5` or `2`.

Example variants:

```json
{
    "mode": "width",
    "width": 1600
}
```

```json
{
    "mode": "multiply",
    "factor": 2
}
```

### Resize kernels

`kernel` accepts one of:

```text
nearest, box, bicubic, bilinear, catmull_rom, mitchell,
gaussian, lanczos, lanczossharp, hamming, hanning, hermite,
blackman, quadratic, jinc, sinc, sincfast, kaiser, welsh,
parzen, bohman, bartlett, lagrange, robidoux, robidouxsharp,
cosine, spline
```


## Complete workflow example

This example joins spreads, levels black-and-white pages, moves color pages, JPEGifies them into the current final directory, optimizes, renames, tags, and packs:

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
                {
                    "step": "autolevel-1",
                    "action": "copy",
                    "pages": [0]
                }
            ]
        }
    ],
    "actions": [
        {
            "kind": "spreads",
            "direction": "ltr",
            "pillow": true,
            "threads": 4
        },
        {
            "kind": "autolevel",
            "base_path": "final",
            "skip_color": true,
            "threads": 4
        },
        {
            "kind": "move_color",
            "base_path": "colors"
        },
        {
            "kind": "color_jpegify",
            "source_path": "colors",
            "base_path": "final",
            "quality": 98,
            "threads": 4
        },
        {
            "kind": "optimize",
            "limiter": ".png"
        },
        {
            "kind": "rename"
        },
        {
            "kind": "tagging"
        },
        {
            "kind": "pack",
            "output_mode": "cbz",
            "compress_level": 7
        }
    ]
}
```

Run and inspect before processing:

```sh
nmanga orchestra validate workflow.json --simulate
nmanga orchestra run workflow.json
```

For editor validation, keep the `$schema` line. For current implementation caveats, check [conditions](#conditional-action-schema) and [skip rules](#per-page-skip-rules) before relying on them.
