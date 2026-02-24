# Game Framework Guide

Learn how to create your own games using the RaiBoard framework!

## Architecture Overview

The game framework uses an object-oriented design with:

- **Game**: Abstract base class with lifecycle management
- **GameObject**: Base class for all objects in the game (sprites, enemies, etc.)
- **Sprite**: Renderable 2D game object with bitmap graphics
- **Screen**: Display abstraction layer
- **Joystick**: Input handling with deadzone

## Game Lifecycle

Every game extends `Game` and implements these virtual methods:

```cpp
class MyGame : public Game {
public:
    MyGame(Screen& screen) : Game(screen) {}
    
    void onInit() override {
        // Called once at startup - initialize game state
        // Load assets, setup sprites, etc.
    }
    
    void onUpdate(float deltaTime) override {
        // Called every frame - update game logic
        // Handle input, physics, collisions, etc.
    }
    
    void onRender() override {
        // Called every frame - custom rendering before game objects
        // Draw UI, backgrounds, etc.
    }
    
    void onCollision(GameObject& objA, GameObject& objB) override {
        // Called when two objects collide
    }
    
    void onShutdown() override {
        // Called when game stops - cleanup resources
    }
};
```

## Creating a Simple Game

### 1. Create Your Game Class

**MyGame.hpp:**
```cpp
#include "Game.hpp"
#include "Sprite.hpp"
#include "Joystick.hpp"
#include "Vector.hpp"

class MyGame : public Game {
private:
    Joystick joystick;
    Sprite player;
    int score = 0;
    
public:
    MyGame(Screen& screen) 
        : Game(screen), 
          player(PLAYER_BITMAP, PLAYER_WIDTH, PLAYER_HEIGHT)
    {}
    
    void onInit() override {
        getScreen().display().fillScreen(getScreen().display().C_BLACK);
        player.setPosition(Vector2(110, 280));
    }
    
    void onUpdate(float deltaTime) override {
        // Get joystick input
        int16_t dx = 0, dy = 0;
        joystick.getDirection(dx, dy, 3.0f);
        
        Vector2 pos = player.getPosition();
        Vector2 newPos(pos.x + dx, pos.y + dy);
        
        // Clamp to screen
        newPos.x = std::max(0.0f, std::min(newPos.x, 240.0f - PLAYER_WIDTH));
        newPos.y = std::max(0.0f, std::min(newPos.y, 320.0f - PLAYER_HEIGHT));
        
        player.setPosition(newPos);
    }
    
    void onRender() override {
        auto& display = getScreen().display();
        
        // Draw UI
        display.setCursor(10, 10);
        display.setTextColor(display.C_WHITE);
        display.print("Score: ");
        display.println(score);
        
        // Draw player sprite
        player.render(display);
    }
    
    void onShutdown() override {
        // Cleanup if needed
    }
};
```

### 2. Create main.cpp

```cpp
#include "Screen.hpp"
#include "MyGame.hpp"

int main() {
    stdio_init_all();
    sleep_ms(1000);
    
    Screen screen;
    MyGame game(screen);
    game.run();
    
    return 0;
}
```

### 3. Update CMakeLists.txt

```cmake
project(mygame C CXX ASM)

add_executable(mygame 
    main.cpp
)

target_link_libraries(mygame
    pico_stdlib
    hardware_adc
    hardware_pwm
    hardware_spi
    pico_game
    displaylib_16
)

target_include_directories(mygame PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${CMAKE_CURRENT_LIST_DIR}/../../game
    ${CMAKE_CURRENT_LIST_DIR}/../../displaylib_16bit_PICO/include
)

pico_enable_stdio_usb(mygame 1)
pico_add_extra_outputs(mygame)
```

## Working with Sprites

### Creating Sprites

```cpp
// Create sprite from bitmap data
Sprite player(BITMAP_DATA, WIDTH, HEIGHT);

// Set initial position
player.setPosition(Vector2(100, 200));

// Get position
Vector2 pos = player.getPosition();
float x = pos.x, y = pos.y;
```

### Rendering Sprites

