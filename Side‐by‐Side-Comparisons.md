Comparison mode is available in the **Convert, Dehaze, Enhance and Stabilise** dialogs. It helps you assess an operation without having to open two separate movies.

- **Left:** original footage.
- **Right:** processed footage.
- **Output:** one suffixed comparison video, **not** an independent processed video plus a comparison video.

The final side-by-side picture fits within **1920 × 1080**, without upscaling, while preserving aspect ratio and frame timing. This avoids producing excessively wide output that may stutter in some desktop players.

Convert's comparison shows the original raster before the final encode and **does not** measure compression artifacts.

**No comparison option:** Reduce, Snapshot and GIF. Legacy presets cannot enable comparison in those dialogs.

The Stabilise comparison path uses a lossless FFV1 temporary video; see [Stabilise](Stabilise) for details.
