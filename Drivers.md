# Hardware Drivers

Comprehensive guide to all available hardware drivers and interfaces.

## Display (ILI9341 TFT)

**240x320 16-bit color SPI display**

### Initialization

```cpp
#include "Screen.hpp"

Screen screen;  // Automatically initializes display
auto& display = screen.display();
```

### Drawing Operations

```cpp
// Fill operations
display.fillScreen(color);
display.fillRect(x, y, width, height, color);
display.fillCircle(centerX, centerY, radius, color);

// Outline operations
display.drawRect(x, y, width, height, color);
display.drawCircle(centerX, centerY, radius, color);
display.drawLine(x1, y1, x2, y2, color);
display.drawPixel(x, y, color);

// Text operations
display.setCursor(x, y);
display.setTextColor(color);
display.setTextSize(size);
display.print("Text");
display.println(123);

// Bitmap operations
display.drawBitmap(x, y, bitmap, width, height, color);
display.drawRGBBitmap(x, y, bitmap, width, height);
```

### Colors

16-bit RGB565 format:
```cpp
// Common colors
uint16_t BLACK = 0x0000;
uint16_t WHITE = 0xFFFF;
uint16_t RED = 0xF800;
uint16_t GREEN = 0x07E0;
uint16_t BLUE = 0x001F;
uint16_t YELLOW = 0xFFE0;
uint16_t CYAN = 0x07FF;
uint16_t MAGENTA = 0xF81F;

// Custom color: (R5 << 11) | (G6 << 5) | B5
uint16_t myColor = (31 << 11) | (63 << 5) | 31;  // White
```

### SPI Configuration

Currently configured at:
- **Speed**: 62.5 MHz (fast enough for smooth animations)
- **GPIO 16-21**: SPI0 pins
- **Interface**: 4-wire SPI + command/data control

To modify: Edit `game/Screen.cpp`

## Joystick (Analog Input)

**Analog joystick with button**

### Hardware Pins

- **VRX**: GPIO 26 (ADC0)
- **VRY**: GPIO 27 (ADC1)
- **SW**: GPIO 28 (digital, active-low)

### Usage

```cpp
#include "Joystick.hpp"

Joystick joystick;

// Continuous analog reading (-1.0 to 1.0)
float xNorm = joystick.readXNormalized();
float yNorm = joystick.readYNormalized();

// Discrete direction (-100 to 100) with deadzone
int16_t dx = 0, dy = 0;
joystick.getDirection(dx, dy, 5.0f);  // 5 pixels/frame sensitivity

// Button check (returns true if pressed)
if (joystick.isButtonPressed()) {
    // Handle button
}
```

### Calibration

See `examples/game1/touch_calibration.uf2` for calibration utilities. Joystick has built-in deadzone handling to ignore drift.

## Audio (PWM Tone Generation)

**Hardware PWM on GPIO 14**

### Usage

```cpp
#include "AudioChannel.hpp"

AudioChannel audio(14);  // GPIO 14
audio.init();

// Play predefined sounds
audio.playCoin();      // Short beep
audio.playHit();       // Impact sound
audio.playJump();      // Jump sound
audio.playVictory();   // Victory jingle

// Play custom tone
audio.playTone(440, 250);  // 440 Hz (A4) for 250 ms

// Use Note enum
audio.playTone(NOTE_C4, 100);  // Play C4 for 100ms
```

### Available Notes

```cpp
// Enum: NOTE_C3, NOTE_CS3, NOTE_D3, NOTE_DS3, ... NOTE_B6
// Range: C3 (131 Hz) to B6 (1976 Hz)

// Semi-tone: each 1.06x frequency
audio.playTone(NOTE_A4, 250);  // A4 = 440 Hz
```

### Specifications

- **Range**: 131 Hz - 1976 Hz (C3 to B6)
- **Duration**: Configurable per tone
- **Hardware**: PWM slice 7 on GPIO 14

## SPI Bus (Shared)

Multiple devices share SPI0:
- **Display (ILI9341)**: SPI0 at 62.5 MHz
- **Touch Screen (XPT2046)**: SPI0 (note: currently non-functional)

### Pins

- **MOSI**: GPIO 19
- **MISO**: GPIO 16
- **CLK**: GPIO 18
- **Display CS**: GPIO 17
- **Touch CS**: GPIO 20

Note: Touch input did not work reliably and was superseded by joystick input.

## ADC (Analog-to-Digital Conversion)

**Built into joystick driver**

### Channels

- **ADC0 (GPIO 26)**: Joystick X
- **ADC1 (GPIO 27)**: Joystick Y

### Reference

- **Range**: 0-4095 (12-bit)
- **Reference**: 3.3V
- **Conversion time**: ~2 µs

Joystick driver handles calibration and normalization automatically.

## PWM (Pulse Width Modulation)

**Used for audio output and future LED control**

### Current Usage

- **Slice 7, GPIO 14**: Audio output

### Future Expansion

Can use other slices for:
- LED brightness control
- Motor speed control
- Servo control

## GPIO Assignments

Summary of all GPIO usage:

```
GPIO  2  - LoRa ANT (if applicable)
GPIO  3  - LoRa BUSY
GPIO  4  - LoRa MISO (SPI1)
GPIO  5  - LoRa NSS
GPIO  6  - LoRa CLK (SPI1)
GPIO  7  - LoRa MOSI (SPI1)
GPIO 14  - Audio (PWM)
GPIO 15  - LoRa DIO1
GPIO 16  - Display MISO (SPI0)
GPIO 17  - Display CS
GPIO 18  - Display CLK (SPI0)
GPIO 19  - Display MOSI (SPI0)
GPIO 20  - Touch CS
GPIO 21  - Display DC/RS
GPIO 26  - Joystick VRX (ADC0)
GPIO 27  - Joystick VRY (ADC1)
GPIO 28  - Joystick SW (Button)
```

## Unsupported / Disabled

### Touch Screen (XPT2046)

The touch screen driver is included but **not functional** on current hardware:
- Returns cached values instead of actual touch position
- Root cause: Hardware-level issue with XPT2046 controller
- Workaround: Joystick provides alternative input method

Touch driver files preserved in framework for reference:
- `game/xpt2046.c/h`
- `examples/game1/touch_test.cpp`

## Adding New Hardware

To add a new hardware driver:

1. **Create C/C++ wrapper** in `drivers/cpp_wrappers/`
2. **Update CMakeLists.txt** to build and link the driver
3. **Add to game/CMakeLists.txt** if reusable across games
4. **Document in this file**

Example pattern:
```cpp
// MyDriver.hpp
class MyDriver {
public:
    MyDriver(uint8_t pin);
    void init();
    void update();
    // ...
private:
    uint8_t pin;
};
```

## Troubleshooting

### Display not showing

1. Check voltage levels (3.3V)
2. Verify SPI pins (16-21): CLK, MOSI, MISO, CS, DC
3. Test with `touch_calibration.uf2`
4. Check display contrast/backlight

### Joystick drifting

Deadzone handles minor drift automatically. If severe:
1. Check voltage on ADC pins (1.5-1.8V idle)
2. Recalibrate if supported
3. Check for loose connections

### Audio not working

1. Verify GPIO 14 connection to speaker/buzzer
2. Check for inverted polarity (should have capacitor in series)
3. Test with `buzzer_test.uf2`
4. Ensure `hardware_pwm` linked in CMakeLists.txt

### LoRa not connecting

See [LoRa.md](LoRa.md) Troubleshooting section

## See Also

- [Game Framework Guide](Game-Framework.md)
- [API Reference](API-Reference.md)
- [Build System](Build-System.md)
