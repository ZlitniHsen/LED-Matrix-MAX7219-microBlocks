# LED Matrix MAX7219 for microBlocks

A microBlocks library for controlling chained 8x8 LED matrices based on the MAX7219 driver.

Author: ZLITNI Hsen  
Current version: 1.50  
License: MIT

## Features

- 1 to 8 chained 8x8 LED matrices
- GENERIC and FC16 matrix layouts
- 0°, 90°, 180° and 270° rotations
- Pixel drawing and reading
- Rows and columns
- Rectangles and circles
- Display shifting
- Built-in shapes and custom 8x8 drawings
- Text display
- Scrolling text
- Text animations
- Counters
- Clock
- Alarm
- Chronometer with Split and Pause modes
- Chronometer reporters
- Periodic Chrono events
- Display brightness
- Display power control

## Installation

Download:

[Download LED_Matrix_MAX7219_v1.50.ubl](library/LED_Matrix_MAX7219_v1.50.ubl)

Then import the library into microBlocks.

## Examples

Six ready-to-use microBlocks example projects are included in the `examples/` folder:

1. [01_Show_Text.ubp](examples/01_Show_Text.ubp) — display text on one GENERIC matrix
2. [02_Draw_Custom_Shape.ubp](examples/02_Draw_Custom_Shape.ubp) — create and display a custom 8x8 drawing
3. [03_Control_Shape_With_Button.ubp](examples/03_Control_Shape_With_Button.ubp) — control displayed shapes with a push button
4. [04_Simple_Clock.ubp](examples/04_Simple_Clock.ubp) — display a clock and read Clock reporters
5. [05_Clock_Scrolling_Text_Alarm.ubp](examples/05_Clock_Scrolling_Text_Alarm.ubp) — Clock, scrolling text and Alarm
6. [06_Chrono_Split_Mode.ubp](examples/06_Chrono_Split_Mode.ubp) — Chronometer Split mode and `Chrono every`

The illustrated examples guide is available here:

[LED_Matrix_MAX7219_v1.50_Examples.pdf](docs/LED_Matrix_MAX7219_v1.50_Examples.pdf)

It includes the configuration, wiring, microBlocks code and real hardware results for all six examples.

### Hardware examples

![Show Text on a GENERIC MAX7219 matrix](images/example-01-show-text.jpg)

![Button-controlled shape](images/example-03-button.jpg)

![Clock on four FC16 modules](images/example-04-clock.jpg)

![Alarm test on eight FC16 modules](images/example-05-alarm.jpg)

![Chrono test on eight FC16 modules](images/example-06-chrono.jpg)

### Video demonstrations

Two short real-hardware demonstrations are included in the `videos/` folder:

- [example-5-clock-alarm.mp4](videos/example-5-clock-alarm.mp4) — demonstrates the Clock Alarm example, with the LED remaining on for 3 seconds when the alarm is triggered.
- [example-6-chrono-split.mp4](videos/example-6-chrono-split.mp4) — demonstrates Split mode: the displayed time freezes while elapsed time continues, and the `Chrono every` event triggers at the 10-second interval.

## Wiring

The default pins are configured for ESP32:

| MAX7219 | ESP32 |
|---------|-------|
| CLK | GPIO18 |
| CS | GPIO5 |
| DIN | GPIO23 |
| VCC | Power supply appropriate for your module |
| GND | GND |

The pins can be changed using the `Matrix init` block.

For multi-module chains, use an adequate regulated 5 V supply and connect the matrix supply GND and the ESP32 GND together.

For micro:bit, Raspberry Pi Pico, Citilab ED1, or other boards, select pins appropriate for the board.

## Matrix initialization

Use:

`Matrix init -- CLK _ -- CS _ -- DIN _ -- Type _ -- Devices _`

Matrix types:

- `GENERIC`
- `FC16`

Number of modules:

- 1 to 8

Default initialization:

- CLK: 18
- CS: 5
- DIN: 23
- Type: GENERIC
- Devices: 1

## Rotation

Supported rotations:

- 0°
- 90°
- 180°
- 270°

Use:

`Matrix rotation _`

The logical display dimensions automatically follow the selected rotation.

## Drawing

The library provides blocks for:

- Set pixel
- Get pixel
- Row / Column
- Rectangle
- Circle
- Shift
- Built-in shapes
- Custom 8x8 drawings
- Clear / Fill / Invert

## Text

Text functions include:

- Static text
- Scrolling text
- Inverted scrolling text
- Text effects
- Counters
- Joining values and text

Built-in effects:

- dissolve
- wipe
- row wipe
- matrix rain
- curtain

## Built-in shapes

The library includes:

- Smiley
- Sad
- Heart
- Cross X
- Check
- Right Arrow
- Left Arrow
- Up Arrow
- Down Arrow
- House
- Ghost
- Circle
- Square
- Triangle
- Lightning
- Star
- Bell
- Play
- Pause
- Stop
- Music
- Question
- Battery

Shapes can also be inserted into joined text using the `Shape _` reporter.

## Clock

