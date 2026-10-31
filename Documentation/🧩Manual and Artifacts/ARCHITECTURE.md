# Architecture — Documentation Management

← [Wiki home](../README.md)

| Part | File | What |
|---|---|---|
| Launcher card | `display.json` | `id: Datasheets`, `group: Pipeline`, `subGroup: 01 · Event`, `kind: frames`, `topic: APK.audio/Gui/Display/Datasheets` (the default display topic for its id), `autostart: false` |

No code, no topic it publishes, no endpoint. The Launch Pad walker reads the card from the checkout
(`WEB.OsApi/SRC/server.py` `walk_project()`); the OS is baked into WEB.OsApi and WEB.Frontend-Assets, so a card
edit reaches a bench after `up-stack.sh WEB.OsApi`.
