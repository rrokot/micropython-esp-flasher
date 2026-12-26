# <img src="assets/micropython-esp-flasher.svg" width="32" height="32" alt=""> micropython-esp-flasher

Flash or update MicroPython firmware on ESP32 and ESP32-S3 boards.

![MicroPython update countdown](docs/screen.svg)

## Features

- Detect USB serial ports and update multiple boards.
- Select firmware by chip, flash size, and PSRAM. When PSRAM cannot be detected (ESP32 WROVER),
  a board without MicroPython gets the SPIRAM build first and keeps it only if PSRAM is found;
  a board with MicroPython keeps the installed build variant.
- Skip current or newer firmware; correct known build mismatches.
- Check filesystem compatibility and require confirmation before data loss.
- Cache firmware for offline use and update the tool from GitHub Releases.

## Usage

[Releases](https://github.com/rrokot/micropython-esp-flasher/releases/latest): Windows x64, Linux x64/ARM64, macOS Intel/Apple Silicon.
Linux requires glibc ≥ 2.35, `libudev.so.1`, and serial port permissions.

The default action is automatic update. During the countdown, a key or click opens the action menu.
`Erase and install` deletes all files on the board.
