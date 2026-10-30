Enhance combines several adjustments in one FFmpeg video-processing chain. It is intended to make underwater footage more visually presentable without using a full video-editing timeline.

## Documented default settings

| Stage / setting | Default |
| --- | --- |
| Initial contrast | `1.30` |
| Initial brightness | `-0.030` |
| Second contrast adjustment | `1.30` |
| Vibrance intensity | `0.30` |
| Video codec | H.264 (`libx264`) |
| Quality | CRF 18 |
| Encoder preset | `slow` |
| Audio | Copied from source |

The stages form **one processing chain**. Configure them in the Enhance dialog and optionally save settings as a named [preset](Presets-and-Preferences).

## Comparison

Use [comparison mode](Comparisons) to assess the combined changes against the original frame. Enhancement does not reconstruct underwater detail that was not captured in the source.
