# Changelog

All notable changes to LED Matrix MAX7219 for microBlocks are documented here.

## [1.50] - 2026-08-21

### Added

- Chronometer Split mode.
- Chronometer Pause mode.
- `Chrono Min`, `Chrono Sec` and `Chrono C.Sec` reporters.
- `Chrono every _ Sec (once)` reporter.
- Long-press Reset + Stop control.
- Compact 4-module Chronometer display.
- 10-minute visual cycling for the 4-module Chronometer while internal elapsed time continues.

### Improved

- Cooperative initialization behavior for multitasking.
- Rendering consistency using framebuffer snapshots.
- Cooperative SPI access.
- Display Power behavior in multitasking scenarios.
- Chronometer button handling with internal pull-up on ESP32.
- Clock and Chronometer documentation.
- Hardware-validation documentation.

### Fixed

- Double-initialization issue reproduced in concurrent ESP32 tasks.
- Unstable Chronometer button behavior with internal pull-up on the tested ESP32 configuration.
- 4-module Chronometer behavior after `9:59.9`.

### Validation

Version 1.50 was extensively tested on ESP32 with MAX7219 matrices.

Published hardware examples include:
- one GENERIC module;
- one FC16 module;
- a 4-module FC16 chain;
- an 8-module FC16 chain.

Clock and Chronometer configurations were physically tested on ESP32 with FC16 modules.

Raspberry Pi Pico, micro:bit and Citilab ED1 still require physical validation for the latest changes.