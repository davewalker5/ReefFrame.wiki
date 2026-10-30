Reduce creates a **separate, compressed MP4 output**, leaving the source file intact. It is useful when preparing footage for storage or later distribution.

## Documented default settings

| Setting | Default |
| --- | --- |
| Video codec | H.264 (`libx264`) |
| Quality | CRF 26 |
| Encoder preset | `slow` |
| Pixel format | `yuv420p` |
| Audio | Copy source audio |
| MP4 layout | `faststart` |

The dialog also supports **AAC audio conversion** and **explicit audio removal**. Audio is **not** removed automatically. If copying the original audio causes an MP4 compatibility error, try AAC instead.

## Important behaviour

- Reduction writes a new file; it does not replace the original recording.
- A destructive **replace original only if smaller** mode was deliberately not implemented.
- Comparison mode is not offered for Reduce.
- CRF 26 targets more compression than CRF 18, but the actual output size depends on the source. The documentation does not guarantee a particular percentage saving.

See [Working with Footage](Working-with-Footage) for overwrite and batch rules.
