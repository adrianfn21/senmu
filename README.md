# senmu

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.25%2B-064F8C?logo=cmake&logoColor=white)
![SFML](https://img.shields.io/badge/SFML-2.x-8CC445?logo=sfml&logoColor=white)
![Status](https://img.shields.io/badge/status-playable-yellowgreen)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE.md)

A NES emulator written from scratch in modern C++, with an SFML front end.

## Features

- MOS 6502 CPU, validated against `nestest`
- iNES ROM loading, Mapper 0 (NROM) only
- PPU (NTSC 2C02, not cycle-accurate): background and sprites, scrolling (fine X/Y and split-screen), nametable mirroring,
  sprite/background priority, 8 sprites per scanline, sprite overflow, an approximate sprite 0 hit, and OAM DMA
- Debug view showing nametables, pattern tables and palettes

## Screenshots

<p>
  <img src="docs/images/donkeykong_menu.png" alt="Donkey Kong title screen" width="320">
  <img src="docs/images/donkeykong_ingame.png" alt="Donkey Kong first level" width="320">
  <br>
  <img src="docs/images/donkeykong_debug.png" alt="Donkey Kong in debug view" width="644">
</p>

## Getting started

Requirements: CMake 3.25+, a C++20 compiler and [vcpkg](https://vcpkg.io), which installs the other dependencies.

```sh
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake
cmake --build build
./build/src/NES_SFML <path/to/game.nes>
```

| Key        | Action                     |
|------------|----------------------------|
| Arrow keys | D-pad                      |
| X / Z      | A / B                      |
| Enter      | Start                      |
| Backspace  | Select                     |
| Tab        | Switch between play and debug view |
| Space      | Change the debug palette   |

See [docs/dev_getting_started.md](docs/dev_getting_started.md) for detailed build options, extra system packages and how to run
the tests.


## Missing features

- APU (audio)
- Mappers other than Mapper 0
- 8x16 sprites

## Known bugs

- Sprite 0 hit is set at a fixed scanline instead of when sprite 0 overlaps the background, so games that rely on it
  for timing (other than Super Mario Bros.) may glitch
- Sprites always use the first pattern table, ignoring the one selected in PPUCTRL
- Writes to OAMDATA (`$2004`) don't auto-increment OAMADDR; sprite uploads through OAM DMA work fine
- Performance is poor: building the SFML images for each frame is currently the main bottleneck