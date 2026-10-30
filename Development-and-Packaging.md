This page is aimed at contributors working from a ReefFrame source checkout.

## Architecture at a glance

ReefFrame is a **PySide6 desktop application**. Processing uses an **external FFmpeg/FFprobe installation**, not the original reference Bash scripts. Parameter dialogs and processing implementations are separated by operation. A background worker performs batch jobs sequentially while reporting progress and diagnostics.

The repository's own code and test files are the authoritative source for implementation details and current supported parameters.

## Verify the project

From the repository checkout with development dependencies installed:

```sh
ruff check src tests scripts/build_icon.py
ruff format --check src tests scripts/build_icon.py
pytest -q
python -m build
```

Integration tests generate temporary synthetic clips, both with and without audio, and exercise all seven operations and the supported comparison modes. They require FFmpeg. VidStab tests skip when those filters are not available.

To run tests with a Homebrew `ffmpeg-full` build at the documented Apple Silicon path:

```sh
PATH="/opt/homebrew/opt/ffmpeg-full/bin:$PATH" pytest -q
```

Adjust the path to match your installation where necessary.

## Regenerate the application icon

The original editable icon artwork is `assets/icons/reefframe.svg`, featuring coral, water, and a viewfinder/play motif. Run:

```sh
python scripts/build_icon.py
```

The script uses the project's Qt dependency to generate a 1024px PNG, a standard-size PNG-backed macOS ICNS and the packaged runtime image; it does not require external artwork or raster libraries. The application sets its window icon, while the macOS bundle uses the ICNS for Finder and Dock.

## Build the macOS app

```sh
pyinstaller --clean --noconfirm ReefFrame.spec
```

The maintained spec builds `dist/ReefFrame.app`, which can be copied to Applications and launched in Finder. The setuptools wheel includes the bundled defaults and runtime icon.

**FFmpeg is not bundled:** it remains an external prerequisite. Builds target the machine's architecture. Public distribution requires appropriate signing and notarisation; local development does not.

## Coding standards

Follow the repository's `docs/Project Briefs/Project Coding Standards.md` when making changes. Keep GUI dialogs, operation processors and shared task infrastructure clearly separated; add or update tests for changes in behaviour.
