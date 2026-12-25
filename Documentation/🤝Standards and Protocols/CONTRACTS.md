# Contracts

## Launcher card (`display.json`)

| Field | Value |
|---|---|
| `id` | `Datasheets` |
| `name` | `Datasheets` |
| `icon` | card index emoji |
| `group` / `subGroup` | `Pipeline` / `01 · Event` |
| `kind` | `frames` |
| `class` | `execution` |
| `topic` | `APK.audio/Gui/Display/Datasheets` |
| `autostart` | `false` |
| `description` | launcher text |

Kept by `display.json:2-11` (one JSON object; keys `id, name, icon, group, subGroup, kind, class, description, topic, autostart`). Read by the Launch Pad walker `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270`. The repository publishes and subscribes to nothing itself.

## Audit coverage

Read line by line: `display.json`, `README.md`, `Documentation/🤝Standards and Protocols/CONTRACTS.md`. The repository has no source, compose, Dockerfile or script file. Not read: the other generated pages under `Documentation/` and the screenshots. `walk_project()` belongs to another repository; only its location was checked.
