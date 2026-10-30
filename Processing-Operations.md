ReefFrame provides **seven** operations. Each has its own parameter dialog and processing implementation.

| Operation | Input | Purpose | Key defaults |
| --- | --- | --- | --- |
| [[Convert MOV to MP4]] | MOV | Create an H.264 MP4 | CRF 18, medium, AAC 192k |
| [[Dehaze]] | MP4 | Adjust contrast and brightness | Contrast 1.25, brightness −0.020 |
| [[Enhance]] | MP4 | Combined visual adjustments | Two contrast stages and vibrance 0.30 |
| [[Reduce MP4 File Size]] | MP4 | Create a smaller copy | CRF 26, slow, copy audio |
| [[Create an Animated GIF]] | MP4 | Generate an animated GIF | 8 fps, 480px width |
| [[Extract a Snapshot]] | MP4 | Export a single frame | Timestamp 00:00:00 |
| [[Stabilise Video]] | MP4 | Reduce camera shake | Smoothing radius 15 frames |

**Comparison mode** is supported for Convert, Dehaze, Enhance and Stabilise. See [[Side-by-Side Comparisons]].

### Choosing between Dehaze and Enhance

**Dehaze** applies a simple contrast/brightness correction. **Enhance** combines this kind of adjustment with a second contrast stage and vibrance. Neither operation reconstructs details lost to turbidity or motion blur. Settings are adjustable, and [Presets and Preferences](Presets-and-Preferences) explains how to reuse them.

### Processing order

The application permits you to process existing output clips again, but does not prescribe one universal order. Repeated encoding can affect quality and file size. Consider keeping the source recording and testing settings on an individual clip before running a large batch.
