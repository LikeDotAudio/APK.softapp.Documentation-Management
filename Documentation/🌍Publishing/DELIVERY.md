# Delivery — Documentation Management

← [Wiki home](../README.md)

- **Repository**: `https://github.com/LikeDotAudio/APK.softapp.Documentation-Management.git`, nested in
  MANAGEMENT.DataMigration at `Documentation Management/`.
- **Build**: none. **Lands**: as a listed card in the OS Launch Pad (through WEB.OsApi's project walk).
- **Tested**: `python3 -m json.tool display.json` (valid JSON); `.apk.scripts/smoke.py` checks that HEAD is pushed.

## Delivered from the 2026-10-30 audit

- **CC-06 wiki (from the SDK/contracts audit)** — the repository had no wiki; `Documentation/` lanes added by `.apk.scripts/wiki.py`, with this delivery page, principles, architecture, an audit and a root README.

## Delivered 2026-11-01

From this repository's own commits (the commit message is the record):

- docs: align roadmap wording with monorepo roadmap.htm (`55bdaae`)

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.
