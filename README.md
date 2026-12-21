# OVERCLOCK firmware updates

This repository holds the firmware update files for the OVERCLOCK Field Computer.

Owners: do not download from here. Open GET UPDATE on your clock (SETTINGS, WIFI) and scan the code. The update page gives you the right file for your clock and the steps.

## What is here

- `updates.json`: the list of firmware files. The update page on overclockdash.com reads it.
- `files/`: the firmware files. One file for each screen shape. The newest version in `updates.json` is the one the page offers. Older versions stay in the same folder.

## For the firmware chat: how to add a release

1. Copy the two files into `files/`. Keep the names: `OVERCLOCK_V2_<version>a.bin` (landscape) and `OVERCLOCK_V2_<version>b.bin` (portrait).
2. Add one entry for each file to `files` in `updates.json`: `shape`, `board`, `version`, `date`, `bytes`, `sha256`, `file`, `changes`.
3. Before the push, check that the size and the SHA-256 of each file match the build output.
4. Commit and push. The update page shows the new version by itself. No website change is needed.

Do not remove old entries. The page lists them under "Older versions".

Only release builds go here. No factory test, bench, demo or crash test builds.
