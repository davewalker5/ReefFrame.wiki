## Check which FFmpeg ReefFrame is using

Open **Diagnostics / tool paths** to see the selected FFmpeg/FFprobe executable paths and detected versions. You can configure absolute executable paths when more than one installation is present; otherwise the desired tools can be placed first on `PATH`.

ReefFrame checks available codecs and filters, enabling only those operations that the selected build supports. **An installed `ffmpeg-full` formula does not, on its own, prove that VidStab is available.**

## Common problems

| Symptom | What to check |
| --- | --- |
| FFmpeg/FFprobe missing | Install both tools and inspect their paths in Diagnostics. |
| Stabilise unavailable | Confirm both `vidstabdetect` and `vidstabtransform` are present in the active FFmpeg build. |
| An operation is disabled | The chosen FFmpeg build may lack its required encoder or filter. |
| File not eligible | Convert uses MOV; other operations use MP4. The folder scan is non-recursive. |
| Output skipped | A destination already exists, or a shared custom filename caused a collision. Enable overwrite only when intentional. |
| MP4 audio copy failed | For Reduce, try AAC conversion if source audio is incompatible with the output container. |
| A file fails during a batch | Inspect the per-file error and log; later files normally continue. |
| Stabilise comparison uses lots of disk space | The FFV1 temporary comparison intermediate can be large. |

## Logs and failure behaviour

The log panel shows FFmpeg diagnostics and per-file results. The persistent `reefframe.log` is stored alongside application preferences: on macOS under `~/Library/Application Support/ReefFrame/`, otherwise under `~/.config/ReefFrame/`.

Logs contain settings, safe representations of commands, detected tool builds and output information.

ReefFrame validates nonempty outputs before replacing existing destinations. Publishing occurs atomically on the same filesystem; **source files cannot be replaced**, even when overwrite is enabled. Partial outputs and temporary motion data are removed after cancellation or failure. Where stabilisation retains a video and a `.trf` file, the two destinations are published individually rather than as a single transaction.

## Still stuck?

Include the operation, input format, relevant settings and error message when opening a [GitHub issue](https://github.com/davewalker5/ReefFrame/issues). Avoid sharing private footage or sensitive paths unless you wish to make them public.
