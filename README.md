# Joystick OLED Calibration for ESP32-S3

Arduino sketch for calibrating a joystick with an SSD1306 128x64 OLED display on an ESP32-S3.

The sketch asks you to hold the joystick at `CENTER`, `UP`, `DOWN`, `LEFT`, and `RIGHT`, then uses those measured values to detect directions correctly even if the joystick is rotated, off-center, or wired differently than expected.

## Files

- `joystick_oled_calibration/joystick_oled_calibration.ino` - one-file Arduino sketch
- `joystick_oled_calibration/README.md` - detailed notes, pins, and upload steps

## Pins

| Part | Pin | ESP32-S3 GPIO |
| --- | --- | --- |
| OLED | SDA | GPIO 8 |
| OLED | SCL | GPIO 9 |
| OLED | VCC | 3.3V |
| OLED | GND | GND |
| Joystick | VRX | GPIO 1 |
| Joystick | VRY | GPIO 2 |
| Joystick | SW | GPIO 4 |
| Joystick | VCC | 3.3V |
| Joystick | GND | GND |

Power the joystick from **3.3V**, not 5V. ESP32-S3 analog pins are not 5V tolerant.

## Libraries

Install in Arduino IDE:

- Adafruit SSD1306
- Adafruit GFX Library

## Upload

Open:

```text
joystick_oled_calibration/joystick_oled_calibration.ino
```

Select your ESP32-S3 board, enable USB CDC on boot if needed, and upload.

