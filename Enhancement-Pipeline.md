The _Enhancement Pipeline_ replaces the former fixed _Enhance_ sequence with a selectable set of video-processing stages. It is intended for combining adjustments in one job without repeatedly encoding the result between stages. The original video is preserved.

## Select the Stages

Select _Enhancement Pipeline_ from the Operation menu, choose the MP4 footage to process, then click _Process selected_ or _Process all eligible_.

A stage selection dialog is displayed. Select at least one stage then click _Continue_ to open the settings dialog to configure the selection or click _Load preset_ to load a JSON preset file.

In the settings dialog, click _Change operations ..._ to revise the selection without losing values entered during the current configuration session.

The initial default stage selection is _Stabilise, Dehaze_ and _Reduce Size_. After you use the pipeline, _ReefFrame_ remembers your last-selected stages and settings between application sessions.

_Load default_ on the settings dialog restores the default pipeline defaults instead of the last-used configuration.

## Available Stages and Processing Order

The processing order is fixed, as follows:

| Order | Stage                                | What it does                              | Controls                                                         |
| ----- | ------------------------------------ | ----------------------------------------- | ---------------------------------------------------------------- |
| 1     | _Stabilise_                          | Correct camera motion                     | Shakiness, accuracy, smoothing, automatic zoom, keep motion data |
| 2     | _Dehaze_                             | Apply brightness and contrast adjustments | Contrast, brightness                                             |
| 3     | _Colour Correction_                  | Rebalance colour-channel contributions    | Red, green and blue gains                                        |
| 4     | _Gamma Correction and Shadow Uplift_ | Adjust midtones and shadows               | Gamma, shadow lift, shadow range                                 |
| 5     | _Contrast Enhancement_               | Adjust final tonal contrast               | Contrast                                                         |
| 6     | _Reduce Size_                        | Set the final encoding quality and speed  | CRF and encoder preset                                           |

Only settings for the selected stages appear in the settings dialog. _Reduce Size_ is an encoding choice, not a second video-processing pass and while selecting it alone is valid it does not guarantee the resulting file will always be smaller.

## Shared Settings

The settings dialog also provides settings shared by the whole pipeline:

| Setting                    | Description                                                                                                                                                                                                                                    |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Output encoding            | When Reduce Size is not selected, configure the single final encoding using CRF and encoder preset (default CRF 18 / `slow`). When Reduce Size is selected, these controls appear in the Reduce Size section instead (default CRF 26 / `slow`) |
| Audio                      | Choose copy, encode to AAC or remove audio. Copy is the default for the pipeline                                                                                                                                                               |
| Comparison                 | Create one side-by-side video showing the original on the left and the complete selected pipeline result on the right                                                                                                                          |
| Trial mode                 | Process a selected time interval when exactly one file with known duration has been explicitly selected                                                                                                                                        |
| Output filename            | Leave blank for automatic naming, or enter a custom name - the `.mp4` extension is added if missing                                                                                                                                            |
| Overwrite existing outputs | Overwrite output files - the source video is never overwritte                                                                                                                                                                                  |
| Presets and defaults       | Save or load a pipeline preset, or restore shipped defaults                                                                                                                                                                                    |

The automatic output filename retains the established _`-enhanced.mp4`_ suffix - see [Working with Footage](Working-with-Footage) for more details.

## Trial and Comparison

Trial mode is useful for refining corrections on a challenging part of a recording. It applies to a single explicitly selected video with a known offset from the start and duration. It is not available for _Process all eligible_, even if that folder happens to contain one matching video.

Comparison mode produces one video with the unprocessed original on the left and the processed video on the right. The combined pipeline does not create the extra lossless comparison-video intermediate used by the standalone stabilise operation.

## Presets and Compatibility

Pipeline presets record which stages are enabled and the parameters for each. Presets saved for the former fixed _Enhance_ implementation are not compatible: They included a vibrance adjustment that is no longer a pipeline stage. _ReefFrame_ rejects those legacy presets rather than silently changing their meaning. Recreate the desired settings using the new pipeline and save a fresh preset.

For further detail, see [Presets and Preferences](Presets-and-Preferences).

## What to Expect

- Combining Dehaze and Contrast Enhancement applies two contrast adjustments, so inspect highlights and shadow detail for clipping or loss of information
- Aggressive shadow lifting or colour-channel gains may reveal noise or clip colour values
- The pipeline adjusts recorded image data; it does _not_ restore information that the camera never captured
