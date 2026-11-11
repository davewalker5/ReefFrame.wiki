## Selecting a Folder

Choose a footage folder in _ReefFrame_. The sortable file table shows `.mp4` and `.mov` files in that folder only - subfolders are not scanned.

The _Convert MOV to MP4_ operation accepts MOV files while the other video operations accept MP4. Processed outputs remain eligible for later processing, although repeated encoding can affect quality. The [Enhancement Pipeline](Enhancement-Pipeline) can combine selected MP4 operations without creating an encoded video between stages.

## Process Selected Files

Select one or more rows and choose _Process selected_. Files that do not match the selected operation's supported input type are excluded and the log reports how many were ineligible.

## Process All Matching Files

Choose _Process all eligible_ to process every suitable file in the selected folder. _ReefFrame_ captures the input list when the job starts so outputs generated during processing are not added to the current batch.

## Set Parameters and Choose Outputs

Standalone operations have their own settings dialogs.

The _Enhancement Pipeline_ first displays a stage selection dialog and then displays a settings dialog with sections for each of the chosen stages. _Change operations..._ on the second dialog lets you return to stage selection without losing edits made during the current configuration session.

You can restore defaults, load a saved preset or use the settings _ReefFrame_ remembered from a previous session. See [Presets and Preferences](Presets-and-Preferences) for details.

For batches, leave the output filename blank to allow _ReefFrame_ to construct a distinct destination name for each source. A shared custom filename can cause collisions, in which case later outputs may be skipped.

Existing outputs are skipped unless _Overwrite existing outputs_ is enabled. The original source file is never a valid destination, even if overwriting is permitted.

## Trial Processing

Trial mode processes a selected time offset and interval so you can evaluate settings on a representative part of the recording before running the full video. It is particularly useful for difficult lighting, strong colour casts or camera motion.

Trial mode is off by default and is disabled when multiple files are selected, the source duration is unknown, or _Process all eligible_ is used to start processing. Trial interval settings apply to the current job and are not stored in Enhancement Pipeline presets.

Output names identify the trial section, for example `clip-enhanced-trial-10s-to-20s.mp4`.

### A Note about Stabilisation

Stabilisation analyses motion over time and in trial mode both detection and rendering apply to the selected interval, so the result near the interval's edges may differ from processing that section as part of a complete video.

## Progress and Cancellation

Files run sequentially on a background thread and _ReefFrame_ reports progress and `FFmpeg` diagnostics during processing. A pipeline using stabilisation has a motion-detection phase followed by rendering while without stabilisation a single render is used.

Cancel stops active processing, prevents queued files from starting and cleans up partial outputs and temporary motion data.
