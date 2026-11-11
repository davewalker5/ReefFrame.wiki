_Convert_ converts compatible MOV video into an H.264 MP4 file, which is the required format for all of the other _ReefFrame_ operations.

## Documented default settings

| Setting        | Default           |
| -------------- | ----------------- |
| Video codec    | H.264 (`libx264`) |
| Quality        | CRF 18            |
| Encoder preset | `medium`          |
| Pixel format   | `yuv420p`         |
| Audio          | AAC, 192 kbit/s   |
| MP4 layout     | `faststart`       |

Choose _Convert_ and either:

- Select one or more MOV files and click `Process selected ...` or;
- Select the folder containing the MOV files for conversion and click `Process all eligible`

The original MOV file is preserved.

## Notes

Conversion is a video re-encode, not merely a file-extension rename. If the source is already MP4, this operation is not eligible.
