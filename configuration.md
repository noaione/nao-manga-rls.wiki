## `config` command

Configure `nmanga` defaults and executable paths. The command warns when initial setup is incomplete.

```text
Usage: nmanga config [OPTIONS]

  Configure nmanga CLI

Options
  -h, --help  Show this message and exit.
```

### Defaults

Configuration key | Default | Meaning
--- | --- | ---
`bracket_type` | `round` | Bracket around ripper name: `round`, `square`, or `curly`.
`ripper_credit` | `nao` | Ripper credit used in filenames.
`ripper_email` | `noaione@protonmail.ch` | Email used in `.cbz` comments and image EXIF author/comment.
`chapter_add_c_prefix` | `false` | Add `c` to chapter names, such as `c001` instead of `001`.
`chapter_special_tag` | `x` | Chapter special separator. Set to `#` for names such as `c001#1` instead of `c001x1`.
`release_publication_type` | `digital` | Default publication type for `releases`.
`release_chapter_publication_type` | `digital` | Default publication type for `releasesch`.
`lq_threshold` | `1500` | Low-quality image height threshold, in pixels.
`hq_threshold` | `2000` | High-quality image height threshold, in pixels.

Publication types: `digital`, `magazine`, `scan`, `web`, `digital-raw`, `magazine-raw`, `mix`, or `none`. `none` omits publication type from image filenames.

### Executable paths

Configuration key | Default | Tool
--- | --- | ---
`magick_path` | `magick` | ImageMagick
`pingo_path` | `pingo` | Pingo
`exiftool_path` | `exiftool` | ExifTool
`cjpegli_path` | `cjpegli` | JPEG XL cjpegli encoder
`cjxl_path` | `cjxl` | JPEG XL cjxl encoder

A `w2x_trt_path` entry from an older configuration is ignored; the Waifu2x-TensorRT commands were replaced by [`ort infer`](ml-processing), which takes its model on the command line.

### Experimental settings

Configuration key | Default | Meaning
--- | --- | ---
`png_tag` | `false` | Enable experimental PNG tagging.

Config is saved as JSON at `%APPDATA%\nmanga\config.json` on Windows and `~/.config/nmanga/config.json` on Linux/macOS. Top-level sections are `defaults`, `executables`, and `experimentals`; `_is_first_time` is setup metadata, not a user setting.

### `install-completion`

Installs completion for the detected shell.

```text
Usage: nmanga install-completion [OPTIONS]

  Install shell completion for the current user shell

Options
  -h, --help  Show this message and exit.
```

### `version`

Reports version, author, working directory, Python version, and platform.

```text
Usage: nmanga version [OPTIONS]

  Show nmanga version information

Options
  -h, --help  Show this message and exit.
```