```cpp
ILI9341_TFT& display = getScreen().display();

// Render sprite with transparent color
player.render(display);

// Or with transparency
player.renderTransparent(display);
```

### Collision Detection

```cpp
// Check if two objects collide
if (player.collidesWith(enemy)) {
    // Handle collision
}
```

## Using Input (Joystick)

```cpp
private:
    Joystick joystick;
    
void onUpdate(float deltaTime) override {
    // Read analog values (-1.0 to 1.0)
    float xNorm = joystick.readXNormalized();
    float yNorm = joystick.readYNormalized();
    
    // Get discrete direction (-100 to 100)
    int16_t dx = 0, dy = 0;
    joystick.getDirection(dx, dy, 5.0f);  // 5 pixels per frame
    
    // Check button (active low)
    if (joystick.isButtonPressed()) {
        // Handle button press
    }
}
```

## Using Audio

```cpp
#include "AudioChannel.hpp"

private:
    AudioChannel audio{14};  // GPIO 14

void onInit() override {
    audio.init();
}

void onUpdate(float deltaTime) override {
    // Play sound effects
    audio.playCoin();      // Short coin sound
    audio.playHit();       // Impact sound
    audio.playJump();      // Jump sound
    audio.playVictory();   // Victory jingle
    
    // Or play custom tone
    audio.playTone(440, 250);  // A4 for 250ms
}
```

## Rendering Primitives

Use `getScreen().display()` to access raw drawing functions:

```cpp
auto& display = getScreen().display();

// Draw shapes
display.fillRect(x, y, width, height, color);
display.drawRect(x, y, width, height, color);
display.fillCircle(centerX, centerY, radius, color);
display.drawCircle(centerX, centerY, radius, color);
display.drawLine(x1, y1, x2, y2, color);

// Fill screen
display.fillScreen(display.C_BLACK);

// Text
display.setCursor(x, y);
display.setTextColor(color);
display.setTextSize(size);
display.print("Hello!");
display.println(value);
```

## Color Constants

Common colors available on `display`:
- `C_BLACK` - Black (0x0000)
- `C_WHITE` - White (0xFFFF)
- `C_RED` - Red (0xF800)
- `C_GREEN` - Green (0x07E0)
- `C_BLUE` - Blue (0x001F)
- `C_YELLOW` - Yellow (0xFFE0)
- `C_CYAN` - Cyan (0x07FF)
- `C_MAGENTA` - Magenta (0xF81F)

Or use 16-bit RGB: `(R << 11) | (G << 5) | B`

## Best Practices

1. **Minimize allocations**: Allocate game objects in `onInit()`, not every frame
2. **Use vectors**: Vector2 for positions, operations
3. **Handle screen boundaries**: Always clamp positions to 0-240 and 0-320
4. **Performance**: Profile with `getFrameCount()` to monitor FPS
5. **Deadzone handling**: Use joystick.getDirection() for discrete movement
6. **Memory**: Be careful with dynamic allocation - Pico has limited RAM

## Debugging

Enable USB serial output in CMakeLists.txt:
```cmake
pico_enable_stdio_usb(mygame 1)
```

Then in your game:
```cpp
void onUpdate(float deltaTime) override {
    printf("Score: %d, Frame: %u\n", score, getFrameCount());
}
```

View output with serial monitor at 115200 baud.

## Example Games

Check out these examples for inspiration:
- **game1** - Simple coin-catching game with falling objects
- **asteroids** - Classic Asteroids-style shooting game
- **touch_test** - Touch input testing utility

See [Examples](EXAMPLES.md) for more details.

## Performance Tips

1. **SPI Speed**: Increased to 62.5MHz for faster displays
2. **Frame Rate**: Game loop runs as fast as possible (~100+ FPS on Pico)
3. **Rendering**: Only redraw changed areas when possible
4. **Physics**: Use fixed timestep or deltaTime for consistent behavior

## Advanced Topics

- [Wireless gameplay with LoRa](LoRa.md)
- [Custom sprite animations](API-Reference.md#sprite)
- [Multi-sprite rendering optimization](Build-System.md)
