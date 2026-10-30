# Getting Started

[← Wiki home](Home)

## Requirements

- **Python 3.14 or later** to run the application from a source checkout.
- **FFmpeg and FFprobe**, installed separately from Python dependencies.
- FFmpeg features needed for the operation you intend to use. In particular, stabilisation needs **both `vidstabdetect` and `vidstabtransform`**.

The FFmpeg build should provide `libx264`, AAC encoding and the EQ, vibrance and palette filters for the respective operations. The application inspects executable capabilities: a missing feature disables only the affected operation.

On macOS, Homebrew installations under `/opt/homebrew` and `/usr/local` are supported. A suitably compiled `ffmpeg-full` build may supply VidStab, but the formula name is not proof of filter support.

## Install from source

In a checkout of the ReefFrame repository, run:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
reefframe
```

As an alternative to the `reefframe` command, after dependencies have been installed:

```sh
python src/main.py
```

The developer installation (`.[dev]`) follows the project's documented source-checkout workflow.

## Choosing the right FFmpeg installation

If several FFmpeg builds are installed, ReefFrame can use the one appearing first on `PATH`. Alternatively, specify the **absolute paths** to FFmpeg and FFprobe in **Diagnostics / tool paths**. This panel displays the selected paths and detected build versions.

For an installation with VidStab, check that the selected FFmpeg executable exposes the relevant filters:

```sh
ffmpeg -hide_banner -filters
```

Look for `vidstabdetect` and `vidstabtransform` in its output.

## First processing job

1. Open ReefFrame and choose the folder containing your videos.
2. Select a file in the file table.
3. Choose a compatible processing operation.
4. Select **Process selected**.
5. Review the operation's parameter dialog; load defaults or a preset if needed.
6. Choose **OK** to start, then monitor progress and the log.

See [Working with Footage](Working-with-Footage) for batch processing and output behaviour.

## Installed macOS application

A developer-built `dist/ReefFrame.app` can be copied to Applications and opened from Finder. **FFmpeg is still an external prerequisite**; the application bundle does not remove that requirement. See [Development and Packaging](Development-and-Packaging) for build and distribution notes.
