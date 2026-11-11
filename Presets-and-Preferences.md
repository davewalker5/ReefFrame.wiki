_ReefFrame_ includes shipped defaults and support for reusable JSON presets and persistent user preferences:

| Type             | Purpose                                                      |
| ---------------- | ------------------------------------------------------------ |
| Shipped Defaults | Restore the application's initial settings                   |
| Presets          | Explicitly saved configuration files you can reload or share |
| Preferences      | Remember your working choices automatically between sessions |

## Save and Load a Preset

In an operation's parameter dialog:

1. Adjust the settings to suit the footage
2. Choose _Save preset as_ to export a named JSON preset
3. Use _Load preset_ to import it later
4. Choose _Load default_ to restore the defaults

The _Enhancement Pipeline_ also offers _Load preset_ from its initial stage selection dialog, allowing a saved selection of stages to be restored before opening the settings sections.

Presets are operation-specific, validated on import, and separate from the automatically remembered last-used settings.

### Older Enhance Presets

The former fixed _Enhance_ operation contained brightness, two contrast stages and vibrance. The _Enhancement Pipeline_ has selectable stages but no vibrance stage so older _Enhance_ presets are not accepted by the _Enhancement Pipeline_ and if an attempt is made to load one the application reports that the configuration must be recreated.

## Remembered Settings

_ReefFrame_ remembers:

- The last-selected _Enhancement Pipeline_ stages
- The last-used parameters for each pipeline stage
- The last-used settings for standalone processing operations
- The last directory used to load or save a preset
- Existing application preferences such as the footage folder and window geometry

These choices persist across application restarts. _Load default_ deliberately restores shipped defaults rather than loading the last used settings.

## Where Files are Stored

The application uses operating-system locations provided by Qt to store user preferences and log files.

### User Preferences and Presets

| Platform | Application configuration location                                                  |
| -------- | ----------------------------------------------------------------------------------- |
| macOS    | `~/Library/Preferences/ReefFrame/ReefFrame/`                                        |
| Windows  | `%LOCALAPPDATA%/ReefFrame/ReefFrame/`                                               |
| Linux    | `$XDG_CONFIG_HOME/ReefFrame/ReefFrame/` (normally `~/.config/ReefFrame/ReefFrame/`) |

The configuration directory contains `preferences.ini` and the suggested `presets` folder, though presets may be explicitly saved elsewhere.

### Diagnostic logs

Diagnostic logs are stored separately from preferences, using `QStandardPaths.AppLocalDataLocation` with a `logs` subfolder. The log is reset at each application start.
