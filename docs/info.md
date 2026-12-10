<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project generates a 640 × 480 VGA display showing a bouncing Tiny Tapeout logo.

The design uses a VGA synchronization generator to produce horizontal and vertical synchronization signals and track the current pixel position. A bitmap ROM stores the logo pattern, while a colour palette determines the RGB output.

The logo moves diagonally across the screen and changes direction whenever it reaches a screen boundary. Each time the logo bounces, its colour changes if colour mode is enabled.

Two input switches control the display:

- **ui_in[0]**: Enables tiling mode, which repeats the logo pattern across the screen.
- **ui_in[1]**: Enables colour mode, allowing the logo to change colours when bouncing. Otherwise, the logo remains white.

## How to test

1. Connect the TinyVGA PMOD to the Tiny Tapeout board and connect it to a VGA monitor.
2. Power on the board and observe the bouncing logo on the screen.
3. Set `ui_in[0]` to 1 to enable tiling mode and observe the repeated logo pattern.
4. Set `ui_in[1]` to 1 to enable colour mode and observe the logo changing colours when it bounces.
5. Set both inputs to 0 to display a single bouncing white logo.

## External hardware

- TinyVGA PMOD
- VGA monitor
- VGA cable
