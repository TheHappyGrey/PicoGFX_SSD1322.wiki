# Hardware Compatibility

## Supported Displays
- Common 256×64 SSD1322 modules (2.7"–3.12" diagonal)
- SPI interface recommended for best performance

## Wiring (SPI to Raspberry Pi Pico)

Typical pinout for most modules:

| OLED Pin | Pico Pin        | Notes                 |
|----------|-----------------|-----------------------|
| VCC      | 3.3V            |                       |
| GND      | GND             |                       |
| SCK      | GP10 (SPI0 SCK) | Or any SPI pin        |
| SDA/MOSI | GP11 (SPI0 TX)  |                       |
| CS       | GP9             |                       |
| DC       | GP8             |                       |
| RST      | GP10            | Optional, or -1       |

(Note: The third result is for a similar SSD1306—adapt as needed.)

## I2C Wiring
Use standard Wire pins (GP4 SDA, GP5 SCL) and address 0x3D.