_Dehaze_ adjusts the contrast and brightness of an MP4 recording to reduce the appearance of haze.

## Documented default settings

| Setting        | Default            |
| -------------- | ------------------ |
| Contrast       | `1.25`             |
| Brightness     | `-0.020`           |
| Video codec    | H.264 (`libx264`)  |
| Quality        | CRF 18             |
| Encoder preset | `slow`             |
| Audio          | Copied from source |

## Notes

The effect depends on the source material, particularly lighting and suspended particles in underwater footage so it should be tested on a representative clip before applying the same preset to a large batch.

The operation is not a specialist algorithm to remove underwater haze or reconstruct colour.