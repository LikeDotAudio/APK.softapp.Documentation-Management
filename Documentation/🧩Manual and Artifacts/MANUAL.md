# Manual: Documentation Management (Datasheets card)

This manual uses Simplified Technical English.

## Purpose

This repository is one launcher card. The name of the card is "Datasheets". It groups the intake lane for reference material from other people.

## Before you start

- Use an APK OS bench with WEB.OsApi.

## Install

1. Clone this repository into `MANAGEMENT.DataMigration` as a submodule.
2. Run `up-stack.sh WEB.OsApi` after you change the card.

CAUTION: A rebuild of WEB.OsApi stops requests that are in progress. Do it at a quiet time.

## Operate

1. Open the Launch Pad.
2. Find the group "Pipeline" and the sub-group "01 · Event".
3. Select "Datasheets".

The card does not start by itself.

## Screen

The repository has no screen of its own. The picture shows the output of `cat display.json`.

![The card file](../%F0%9F%93%B8Shots/display-json.png)

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The card is not in the Launch Pad | The submodule is not checked out. | Run `git submodule update --init`. |
| A change does not show | The image holds the old copy. | Rebuild WEB.OsApi. |

## Limits

- The repository holds no datasheets and no code.
- The text in the card gives a datasheet count. No check keeps the count correct.
