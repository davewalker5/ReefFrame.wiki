## Check which FFmpeg ReefFrame is using

Open **Diagnostics / tool paths** to see the selected FFmpeg/FFprobe executable paths and detected versions. You can configure absolute executable paths when more than one installation is present; otherwise the desired tools can be placed first on `PATH`.

ReefFrame checks available codecs and filters, enabling only those operations that the selected build supports. **An installed `ffmpeg-full` formula does not, on its own, prove that VidStab is available.**

## Common problems

| Symptom                                      | What to check                                                                                                         |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| FFmpeg/FFprobe missing                       | Install both tools and inspect their paths in Diagnostics.                                                            |
| Stabilise unavailable                        | Confirm both `vidstabdetect` and `vidstabtransform` are present in the active FFmpeg build.                           |
| An operation is disabled                     | The chosen FFmpeg build may lack its required encoder or filter.                                                      |
| File not eligible                            | Convert uses MOV; other operations use MP4. The folder scan is non-recursive.                                         |
| Output skipped                               | A destination already exists, or a shared custom filename caused a collision. Enable overwrite only when intentional. |
| MP4 audio copy failed                        | For Reduce, try AAC conversion if source audio is incompatible with the output container.                             |
| A file fails during a batch                  | Inspect the per-file error and log; later files normally continue.                                                    |
| Stabilise comparison uses lots of disk space | The FFV1 temporary comparison intermediate can be large.                                                              |

## Logs and failure behaviour

The log panel displays FFmpeg diagnostics, processing progress and per-file results, providing useful information when investigating a problem.

ReefFrame also writes a diagnostic log, `reefframe.log`, to a `logs` folder within the operating system's standard application-local data directory, determined using Qt's `QStandardPaths.AppLocalDataLocation`.

| Platform | Log folder                                                                           |
| -------- | ------------------------------------------------------------------------------------ |
| macOS    | `~/Library/Application Support/ReefFrame/ReefFrame/logs/`                            |
| Windows  | `%LOCALAPPDATA%/ReefFrame/ReefFrame/logs/`                                           |
| Linux    | `~/.local/share/ReefFrame/ReefFrame/logs/` (or under `$XDG_DATA_HOME` if configured) |

**The log is truncated whenever ReefFrame starts**, so it contains only information from the current session. This prevents the log from continually growing over time. Older log files at previous application locations are not automatically deleted.

Log entries include processing settings, safe representations of FFmpeg commands, detected tool builds and output information.

### Output safety and cleanup

ReefFrame checks that generated output files are nonempty before replacing existing destinations. Completed outputs are published atomically on the same filesystem.

**Original source files cannot be overwritten**, even when the overwrite option is enabled.

Partial outputs and temporary motion data are removed following cancellation or processing failure.

Where stabilisation retains both a processed video and a `.trf` motion-data file, the two outputs are published individually rather than as a single transaction.

## Still stuck?

Include the operation, input format, relevant settings and error message when opening a [GitHub issue](https://github.com/davewalker5/ReefFrame/issues). Avoid sharing private footage or sensitive paths unless you wish to make them public.
