Welcome to the SiLGA wiki!

Here we'll be laying out the current plans for the project in the near-term.

SiLGA itself is divided into three major parts:
* Handling input commands & translating into device functionality
* The graphics rendering pipeline
* Translating and outputting the rendered graphics to an external display protocol.

For version 0.0.1 these are the following goals for each portion, respectively:
* Take input commands via SPI which specify the points of static triangles to draw and an 8-bit color value.
* Render up to 8 triangles at a time, with proper layering of them, line-by-line for a computer screen.
* Translate the output of the render pipeline into a VGA output for a computer monitor.