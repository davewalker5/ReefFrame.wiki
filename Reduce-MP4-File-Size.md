_Reduce_ creates a separate, compressed MP4 output, leaving the source file intact. It is useful when preparing footage for storage or later distribution.

## Documented default settings

| Setting        | Default           |
| -------------- | ----------------- |
| Video codec    | H.264 (`libx264`) |
| Quality        | CRF 26            |
| Encoder preset | `slow`            |
| Pixel format   | `yuv420p`         |
| Audio          | Copy source audio |
| MP4 layout     | `faststart`       |

The dialog also supports AAC audio conversion and explicit audio removal. If copying the original audio causes an MP4 compatibility error, try AAC instead.

## Notes

- Reduction writes a new file, it does not replace the original recording
- Comparison mode is not offered for the reduce operation
- CRF 26 targets more compression than CRF 18, but the actual output size depends on the source