Two clock blocks are available:

`Matrix clock -- Hr _ -- Min _ -- Sec _`

and:

`Matrix clock -- Hr _ -- Min _ -- Scroll text _ -- delay _ ms`

Clock reporters:

- Hr
- Min
- Sec

### Clock requirements

Clock display requires exactly:

- 4 modules, or
- 8 modules

Clock display is not supported with 1, 2, 3, 5, 6 or 7 modules.

The clock separator position is calibrated for FC16 modules.

## Alarm

Use:

`Matrix alarm -- Hr _ -- Min _ -- Sec _`

The reporter becomes true once when the configured time is reached.

Multiple `Matrix alarm` blocks with different times have been experimentally tested on ESP32. In v1.50, however, alarm blocks share an internal trigger state, so they should not be considered fully independent alarms.

## Chronometer

Use:

`Matrix chrono -- mode _ -- control pin _ -- pull-up _`

Available modes:

- Split
- Pause

`Split` is the default mode.

### Button operation

Short presses:

1. Start
2. Split or Pause
3. Resume

Long press:

- 700 ms or more
- Reset + Stop

### Split mode

During Split:

- the displayed time is frozen;
- elapsed time continues;
- Chrono reporters continue;
- `Chrono every` continues.

Press the button again to return immediately to the current elapsed time.

### Pause mode

During Pause:

- the displayed time is frozen;
- elapsed time is paused;
- Chrono reporters are frozen;
- `Chrono every` is paused.

Press the button again to resume.

Time spent paused is not added to the chronometer.

## Chronometer button with internal pull-up

When `pull-up` is enabled, connect the button between the selected control pin and GND.

Example tested on ESP32:

`GPIO14 -> push button -> GND`

No external pull-up resistor is required on the tested ESP32 configuration.

## Chronometer reporters

Available reporters:

- `Chrono Min`
- `Chrono Sec`
- `Chrono C.Sec`

`C.Sec` represents centiseconds.

## Chrono every

Use:

`Chrono every _ Sec (once)`

This reporter becomes true once for each matching interval.

In Split mode, intervals follow continuous elapsed time.

In Pause mode, intervals stop during Pause and resume with chronometer time.

## Chronometer with 4 modules

With 4 modules, the compact display uses:

`M:SS.D`

where `D` represents tenths of a second.

The visible minute digit cycles every 10 minutes:

`0:00.0 -> ... -> 9:59.9 -> 0:00.0 -> ...`

This is only a visual cycle.

The internal elapsed time is not reset.

For example, after 10 minutes:

- the display cycles back to `0:00.0`;
- `Chrono Min` continues to 10 and beyond;
- the other reporters continue normally;
- `Chrono every` continues using the real elapsed chronometer time.

## Chronometer with 8 modules

The 8-module display provides a larger time display with minutes, seconds and centiseconds.

## Display power

Use:

`Matrix display power On`

or:

`Matrix display power Off`

Power control has been tested together with multitasking scenarios on ESP32.

## Hardware validation

The library supports configurable pins and is designed for use with microBlocks-compatible boards.

Recent development and hardware validation were performed primarily on ESP32 with MAX7219 matrices.

The published examples include real hardware tests with:

- one GENERIC module;
- one FC16 module;
- a 4-module FC16 chain;
- an 8-module FC16 chain.

Recent initialization, multitasking, Clock and Chronometer changes have been physically validated on ESP32.

Raspberry Pi Pico, micro:bit and Citilab ED1 have not yet been physically validated for the latest changes.

This distinction is intentional: software support should not be confused with completed hardware validation.

## Multitasking

The library includes cooperative mechanisms intended to improve behavior when several microBlocks tasks access the display.

The current implementation includes:

- cooperative initialization arbitration;
- framebuffer snapshots during rendering;
- cooperative SPI locking;
- cooperative display power handling.

These mechanisms were experimentally validated on ESP32.

They should not be interpreted as hardware-level or atomic mutex guarantees.

## Timing

Clock and Chronometer functions use the platform `millis` timing mechanism.

Long-running timing is therefore subject to the `millis` rollover behavior of the target platform.

## Known limitations

- Clock display requires exactly 4 or 8 modules.
- Chronometer display requires exactly 4 or 8 modules.
- Clock separator positioning is calibrated for FC16 modules.
- Recent changes have been physically validated primarily on ESP32.
- Other supported boards still require validation of the latest changes.

## Version 1.50

Version 1.50 includes major stability and Chronometer improvements, including:

- improved cooperative initialization behavior;
- rendering based on framebuffer snapshots;
- multitasking improvements;
- Split and Pause Chronometer modes;
- Chronometer reporters;
- `Chrono every _ Sec (once)`;
- internal pull-up button handling validated on ESP32;
- compact 4-module Chronometer display;
- continuous internal timing across the 4-module 10-minute visual cycle;
- documentation and interface cleanup.

## License

MIT License.

See the `LICENSE` file for the complete license text.

## Author

ZLITNI Hsen

YouTube:  
https://www.youtube.com/@mblock5752/videos
