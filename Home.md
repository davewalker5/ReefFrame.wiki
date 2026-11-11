_ReefFrame_ is a Python/PySide6 desktop application for preparing and improving underwater action-camera footage using a locally installed [FFmpeg](https://ffmpeg.org/). It grew from Bash scripts developed to process GoPro snorkelling videos from the Maldives, but can also process compatible MOV/MP4 footage from other cameras.

The application focuses on conversion, visual adjustments, stabilisation, compression and extraction. Its configurable enhancement pipeline lets you combine selected operations in one output render, while standalone operations remain available for individual adjustments.

It is not a timeline-based video editor, a publishing tool, or a physical underwater image-restoration system. Processing happens locally, and original video files are preserved.

## Supported Operations

| Operation                                                                | Input | Purpose                                  | Key settings or defaults                                                         |
| ------------------------------------------------------------------------ | ----- | ---------------------------------------- | -------------------------------------------------------------------------------- |
| [Enhancement Pipeline](Enhance)                                          | MP4   | Select and combine processing stages     | Initial selection: Stabilise, Dehaze, Reduce Size; remembers last-used selection |
| [Convert MOV to MP4](Convert-MOV)                                        | MOV   | Create an H.264 MP4                      | CRF 18, medium, AAC 192k                                                         |
| [Colour Correction](Colour-Correction)                                   | MP4   | Adjust red, green and blue channel gains | Neutral gain `1.000` per channel                                                 |
| Contrast Enhancement                                                     | MP4   | Adjust contrast independently            | Configurable contrast                                                            |
| [Dehaze](Dehaze)                                                         | MP4   | Adjust contrast and brightness           | Contrast 1.25, brightness −0.020                                                 |
| [Gamma Correction and Shadow Uplift](Gamma-Correction-and-Shadow-Uplift) | MP4   | Adjust midtones and lift darker regions  | Neutral gamma, zero shadow uplift                                                |
| [Reduce MP4 File Size](Reduce-MP4)                                       | MP4   | Configure a more compressed MP4          | CRF 26, slow, copy audio                                                         |
| [Create an Animated GIF](Create-GIF)                                     | MP4   | Generate an animated GIF                 | 8 fps, 480px width                                                               |
| [Extract a Snapshot](Snapshot)                                           | MP4   | Export a single frame                    | Timestamp 00:00:00                                                               |
| [Stabilise Video](Stabilise)                                                      | MP4   | Reduce camera shake                      | Smoothing radius 15 frames                                                       |

The _Enhancement Pipeline_ is useful when you want to combine several compatible corrections and avoid re-encoding the video after every stage.

Use the standalone operations when you want just one focused adjustment, or want to experiment with it separately.

## Start here

- **[Getting Started](Getting-Started)** — requirements, installation and your first processing job.
- **[Working with Footage](Working-with-Footage)** — select footage, run batches or trials, monitor jobs and cancel processing.
- **[Processing Operations](Processing-Operations)** — choose between the configurable pipeline and standalone tools.
- **[Enhancement Pipeline](Enhance)** — select stages and configure a combined enhancement job.
- **[Presets and Preferences](Presets-and-Preferences)** — reuse presets and understand remembered settings.
- **[[Side‐by‐Side Comparisons]]** — compare processed footage against the original.
- **[Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting)** — identify missing capabilities and resolve errors.
