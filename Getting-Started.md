# **Getting Started**

## **Installation**
1. Install the [Arduino-Pico core](https://github.com/earlephilhower/arduino-pico) by Earle F. Philhower.
2. Download this library:
   - GitHub → Code → Download ZIP
   - In Arduino IDE: Sketch → Include Library → Add .ZIP Library
3. Install dependencies:
   - Adafruit GFX Library
   - Adafruit GrayOLED Library

## **Basic Example (SPI)**

```cpp
#include <PicoGFX_SSD1322.h>
#include <Adafruit_GFX.h>

PicoGFX_SSD1322 display(256, 64, &SPI, 9, 10, 8); // DC, RST, CS

void setup() {
  display.begin();
  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(15); // Full white (GS15)
  display.setCursor(20, 20);
  display.println("Hello Pico!");
  display.displayBlocking(); // Or use non-blocking display()
}

void loop() {}