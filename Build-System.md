# Build System Guide

Understanding and customizing the CMake build system.

## Overview

RaiBoard uses:
- **CMake 3.13+** for build configuration
- **Ninja** as the build generator
- **Pico SDK 2.2.0** with ARM toolchain
- **C++20** standard for modern C++ features

## Directory Structure

```
CMakeLists.txt                 # Root build config
├── game/
│   └── CMakeLists.txt         # Framework library (pico_game)
├── drivers/
│   └── CMakeLists.txt         # Hardware drivers
├── lora/
│   └── CMakeLists.txt         # LoRa radio library
├── displaylib_16bit_PICO/
│   └── CMakeLists.txt         # Display library
└── examples/
    ├── game1/
    │   └── CMakeLists.txt     # Game1 executable
    ├── asteroids/
    │   └── CMakeLists.txt     # Asteroids example
    └── lora/
        └── CMakeLists.txt     # LoRa examples
```

## Build Process

### Step 1: Configure

```bash
cd build
cmake ..
```

CMake:
1. Finds Pico SDK
2. Sets compiler flags
3. Generates Ninja build files (`build.ninja`)
4. Configures cross-compilation for ARM

### Step 2: Build

```bash
ninja
```

Or build specific target:
```bash
ninja game1
ninja asteroids
ninja pico_game
```

### Step 3: Output

Creates:
```
build/
├── examples/game1/
│   ├── game1.elf         # Compiled executable
│   ├── game1.uf2         # Flashable format
│   ├── game1.dis         # Disassembly (for debugging)
│   └── game1.map         # Symbol map
├── game/
│   └── pico_game.a       # Static library
└── ... other targets
```

## CMakeLists.txt Structure

### Root Directory

```cmake
cmake_minimum_required(VERSION 3.13)
project(raiboard C CXX ASM)

# Include Pico SDK
include($ENV{PICO_SDK_PATH}/pico_sdk_init.cmake)

pico_sdk_init()

# Add subdirectories
add_subdirectory(game)
add_subdirectory(drivers)
add_subdirectory(lora)
add_subdirectory(displaylib_16bit_PICO)
add_subdirectory(examples)
```

### Library Target (game/CMakeLists.txt)

```cmake
# Create static library
add_library(pico_game STATIC
    Game.cpp
    GameObject.cpp
    Screen.cpp
    Sprite.cpp
    Joystick.cpp
    AudioChannel.cpp
    xpt2046.c
)

# Link dependencies
target_link_libraries(pico_game
    pico_stdlib
    hardware_spi
    hardware_adc
    hardware_pwm
)

# Add include directory
target_include_directories(pico_game
    PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)
```

### Executable Target (examples/game1/CMakeLists.txt)

```cmake
# Create executable
add_executable(game1 
    main.cpp
    xpt2046.c
)

# Link libraries
target_link_libraries(game1
    pico_stdlib
    hardware_spi
    hardware_pwm
    hardware_adc
    pico_lora_radio
    pico_game           # Framework library
    displaylib_16
)

# Include directories
target_include_directories(game1 PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${CMAKE_CURRENT_LIST_DIR}/../../game
    ${CMAKE_CURRENT_LIST_DIR}/../../displaylib_16bit_PICO/include
)

# Enable stdio output
pico_enable_stdio_usb(game1 1)

# Generate .uf2 file
pico_add_extra_outputs(game1)
```

## Common CMake Commands

### Add a new executable

```cmake
add_executable(myapp 
    main.cpp
    gamelogic.cpp
)
```

### Link a library

```cmake
target_link_libraries(myapp 
    pico_stdlib
    hardware_pwm
    pico_game           # Custom library
)
```

### Add include paths

```cmake
target_include_directories(myapp PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${CMAKE_CURRENT_LIST_DIR}/../../game
)
```

### Set compiler options

```cmake
target_compile_options(myapp PRIVATE
    -Wall -Wextra
    -O3              # Optimization level
)

target_compile_features(myapp PRIVATE 
    cxx_std_20       # C++20 standard
)
```

### Conditional compilation

```cmake
if(DEFINED ENV{DEBUG_BUILD})
    target_compile_definitions(myapp PRIVATE
        DEBUG=1
        VERBOSE_LOGGING=1
    )
endif()
```

## Environment Variables

