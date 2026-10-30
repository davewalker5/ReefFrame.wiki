Convert compatible **MOV** video into an **H.264 MP4** file. This is useful when preparing recordings for tools or workflows that expect MP4.

## Documented default settings

| Setting | Default |
| --- | --- |
| Video codec | H.264 (`libx264`) |
| Quality | CRF 18 |
| Encoder preset | `medium` |
| Pixel format | `yuv420p` |
| Audio | AAC, 192 kbit/s |
| MP4 layout | `faststart` |

Choose Convert, select one or more MOV files and open its settings dialog. You can run it on selected files or all eligible files in the folder. ReefFrame preserves the original MOV.

## Comparison

Convert supports [side-by-side comparison](Comparisons). This compares the original video raster with the processed result before final encoding; **it is not a codec-artifact evaluation tool**.

## Notes

Conversion is a video re-encode, not merely a file-extension rename. If the source is already MP4, this operation is not eligible.
