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

## Progress and cancellation

Files run **sequentially on a background thread**, so the interface can show the current file and processing phase. FFmpeg diagnostics appear in the log panel.

Cancel a job to terminate the current encoder and prevent queued files from starting. Partial outputs and temporary motion data are cleaned up. Closing the application while processing is under way requests cancellation; the application exits after the worker has stopped.

## Audio and originals

ReefFrame preserves originals. Video operations either copy or encode audio according to the specific operation's settings. GIFs and PNG snapshots do not contain audio. There is **no automatic audio removal**; for compression, removing audio is an explicit choice.

See [Processing Operations](Processing-Operations) for a summary or [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting) if a job fails.
