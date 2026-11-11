_Stabilise_ reduces unwanted camera movement using FFmpeg's `VidStab` filters. It requires a selected `FFmpeg` build with both `vidstabdetect` and `vidstabtransform` so without those filters this operation is unavailable, although other supported operations continue to work.

## How Stabilisation Works

| #   | Step                | Description                                                                                                                                             |
| --- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Analyse movement    | `vidstabdetect` measures camera movement and writes transform data in a working directory                                                       |
| 2   | Apply corrections   | `vidstabtransform` uses the transform data to create the stabilised video                                                                               |
| 3   | Optional comparison | In comparison mode, a separate lossless `FFV1` intermediate is used before building the side-by-side output. This avoids a shared-frame VidStab issue |

## Default settings

| Setting             | Default           |
| ------------------- | ----------------- |
| Detection shakiness | `5`               |
| Detection accuracy  | `15`              |
| Smoothing radius    | `15` frames       |
| `optzoom`           | `1`               |
| Video codec         | H.264 (`libx264`) |
| Quality             | CRF 18            |
| Encoder preset      | `medium`          |
| Audio               | AAC, 192 kbit/s   |
| MP4 layout          | `faststart`       |

The smoothing radius is counted in frames either side of the current frame, so with radius 15 the smoothing window covers 31 frames.

Larger windows can smooth more movement, but may require additional cropping. Stabilisation cannot eliminate every shake or fix severe motion blur.

## Comparison and Disk Space

Comparison mode puts original and stabilised footage alongside one another but its intermediate `FFV1` video can need substantial temporary storage.

If stabilisation is disabled, open _Diagnostics / tool paths_ and inspect the selected FFmpeg build. See [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting) for more details.

## Using stabilisation in the Enhancement Pipeline

_Stabilise_ is also an optional stage in the [Enhancement Pipeline](Enhancement-Pipeline). The pipeline performs a motion-analysis pass followed by one final video encode that includes the other selected stages. Unlike the standalone _Stabilise_ comparison route described above, pipeline comparison does not create a separate lossless `FFV1` video intermediate.