Required:
```bash
export PICO_SDK_PATH=~/.pico-sdk/sdk/2.2.0
```

Optional:
```bash
export DEBUG_BUILD=1              # For debug symbols
export OPTIMIZE="-O2"             # Custom optimization
```

## Build Variants

### Release Build (Default)

Optimized for size and speed:
```cmake
set(CMAKE_BUILD_TYPE Release)
```

Flags:
- `-O3` - Full optimization
- `-DNDEBUG` - Disable assertions
- Smaller binary size (~230KB for Game1)

### Debug Build

For development and debugging:
```cmake
set(CMAKE_BUILD_TYPE Debug)
```

Flags:
- `-O0` - No optimization
- `-g` - Include debug symbols
- Larger binary size, easier to debug

Enable with:
```bash
cmake -DCMAKE_BUILD_TYPE=Debug ..
```

## Helpful Commands

### Full rebuild
```bash
rm -rf build
mkdir build
cd build
cmake ..
ninja
```

### Build specific target only
```bash
ninja game1              # Just game1
ninja pico_game          # Just framework
ninja all                # Everything
```

### Show build details
```bash
ninja -v                 # Verbose output
```

### Clean build artifacts
```bash
ninja -t clean           # Clean all
rm -f build/examples/game1/game1.*
```

### List all available targets
```bash
ninja -t targets
```

### Show compiler warnings
```bash
ninja game1 2>&1 | grep warning
```

## Troubleshooting

### "Cannot find Pico SDK"

```bash
# Set environment variable
export PICO_SDK_PATH=~/.pico-sdk/sdk/2.2.0

# Or pass to cmake
cmake -DPICO_SDK_PATH=~/.pico-sdk/sdk/2.2.0 ..
```

### "Undefined reference to..."

Missing library in `target_link_libraries`:
```cmake
target_link_libraries(myapp 
    pico_stdlib        # Try adding this
    hardware_pwm       # Or hardware library
)
```

### "No such file or directory"

Missing include path:
```cmake
target_include_directories(myapp PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}/../../game
)
```

### Too large binary

1. Check optimization: `-O3` in Release mode
2. Remove unused code with linker flags
3. Use `-ffunction-sections -fdata-sections -Wl,--gc-sections`

### Build very slow

1. Use `ninja -j4` to parallelize (4 = CPU cores)
2. Check for preprocessing bottlenecks
3. Consider incremential builds (`ninja` not `cmake ..`)

## Adding New Projects

To add a new game/tool:

1. **Create directory**:
   ```bash
   mkdir -p examples/mygame
   ```

2. **Add CMakeLists.txt**:
   ```cmake
   add_executable(mygame main.cpp)
   target_link_libraries(mygame pico_stdlib pico_game displaylib_16)
   target_include_directories(mygame PRIVATE
       ${CMAKE_CURRENT_LIST_DIR}/../../game
       ${CMAKE_CURRENT_LIST_DIR}/../../displaylib_16bit_PICO/include)
   pico_enable_stdio_usb(mygame 1)
   pico_add_extra_outputs(mygame)
   ```

3. **Add to examples/CMakeLists.txt**:
   ```cmake
   add_subdirectory(mygame)
   ```

4. **Create main.cpp** and game class

5. **Build**:
   ```bash
   cd build && cmake .. && ninja mygame
   ```

## Advanced Configuration

### Custom compilation flags

In `game/CMakeLists.txt`:
```cmake
target_compile_options(pico_game PRIVATE
    -Wall -Wextra
    -Weffc++           # C++ warnings
    -Wshadow           # Variable shadowing
)
```

### Link-time optimization

```cmake
target_compile_options(game1 PRIVATE
    -flto              # Enable LTO
)
target_link_options(game1 PRIVATE
    -flto
    -fuse-linker-plugin
)
```

### Custom linker script

```cmake
pico_set_linker_script(game1 ${CMAKE_CURRENT_SOURCE_DIR}/custom.ld)
```

### Add preprocessor definitions

```cmake
target_compile_definitions(game1 PRIVATE
    VERSION_STRING="1.0.0"
    GAME_WIDTH=240
    GAME_HEIGHT=320
)
```

## See Also

- [Home](Home.md)
- [Quick Start](QUICKSTART.md)
- [Game Framework](Game-Framework.md)
- CMake documentation: https://cmake.org/cmake/help/latest/
- Pico SDK documentation
