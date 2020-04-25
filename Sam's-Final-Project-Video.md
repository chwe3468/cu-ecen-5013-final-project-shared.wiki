
# Overview
This page provide's an overview of Sam's contribution to the AESD Final Project

# Video Outline
See <video link>

The video demonstrates
* Server and log creation functionality
* LCD image display

## Challenges
The hardest challenges of this project came from interfacing with the LCD screen. The physical hardware required specific configuration and interfacing which was determined through extensive research and trial/error.
* Adding support for the 2.2" LCD PiTFT HAT via device tree overlay.
* Correctly writing to the LCD framebuffer.
* Extracting PPM file data and mapping it to the LCD screen. 

## Lessons Learned
* If you can't find a suitable tool for the task you need, write your own.
* Lesson 2