# Helper Windows Binaries

Public binary distribution channel for Helper, the local-first voice assistant for Windows.

Releases here are built automatically from [larholl/helper](https://github.com/larholl/helper) via GitHub Actions. Source lives in that repo (private).

Each release ships a single `helper.exe` (~120MB, includes PyQt6 + ML libraries). Embedding models download to the user's cache on first run.

## Install

Download `helper.exe` from the latest release, save somewhere convenient (e.g. Desktop), and double-click.

## Auto-update

Helper checks this repo's releases on launch and silently downloads newer versions in the background. Updates apply on next launch — no prompts, no clicks.
