_Contrast Enhancement_ makes the contrast-adjustment stage of the _Enhancement Pipeline_ and the _Dehaze_ operation available as a standalone operation.

## Settings

| Setting        | Default           |
| -------------- | ----------------- |
| Contrast       | 1.000             |
| Video codec    | H.264 (libx264)   |
| Quality        | CRF 18            |
| Encoder preset | slow              |
| Pixel format   | yuv420p           |
| Audio          | Copy source audio |
| MP4 layout     | faststart         |

## Notes

Increasing contrast can make some footage appear clearer by increasing tonal separation, but aggressive settings may obscure shadow detail or clip highlights.

Contrast adjustment does not physically remove underwater haze or recover information that was not recorded.

If you need both brightness and contrast adjustment, see [Dehaze](Dehaze). If you need several corrections together, see the [Enhancement Pipeline](Enhancement-Pipeline).
