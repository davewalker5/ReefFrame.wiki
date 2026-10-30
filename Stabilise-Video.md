Stabilise reduces unwanted camera movement using FFmpeg's **VidStab** filters. It requires a selected FFmpeg build with both `vidstabdetect` and `vidstabtransform`; without those filters, this operation is unavailable, while other supported operations continue to work.

## How stabilisation works

1. **Analyse movement:** `vidstabdetect` measures camera movement and writes transform data in a private working directory.
2. **Apply corrections:** `vidstabtransform` uses the transform data to create the stabilised video.
3. **Optional comparison:** in comparison mode, a separate lossless **FFV1** intermediate is used before building the side-by-side output. This avoids a shared-frame VidStab issue.

## Documented default settings

| Setting | Default |
| --- | --- |
| Detection shakiness | `5` |
| Detection accuracy | `15` |
| Smoothing radius | `15` frames |
| `optzoom` | `1` |
| Video codec | H.264 (`libx264`) |
| Quality | CRF 18 |
| Encoder preset | `medium` |
| Audio | AAC, 192 kbit/s |
| MP4 layout | `faststart` |

The smoothing setting is a **radius in frames**; with radius 15, the smoothing window covers 31 frames. Larger windows can smooth more movement, but may require additional cropping. Stabilisation cannot eliminate every shake or fix severe motion blur.

## Motion data

Keeping the `.trf` motion-analysis file is optional. If you enable it, the video and `.trf` outputs are each published atomically, but **not** as a transactional pair.

## Comparison and disk space

[Comparison mode](Comparisons) puts original and stabilised footage alongside one another. Its intermediate FFV1 video can need substantial temporary storage, so allow extra disk space.

If stabilisation is disabled, open **Diagnostics / tool paths** and inspect the selected FFmpeg build. See [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting).
