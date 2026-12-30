# HEIC to JPEG file sizes across 100 photographs

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gallout/heic-jpeg-benchmark/blob/main/analysis.ipynb)

[GitHub](https://github.com/gallout/heic-jpeg-benchmark) · [Hugging Face](https://huggingface.co/datasets/bunnyresearch/heic-vs-jpeg-100-photos) · [Kaggle dataset](https://www.kaggle.com/datasets/bunnyresearch/heic-vs-jpeg-file-sizes-across-100-photos) · Run all cells without uploading files.

Bunny Cleaner · 30 December 2026 · Dataset v1.0

How reliable is the input size when an upload form only accepts JPEG? This paired benchmark measures file sizes at two JPEG settings in the [Bunny Cleaner browser converter](https://bunnycleaner.com/heic-to-jpg/). The [interactive report at Bunny Cleaner](https://bunnycleaner.com/heic-vs-jpg/) includes the full table and source links. The author develops the converter.

| Format | Total bytes | Change in total | Median per-image change | Files larger than HEIC |
|---|---:|---:|---:|---:|
| HEIC | 14,808,105 | — | — | — |
| JPEG 90 | 18,483,186 | +24.8% | +25.7% | 98 |
| JPEG 75 | 13,994,683 | −5.5% | −5.3% | 17 |

![Total file sizes](totals.png)

## Test a converter

Open [samples](samples) and download a raw HEIC. Compare the output to the matching PNG reference. Check the top label and bottom-left marker, inspect the grayscale ramp for banding and zoom in on the thin lines. The odd-sized fixture should remain 641 × 479. Lossy encoding can change pixel values.

These four synthetic targets are independent of the 100-photo study. They contain no NASA imagery or personal photos.

## Reproduce the numbers

Open [analysis.ipynb](analysis.ipynb) in Jupyter with a Python 3.10+ kernel from the repository root. Run all cells in order. Only Python's standard library is needed for the calculations. The notebook reads [measurements.csv](measurements.csv) locally. It checks the published numbers and lets you change the upload limit in bytes. It does not rerun the browser export.

## Methods and limitations

The input pool came from the [NASA Image and Video Library](https://images.nasa.gov/), Johnson Space Center. We interleaved results for earth, spacewalk, astronaut, houston and shuttle, taking medium JPEGs at least 450 pixels on the shorter side and excluding exact duplicates by decoded RGB hash. Use the source URLs in the CSV to identify the sample because search ordering can change.

After EXIF orientation and RGB conversion, we cleared metadata and encoded HEIC with pillow-heif 1.9.0, libheif 1.23.7 and x265 4.3 at quality 60 with the fast preset. Each group of ten files went through two separate browser exports from the same HEIC inputs in Chrome 159.0.8154.113 using heicTo at 0.90 and 0.75. We recorded individual JPEG blob sizes before ZIP packaging and repeated both settings. All 200 byte counts matched the first run. All repeat exports decoded at the expected dimensions.

These are re-encoded web images, not original phone captures. The results describe one pipeline, not equal visual quality across formats. We measured neither perceived quality nor camera storage savings. Other encoder versions may give different results.

![Count of JPEG files larger than HEIC](counts.png)

## Reading measurements.csv

UTF-8 CSV with a header and 100 observations. Each row represents one photograph.

* id — one-based sample number.
* HEIC, JPEG90, JPEG75 — file sizes in bytes.
* width, height — pixel dimensions after orientation.
* source — NASA file URL. Source images are not distributed here.
* pixel_sha256 — SHA-256 of the oriented RGB pixel buffer before HEIC encoding.

For each quality setting, divide the sum of JPEG bytes by the sum of HEIC bytes and subtract one. For the median, compute that ratio separately for each pair before taking the median. Multiply by 100 for percentages. File 26 is an example of a large relative change on a small input.

## Attribution

Measurements, charts and documentation © 2026 Bunny Cleaner, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute Bunny Cleaner and indicate changes. The license excludes linked images and third-party software. No NASA affiliation or endorsement is implied. AI assisted with data collection, analysis, charts and documentation.

[Original data on Zenodo](https://doi.org/10.5281/zenodo.25778963)