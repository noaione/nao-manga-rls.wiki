## Analysis commands

`analyze-peaks` and `analyze-shades` inspect images and report findings without modifying them; see [lookup](lookup) and [calc](calc) for the other analysis commands. Use `analyze-peaks` before autolevel and `analyze-shades` before posterizing.

- `analyze-peaks` writes `<folder>_autolevel.json` in the current working directory.
- `analyze-shades` is experimental and prints results instead of writing images.

### `analyze-peaks`

Analyzes image histograms for autolevel tuning. The JSON has one result per image with black level, white level, gamma, and the grayscale flag.

```text
Usage: nmanga analyze-peaks [OPTIONS] FOLDER_PATH

  Do a peak level analysis on images in a directory and output the results to a JSON file

Options
  -t, --threads INTEGER RANGE x>0  Pages processed at once: Pillow workers, or open
                                    VapourSynth PNG writes (Default: half the CPU thread count)
  -ul, --upper-limit INTEGER RANGE 1<=x<=255  Local-peak upper limit (Default: 60)
  -pmp, --peak-min-pct FLOAT RANGE 0.0<=x<=100.0  Minimum pixel percentage per peak (Default: 0.25)
  -ppm, --peak-prominence-pct FLOAT RANGE 0.0<=x<=100.0  Minimum prominence vs nearby shades
  -po, --peak-offset INTEGER RANGE -100<=x<=100  Offset added to black-level percentage (Default: 0)
  --no-white  Adjust black level only
  --legacy  Use legacy autolevel analysis
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```

### `analyze-shades`

Experimental Pillow analysis: prints significant shades and the closest bits-per-channel value. A shade must cover at least `--threshold` percent of image pixels to be reported; no output images are written.

```text
Usage: nmanga analyze-shades [OPTIONS] FOLDER_PATH

  (Experimental) Analyze and show the gray shades in images in a directory using Pillow

Options
  -th, --threshold FLOAT RANGE 0.0<=x<=100.0  Minimum pixel percentage per shade (Default: 0.01)
  -h, --help  Show this message and exit.

Arguments
  FOLDER_PATH  (Required)
```
