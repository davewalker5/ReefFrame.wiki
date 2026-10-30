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

| Platform | Application configuration location |
| --- | --- |
| macOS | `~/Library/Application Support/ReefFrame/` |
| Other platforms | `~/.config/ReefFrame/` |

On macOS the **suggested** preset folder is `~/Library/Application Support/ReefFrame/presets`. Preferences and `reefframe.log` live in the application configuration directory. The last-used folder and the window geometry are saved separately from per-operation presets.

See [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting) for logging and tool selection.
