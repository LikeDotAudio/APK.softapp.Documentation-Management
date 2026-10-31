# Documentation Management

> 📇 **Datasheets** — the launcher card for the *Event › Datasheets* intake lane: a `display.json` and nothing else.

📚 **Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

## What it is

One file, `display.json`: the frames card `Datasheets` (group `Pipeline`, sub-group `01 · Event`, kind `frames`).
It names the lane where other people's reference material becomes something usable — the schematic-symbol
proposal, the machinist's calculators, the microphone datasheets and the scraper that fetches their pages. The
members are their own repositories; this card only groups them in the launcher.

* **Read by**: the OS Launch Pad walker (`PODS/POD.THIN/WEB.OsApi/SRC/server.py` `walk_project()`), which lists it.
* **Nested in**: MANAGEMENT.DataMigration (`.gitmodules`), as its own repository.
* **Remote Repository**: `https://github.com/LikeDotAudio/APK.softapp.Documentation-Management.git`

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-31 11:15 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
