## Selecting a folder

Choose a footage folder in ReefFrame. The sortable file table shows `.mp4` and `.mov` files in that folder, including filenames with uppercase extensions. **Subfolders are not scanned.**

**Convert** accepts MOV files; the other six operations accept MP4 files. Processed outputs are still eligible for processing again, so you can deliberately apply multiple passes of enhancement or other operations.

## Process selected files

Select one or more rows and choose **Process selected**. Files in the selection that do not match the operation's supported input type are excluded; the log reports how many were ineligible.

## Process all matching files

Choose **Process all eligible** to process every suitable file in the selected folder. ReefFrame captures the batch's input list **when the job starts**: newly created outputs are not automatically added to the current batch.

## Set parameters and choose outputs

Each operation has its own parameter dialog. Configure the settings, restore defaults or load a JSON preset; choosing **OK** starts processing immediately.

For a batch, **leave the output filename blank**. ReefFrame then constructs output filenames from each source filename. If you supply one custom output filename for multiple input files, later destinations may collide and are skipped.

Existing output files are skipped unless you explicitly choose **Overwrite existing outputs** in the dialog. The original source file is never a valid output destination, even when overwriting is allowed.

## Trial processing

Processing an entire video can take time, particularly when applying computationally intensive operations such as enhancement or stabilisation. It can also take several attempts to find the settings that produce the best results for a particular recording.

**Trial mode** allows you to experiment with the settings on a short, selected section of footage before committing to processing the complete video.

Rather than simply processing the beginning of a recording, you can choose any section that is particularly representative or challenging. For example, underwater footage might contain areas of poor visibility, varying light conditions or camera movement that make a useful test of the processing settings.

### Using trial mode

1. Select a single video in the file list. You can double-click it to open it in your operating system's default video player, where you can review the footage and identify a suitable section for testing
2. Choose **Process selected** and open the settings for **Dehaze**, **Enhance** or **Stabilise**
3. Enable **Trial mode**
4. Enter the start and end times of the section you want to process, using `HH:MM:SS` or `HH:MM:SS.mmm`. The start defaults to `00:00:00` and the end to the video's duration
5. Adjust the processing settings and run the trial
6. Review the result, refine the settings if necessary, and repeat until you're satisfied. You can then disable Trial mode to process the entire video

The end time must be later than the start time and must not exceed the video's duration.

### Availability and output files

Trial mode is available for **Dehaze**, **Enhance** and **Stabilise** when exactly one eligible video is selected. It is disabled when multiple files are selected, when using **Process all eligible**, or when the video's duration cannot be determined.

Trial mode is **off by default**, so normal processing continues to use the entire video. Trial start and end times apply only to the current processing run and are not saved in presets.

Trial output filenames include the selected time interval, for example:

`clip-enhanced-trial-10s-to-20s.mp4`

This also applies when a custom output filename is specified, keeping trial results separate from full-length outputs.

Audio in trial outputs is encoded to AAC to keep it within the selected time boundaries. Where comparison output is enabled, both sides use the same interval.

### A note about stabilisation

Stabilisation is slightly different from other processing operations because it analyses camera motion over time.

When using Trial mode, both motion detection and rendering operate on the selected interval. This means the result near the boundaries may differ from processing the same section as part of the complete video.

Hover over the **ⓘ** icon beside Trial mode in the Stabilise settings for more information.

Any retained motion data belongs specifically to that trial and should not be treated as equivalent to motion data generated from the complete recording.

## Progress and cancellation

Files run **sequentially on a background thread**, so the interface can show the current file and processing phase. FFmpeg diagnostics appear in the log panel.

Cancel a job to terminate the current encoder and prevent queued files from starting. Partial outputs and temporary motion data are cleaned up. Closing the application while processing is under way requests cancellation; the application exits after the worker has stopped.

## Audio and originals

ReefFrame preserves originals. Video operations either copy or encode audio according to the specific operation's settings. GIFs and PNG snapshots do not contain audio. There is **no automatic audio removal**; for compression, removing audio is an explicit choice.

See [Processing Operations](Processing-Operations) for a summary or [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting) if a job fails.
