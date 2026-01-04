# PicoGFX_SSD1322 Wiki

Welcome to the documentation wiki for **PicoGFX_SSD1322**, an optimized Arduino library for driving 256×64 grayscale OLED displays with the SSD1322 controller on Raspberry Pi Pico (RP2040) and Pico 2 (RP2350).

## Key Features
- 16-level grayscale (4 bits per pixel)
- Non-blocking DMA SPI transfers for smooth, high-frame-rate updates
- Double buffering to eliminate tearing
- Dirty rectangle optimization for efficient partial updates
- Completion callbacks for asynchronous operation
- Full Adafruit_GFX compatibility (text, shapes, bitmaps)
- Support for custom 4bpp grayscale bitmaps (PROGMEM or RAM)
- I2C support (blocking only)
- Companion tool: [4bitTrix](https://github.com/TheHappyGrey/4bitTrix) for easy bitmap conversion

This library is specifically tailored for the Earle F. Philhower Arduino-Pico core and requires at least 16KB SRAM.

## Quick Links
- [Getting Started](Getting-Started)
- [Wiring and Hardware](Hardware-Compatibility)
- [Advanced Usage](Advanced-Usage)
- [Bitmap Conversion](Bitmap-Conversion-Guide)
- [Examples](Examples-and-Tutorials)
- [FAQ / Troubleshooting](FAQ-Troubleshooting)