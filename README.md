# FujiCart v1.0

**Power on. Select. Play.**

FujiCart is a modified version of Robin Edwards' A8PicoCart (https://github.com/robinhedwards/A8PicoCart) firmware for Atari 8-bit computers. It provides a simple menu for browsing and launching supported cartridge images and executable files from the cartridge's built-in flash storage.

FujiCart works independently with the standard Atari OS. When combined with FujiOS and FujiFloppy, it also lets you switch between cartridge and disk software without removing hardware or turning off the computer.

The source code was vibe coded with GPT 6.2 Sol.

## What you need

- An Atari XL/XE computer (tested on an Atari 800XL).
- A compatible RP2040-based A8PicoCart with 16 MB of flash storage.
- FujiCart v1.0 firmware in UF2 format.

## Installation

1. Back up the files on your A8PicoCart and retain its original firmware for recovery.
2. With the Atari powered off, remove the cartridge.
3. Hold the Pico's BOOTSEL button while connecting it to your computer via USB.
4. Copy `FujiCart-v1.0.uf2` to the RPI-RP2 drive and wait for flashing to finish.
5. Reconnect via USB normally, copy your legally obtained `.CAR`, `.ROM` and `.XEX` files to the cartridge's storage, and safely eject it.
6. Disconnect USB, insert the cartridge into the powered-off Atari, and power on.

Do not connect the cartridge to USB while the Atari is powered on.

## Menu controls

Use a joystick or the keyboard to navigate.

| Control | Action |
| --- | --- |
| Up / Down | Select a file |
| Left / Right | Change page |
| FIRE / RETURN | Open folder or launch file |
| ESC | Return to parent folder |
| R | Refresh list |

## Optional: FujiOS and FujiFloppy integration

FujiFloppy v1.1 (https://github.com/moorejh28/FujiFloppy) is modified FujiNet firmware that boots ATR disk images from its SD card. FujiOS v1.0 (https://github.com/moorejh28/FujiOS) is a patch for the Atari XL/XE Revision 2 OS, installed using a compatible replacement ROM such as [One ROM](https://onerom.org/).

With all three projects installed, leave both FujiNet and FujiCart connected.

| Console keys | Action |
| --- | --- |
| RESET | Normal Atari reset |
| SELECT + RESET | Return to the active menu |
| OPTION + RESET | Switch between FujiCart and FujiFloppy |

Hold SELECT or OPTION while pressing RESET. With both devices connected, FujiCart is the default at power-on. Switching restarts the selected launcher; it does not save a running game. The special reset shortcuts require FujiOS. Do not use them with unrelated cartridges.

## Building from source

Install Python 3, Git, CMake, Ninja and the complete Arm GNU embedded toolchain (including newlib). From the extracted source directory, run:

```bash
bash build-fujicart.sh
```

The build script uses Pico SDK 1.5.1 and produces `output/FujiCart-v1.0.uf2`. See `BUILD-PROVENANCE.md` in the source package for additional build information.

## Credits and license

FujiCart was developed by Jason H. Moore with written permission from Robin Edwards, creator of A8PicoCart (Thank You!). Thanks also to Jonathan Halliday, Avery Lee and the FujiNet Team for their contributions to the underlying projects.

Distributed under GNU GPLv3; separate third-party terms remain applicable. See `LICENSE` and `THIRD-PARTY-NOTICES.md` in the source package.
