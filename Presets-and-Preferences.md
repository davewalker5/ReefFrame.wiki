Every operation ships with a **version-1 JSON default** under `src/config/defaults`. These shipped defaults are immutable within the application and can be restored at any time.

## Save and load a preset

In an operation's parameter dialog:

1. Adjust the settings to suit the footage.
2. Choose **Save preset as** to export the settings to a named JSON file.
3. Use **Load preset** to import that file again later.
4. Restore defaults if you want to return to the shipped configuration.

Presets are **specific to their operation** and contain three top-level members:

```json
{
  "version": 1,
  "operation": "<operation identifier>",
  "settings": {
    "<setting name>": "<operation-specific value>"
  }
}
```

This is an **illustration of the JSON structure**, not a valid preset to import. Actual `settings` fields must exactly match the operation's supported schema and types.

ReefFrame rejects unknown keys, presets for another operation, unsupported types and values outside allowed ranges. Defaults can always be recovered.

## Where files are stored

ReefFrame uses the standard locations provided by your operating system to store application preferences, presets and diagnostic logs. This avoids requiring you to configure storage locations manually and ensures that application data is kept in the appropriate folders on each platform.

### Preferences and presets

ReefFrame uses Qt's `QStandardPaths.AppConfigLocation` to determine its configuration directory.

| Platform | Application configuration location                                                  |
| -------- | ----------------------------------------------------------------------------------- |
| macOS    | `~/Library/Preferences/ReefFrame/ReefFrame/`                                        |
| Windows  | `%LOCALAPPDATA%/ReefFrame/ReefFrame/`                                               |
| Linux    | `$XDG_CONFIG_HOME/ReefFrame/ReefFrame/` (normally `~/.config/ReefFrame/ReefFrame/`) |

The configuration directory contains `preferences.ini` and the suggested `presets` folder. The last-used footage folder and window geometry are stored in application preferences, separately from per-operation presets.

When upgrading from an earlier version, ReefFrame copies existing preferences and presets from their previous locations if the corresponding files or folders do not already exist in the new locations. The originals are retained.

Presets explicitly saved to other locations remain wherever you chose to store them.

### Diagnostic logs

Diagnostic logs are stored separately from preferences, using `QStandardPaths.AppLocalDataLocation` with a `logs` subfolder.

The log is reset each time ReefFrame starts, preventing it from growing indefinitely. It records diagnostic information for the current session.

See [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting) for the log locations on each platform and further information about troubleshooting.

See [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting) for logging and tool selection.