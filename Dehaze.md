Dehaze adjusts the **contrast and brightness** of an MP4 recording. The name reflects ReefFrame's origins in underwater footage, but this feature is **not** an algorithm that physically removes underwater haze or reconstructs calibrated colour.

## Documented default settings

| Setting | Default |
| --- | --- |
| Contrast | `1.25` |
| Brightness | `-0.020` |
| Video codec | H.264 (`libx264`) |
| Quality | CRF 18 |
| Encoder preset | `slow` |
| Audio | Copied from source |

Adjust parameters in the Dehaze dialog, restore defaults or load a preset. [Comparison mode](Comparisons) displays original and adjusted footage side by side.

## What to expect

The effect depends on the source material, particularly lighting and suspended particles. Increased contrast does not recover detail never recorded by the camera. Test on a representative clip before applying the same preset to a large batch.
