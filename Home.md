# RaiBoard Project Documentation

Welcome to RaiBoard! This is a Raspberry Pi Pico-based gaming and IoT platform with support for:
- **Game Development**: Abstract game framework for creating 2D games
- **Wireless Communication**: LoRa radio (SX126x) for long-range IoT
- **Display**: ILI9341 240x320 TFT screen with SPI interface
- **User Input**: Analog joystick controller
- **Audio**: PWM-based sound synthesis

## What's New

This refactored version features:
- **Unified Game Framework** (`game/` directory) with abstract `Game` base class
- **Reusable Components**: Sprites, GameObjects, AudioChannel, Joystick
- **Clean Architecture**: Separation of framework from examples
- **LoRa Support**: Fully integrated wireless communication stack
- **Multiple Examples**: Game1 (coin-catching game), LoRa examples, calibration tools

## Quick Links

- [Quick Start Guide](QUICKSTART.md) - Get up and running in 5 minutes
- [Game Framework Guide](Game-Framework.md) - Create your own games
- [LoRa Communication](LoRa.md) - Wireless connectivity
- [Hardware Drivers](Drivers.md) - Available hardware interfaces
- [Examples](EXAMPLES.md) - Learn from existing projects
- [API Reference](API-Reference.md) - Complete API documentation
- [Build System](Build-System.md) - Understanding the CMake build

## Hardware

**Microcontroller**: Raspberry Pi Pico (RP2040, ARM Cortex-M0+)
**Display**: ILI9341 TFT (240x320, 16-bit color)
**Radio**: SX126x LoRa (915MHz or custom frequency)
**Input**: Analog joystick + button
**Audio**: PWM on GPIO 14

## Directory Structure

```
raiboard/
├── game/                    # Game framework (reusable components)
│   ├── Game.hpp/cpp        # Abstract game base class
│   ├── GameObject.hpp       # Base class for game objects
│   ├── Sprite.hpp/cpp      # 2D sprite rendering
│   ├── Screen.hpp/cpp      # Display abstraction
│   ├── Joystick.hpp/cpp    # Joystick input handler
│   ├── AudioChannel.hpp/cpp # Sound synthesis
│   └── Vector.hpp          # 2D vector math
├── examples/
│   ├── game1/              # Coin-catching game example
│   │   └── CoinGame.hpp    # Concrete game implementation
│   ├── asteroids/          # Asteroids game (advanced example)
│   └── lora/               # LoRa communication examples
├── drivers/                 # Hardware drivers
│   ├── c_drivers/          # C implementations
│   └── cpp_wrappers/       # C++ wrappers
├── lora/                    # LoRa radio library
│   ├── lib/                # LoRaMac-node source
│   └── src/                # LoRa wrapper implementation
└── displaylib_16bit_PICO/  # Display library
    ├── include/
    ├── library/
    └── src/
```

## Getting Started

1. **Setup**: Install Pico SDK 2.2.0 and required tools
2. **Build**: Run `ninja -C build` to compile
3. **Flash**: Use picotool to upload `.uf2` files
4. **Develop**: Create a new game by extending `Game` class (see Game-Framework.md)

## Build Configuration

Uses **CMake** with **Ninja** build system:
- **Release mode**: Optimized, smaller binaries
- **C++20 standard**: Modern C++ features
- **Static library**: `pico_game` contains reusable components

Compile with: `ninja -C build` from the workspace root

## Support & Troubleshooting

See the specific guide pages for:
- Hardware issues → [Drivers.md](Drivers.md)
- Build problems → [Build-System.md](Build-System.md)
- Game development questions → [Game-Framework.md](Game-Framework.md)
- LoRa connectivity → [LoRa.md](LoRa.md)
