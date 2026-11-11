## Requirements

- Python 3.14 or later
- `FFmpeg` and `FFprobe`, installed separately from Python dependencies
- The filters and encoders required for your selected operation or _Enhancement Pipeline_ stages
- Stabilisation requires both `vidstabdetect` and `vidstabtransform`.

The `FFmpeg` build should provide `libx264`, AAC encoding and applicable EQ, colour-channel, shadow and palette filters. _ReefFrame_ inspects executable capabilities and a missing feature affects operations or pipeline stages that require it rather than every unrelated tool.

On macOS, Homebrew installations under `/opt/homebrew` and `/usr/local` are supported.

## Install from Source

From a _ReefFrame_ checkout:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
reefframe
```

Alternatively, after installing dependencies:

```sh
python src/main.py
```

## Choosing the Right FFmpeg Installation

If multiple `FFmpeg` builds are installed, _ReefFrame_ can use the first one on `PATH`, or you can set absolute `FFmpeg` and `FFprobe` paths under _Diagnostics / tool paths_. To check VidStab availability:

```sh
ffmpeg -hide_banner -filters
```

Look for `vidstabdetect` and `vidstabtransform`.

## First Processing Job

1. Open _ReefFrame_ and choose the folder containing your footage
2. Select a file in the table
3. Choose an operation from the _Operation_ menu
4. Choose _Process selected_
5. Adjust settings, load defaults or a preset if needed, then start the job and monitor progress in the log
