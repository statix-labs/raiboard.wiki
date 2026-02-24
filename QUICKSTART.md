# Quick Start Guide

Get RaiBoard running in 5 minutes!

## Prerequisites

- Raspberry Pi Pico board
- Pico SDK 2.2.0 installed
- arm-none-eabi toolchain
- CMake 3.13+ and Ninja
- VS Code (recommended)

## Step 1: Clone & Setup

```bash
# Clone the repository
git clone <repository-url>
cd raiboard

# Configure Python environment (if using poetry/venv)
python3 -m venv venv
source venv/bin/activate
```

## Step 2: Build

```bash
# Create build directory (if not exists)
mkdir -p build
cd build

# Configure with CMake
cmake ..

# Build with Ninja
ninja
```

Or use the VS Code task: **Ctrl+Shift+P** → "Run Task" → "Compile Project"

## Step 3: Flash Game

Connect your Pico in bootloader mode (hold BOOTSEL while plugging in):

```bash
# Option 1: Using picotool
picotool load build/examples/game1/game1.uf2 -fx

# Option 2: Drag .uf2 file to RPI-RP2 volume
cp build/examples/game1/game1.uf2 /media/RPI-RP2/
```

## Step 4: Test

Once flashed, the game should start on the display. Use the joystick to move the player left/right and catch falling coins.

**Controls:**
- **Joystick Left/Right**: Move player
- **Button (SW)**: Not used in Game1 (reserved for future)

## Play the Game

- **Objective**: Catch falling silver coins, avoid asteroids
- **Score**: Each coin caught = 1 point
- **Game Over**: Hit an asteroid or fall off bottom

## Next Steps

- **Create Your Own Game**: See [Game-Framework.md](Game-Framework.md)
- **Explore Examples**: Check `examples/` directory
- **Wireless**: Enable LoRa in [LoRa.md](LoRa.md)
- **Debug**: Use USB serial for printf output (115200 baud)

## Troubleshooting

**Build fails?**
- Ensure PICO_SDK_PATH is set: `export PICO_SDK_PATH=~/.pico-sdk/sdk/2.2.0`
- Clean build: `rm -rf build && mkdir build && cd build && cmake .. && ninja`

**Game doesn't display?**
- Check SPI connections (GPIO 16-21)
- Try calibration tool: `picotool load build/examples/game1/touch_calibration.uf2 -fx`

**Joystick not responding?**
- Verify GP26 (VRX), GP27 (VRY), GP28 (SW) connections
- Check ADC setup in `game/Joystick.cpp`

**Serial output not showing?**
- Enable USB serial: Check that `pico_enable_stdio_usb` is enabled in CMakeLists.txt
- Use any serial monitor at 115200 baud (e.g., `picocom /dev/ttyACM0`)

## Need More Help?

- [Game Framework Guide](Game-Framework.md) - Detailed game development
- [API Reference](API-Reference.md) - Complete function documentation
- [Build System](Build-System.md) - Advanced build configuration
- [Hardware Drivers](Drivers.md) - Driver documentation
