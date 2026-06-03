# RoboBike Coin Reader — Firmware Flasher

This repo hosts a browser-based flasher for the RoboBike Coin Reader
firmware running on the Arduino Nano ESP32. Visiting the GitHub Pages URL
in Chrome or Edge lets anyone flash a fresh board in about 30 seconds.

## Updating the firmware

1. Edit the .ino sketch as needed. Bump the version string in the WHO reply.
2. Re-run the Claude Code setup prompt (or re-run the build steps manually):
   - `arduino-cli compile -b arduino:esp32:nano_nora --output-dir build /path/to/sketch`
   - Copy `build/*.bin` into this repo, renamed per the manifest.
3. Bump the `version` field in `manifest.json` to match the firmware.
4. `git commit -am "Firmware vX.Y.Z"; git tag vX.Y.Z; git push --tags`.
   GitHub Pages will serve the new binaries automatically — the team's
   bookmark always points at the latest.

## Manifest offsets

The offsets in `manifest.json` (0, 0x8000, 0xe000, 0x10000) match the default
Arduino ESP32 partition scheme. Don't change them unless the partition table
itself changes.
