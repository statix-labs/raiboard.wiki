# Examples & Reference Projects

Learn from working examples and test utilities.

## Game Examples

### Game1: Coin Catcher (Beginner)

**Location**: `examples/game1/`

**Objective**: Catch falling silver coins, avoid asteroids

**Features**:
- Basic game loop using Game framework
- Joystick input handling
- Collision detection
- Sound effects
- Score tracking
- Sprite rendering

**What to learn**:
- How to extend Game class
- Implementing onInit/onUpdate/onRender
- Joystick input
- Audio triggers
- Simple physics (gravity)

**Build & Run**:
```bash
ninja game1
picotool load build/examples/game1/game1.uf2 -fx
```

**Code Walkthrough**:

The game splits gameplay into three phases:

1. **Input Handling** (`handleInput()`):
   - Reads joystick position with deadzone
   - Clamps player sprite to screen edges
   - Updates player position

2. **Game Logic** (`handleCollisions()`):
   - Updates falling object physics
   - Detects collisions with player
   - Triggers sound effects on collision
   - Removes off-screen objects

3. **Spawning** (`spawnCoins()` / `spawnAsteroids()`):
   - Spawns objects at intervals
   - Uses frame counter for pseudo-random positioning
   - Cycles through available object slots

**Key Files**:
- `examples/game1/CoinGame.hpp` - Full game implementation
- `examples/game1/main.cpp` - Entry point
- `examples/game1/assets.hpp` - Sprite bitmap data
- `examples/game1/include/ILI9341defines.h` - Display constants

---

### Asteroids: Classic Arcade (Intermediate)

**Location**: `examples/asteroids/`

**Objective**: Classic Asteroids-style shooting game

**Features**:
- Player rotation with joystick
- Bullet firing mechanism
- Asteroid spawning and splitting
- Shooting physics
- High score tracking
- Game states (intro, playing, game-over)

**What to learn**:
- More complex game states
- Vector-based movement
- Projectile systems
- Enemy spawn waves
- Score/lives management

**Status**: Reference implementation available

**Time to implement**: ~1-2 hours from Game1 template

---

## Utility Tools

### Touch Calibration & Testing

**Location**: `examples/game1/touch_calibration.uf2`

**Purpose**: Test and calibrate touch screen (note: hardware non-functional)

**Features**:
- Reports touch coordinates
- Verifies SPI communication
- Useful for hardware diagnostics

**Run**:
```bash
ninja touch_calibration
picotool load build/examples/game1/touch_calibration.uf2 -fx
```

### Touch Input Test

**Location**: `examples/game1/touch_test.uf2`

**Purpose**: Real-time touch input visualization

**Features**:
- Draws crosshair at touch position
- Shows pressure value
- Tests detection responsiveness

**Note**: Non-functional due to XPT2046 hardware issue

### Audio Test

**Location**: `examples/game1/buzzer_test.uf2`

**Purpose**: Test sound system and play various tones

**Features**:
- Plays all predefined sound effects
- Tests custom tone generation
- Verifies PWM/audio GPIO

**Run**:
```bash
ninja buzzer_test
picotool load build/examples/game1/buzzer_test.uf2 -fx
```

**Output**: Sequence of beeps and tones on speaker

---

## LoRa Communication Examples

### Point-to-Point Receiver

**Location**: `examples/lora/p2p_display/`

**Purpose**: Receive and display LoRa radio packets

**Features**:
- Initializes SX126x radio
- Receives variable-length packets
- Displays received data on TFT screen
- Shows packet count and statistics

**Hardware Setup**:
- Two Pico boards with LoRa modules
- Both running compatible firmware
- Same frequency and spreading factor

**Run**:
1. Flash on receiver board
2. Flash transmitter on sender board
3. View received messages on display

**See**: [LoRa.md](LoRa.md) for detailed LoRa explanation

---

## Creating Your Own Game

Use **Game1** as a template:

1. **Copy** `examples/game1/` to `examples/mygame/`
2. **Rename** in `CMakeLists.txt`
3. **Edit** `CoinGame.hpp` → `MyGame.hpp`
4. **Implement** your game logic
5. **Build**: `ninja mygame`

Complete walkthrough: [Game Framework Guide](Game-Framework.md)

---

## Example Project Structure

When creating a new example game, follow this structure:

```
examples/mygame/
├── CMakeLists.txt          # Project config
├── main.cpp                # Entry point
├── MyGame.hpp              # Game class (inherits Game)
├── assets.hpp              # Sprite/bitmap data
└── include/
    └── constants.h         # Game constants
```

**Minimal main.cpp**:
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

---

## Learning Path

For beginners:

1. **Start**: Review Game1 code
   - Understand Game lifecycle
   - Learn Sprite/Screen APIs
   - See input handling pattern

2. **Expand**: Game1 modifications
   - Change spawn rates
   - Add new object types
   - Modify rendering/colors

3. **Create**: Your first game
   - Use Game1 as template
   - Implement simple mechanic
   - Build and test

4. **Advanced**: Asteroids example
   - State machines
   - Complex collision
   - Score/waves
   - Audio integration

5. **Wireless**: LoRa features
   - Add multiplayer elements
   - Network play
   - Sensor data visualization

---

## Tips & Tricks

### Optimizing Performance

```cpp
// Bad: Rendering every pixel every frame
for (int x = 0; x < 240; x++) {
    for (int y = 0; y < 320; y++) {
        display.drawPixel(x, y, color);
    }
}

// Good: Fill rectangles
display.fillRect(x, y, w, h, color);
```

### Sound Feedback

Add audio cues for:
- User actions (jump, shoot)
- Collectibles (coins, power-ups)
- Danger (collision, lose)
- Victory states

```cpp
void onCollision(GameObject& a, GameObject& b) {
    audio.playHit();
}
```

### Sprite Animation

Simple animation by changing bitmap:
```cpp
if (frame % 10 == 0) {
    player.setBitmap(PLAYER_WALK[frameIndex++]);
}
```

### Debug Output

Enable printf via USB serial:
```cpp
printf("Debug: score=%d, x=%.1f\n", score, pos.x);
```

View at 115200 baud in terminal:
```bash
picocom /dev/ttyACM0
```

---

## Common Issues & Solutions

### Game runs too fast/slow

Game loop speed depends on:
- Display update speed (SPI 62.5MHz)
- Physics calculations
- Number of sprites

**Solution**: Use `deltaTime` for frame-rate independent movement:
```cpp
void onUpdate(float deltaTime) {
    position += velocity * deltaTime;
}
```

### Flicker visible

Caused by clearing screen every frame.

**Solutions**:
1. Increase SPI speed (already at 62.5MHz)
2. Only redraw changed areas
3. Implement double-buffering (advanced)

### Objects disappearing

Check:
1. Drawing order (render in correct sequence)
2. Color matching screen background
3. Collision detection removing unintended objects
4. Screen bounds (0-240, 0-320)

### Memory issues

Pico has 264KB RAM - be careful with:
1. Large bitmaps (store in program memory with `const`)
2. Dynamic allocation in loops
3. Deep function call stacks

---

## See Also

- [Home](Home.md)
- [Game Framework](Game-Framework.md)
- [LoRa Guide](LoRa.md)
- [API Reference](API-Reference.md)
- [Build System](Build-System.md)
