# PacMan in VHDL

A Pac-Man clone written in VHDL for the Basys 3 FPGA board. It displays over VGA at 800x600 and 60 Hz with 4-bit colour. You play from a computer over a serial connection, and the board's seven-segment display shows the current and highest score.

**This is a copy of [atahanyorganci/pacman-in-vhdl](https://github.com/atahanyorganci/pacman-in-vhdl) by Atahan Yorgancı**, released under the MIT licence. The licence is included in the zip file. The original was a term project for EEE 102 at Bilkent University in 2018, and version 2.0 followed during an internship.

## What you need

- A Basys 3 board. Other boards with VGA, a USB serial interface and four seven-segment digits should work if you edit the constraints file.
- A VGA monitor
- Vivado. The project was made with version 2019.1.
- A serial terminal such as [PuTTY](https://www.putty.org/) or [Docklight](https://docklight.de/)

## Running it

1. Download and extract `pacman-in-vhdl-master.zip`.
2. Connect the board and program it from Vivado's Hardware Manager with `.github/bin/pacman_v2.bit`. To build it yourself, open `pacman.xpr` and generate a bitstream.
3. Open the board's serial port in your terminal at 9600 baud.

## Controls

Type these keys in lower case in the serial terminal:

| Key | Move |
|:--|:--|
| `w` | Up |
| `a` | Left |
| `s` | Down |
| `d` | Right |

## Versions

**v2.0**
- Raised the resolution from 600x400 at 30 Hz to 800x600 at 60 Hz
- Moved the controls from push buttons to serial
- Stored the ghost, player and food sprites in ROM
- Added block RAM for crossing clock domains and Xilinx's clock wizard for the VGA clock

**v1.0**
- First release, with push-button controls and scores on the seven-segment display
