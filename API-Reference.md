# API Reference

Complete reference for all public APIs in the RaiBoard framework.

## Core Classes

### Game

**Location**: `game/Game.hpp`

Abstract base class for all games. Override virtual methods to implement game logic.

#### Constructor
```cpp
Game(Screen& screen);
```

#### Public Methods

```cpp
// Main game loop - call from main()
void run();

// Stop the game loop
void stop();

// Get running status
bool isRunning() const;

// Get total frames since start
uint32_t getFrameCount() const;

// Access display for rendering
Screen& getScreen();

// Render primitives
void renderSprite(uint16_t x, uint16_t y, uint16_t w, uint16_t h, uint16_t color);
void renderSpriteOutline(uint16_t x, uint16_t y, uint16_t w, uint16_t h, uint16_t color);
void renderCircle(uint16_t x, uint16_t y, uint16_t radius, uint16_t color);
void renderFilledCircle(uint16_t x, uint16_t y, uint16_t r, uint16_t color);
void renderLine(uint16_t x1, uint16_t y1, uint16_t x2, uint16_t y2, uint16_t color);
void renderBitmap(uint16_t x, uint16_t y, uint16_t w, uint16_t h, const uint16_t* data);
void renderBitmapTransparent(uint16_t x, uint16_t y, uint16_t w, uint16_t h,
                              const uint16_t* data, uint16_t transColor);

// Game object management
void addGameObject(std::unique_ptr<GameObject> obj);
GameObject* findGameObjectById(uint32_t id);
```

#### Virtual Methods (Override in subclass)

```cpp
// Called once at startup
virtual void onInit() {}

// Called every frame - main game logic
virtual void onUpdate(float deltaTime) {}

// Called every frame - custom rendering before game objects
virtual void onRender() {}

// Called during collision detection
virtual void onCollision(GameObject& a, GameObject& b) {}

// Called when game shuts down
virtual void onShutdown() {}
```

---

### GameObject

**Location**: `game/GameObject.hpp`

Base class for all game objects (sprites, enemies, projectiles, etc.)

#### Constructor
```cpp
GameObject(const Vector2& pos = Vector2(0, 0), uint32_t id = 0);
```

#### Public Methods

```cpp
// Position management
Vector2 getPosition() const;
void setPosition(const Vector2& pos);

// Velocity for physics-based movement
Vector2 getVelocity() const;
void setVelocity(const Vector2& vel);

// ID for object tracking/lookup
uint32_t getId() const;

// Active state
bool isActive() const;
void setActive(bool active);

// Collision detection
bool collidesWith(const GameObject& other) const;
Rect2D getBounds() const;

// Dimensions
uint16_t getWidth() const;
uint16_t getHeight() const;

// Rendering
virtual void render(ILI9341_TFT& display);

// Frame update
virtual void update(float deltaTime);
```

---

### Sprite : public GameObject

**Location**: `game/Sprite.hpp`

Renderable 2D sprite with bitmap graphics.

#### Constructor
```cpp
Sprite(const uint8_t* bitmap, uint16_t width, uint16_t height,
       const Vector2& pos = Vector2(0, 0),
       uint16_t transparentColor = 0x0000);
```

#### Public Methods

```cpp
// Bitmap management
void setBitmap(const uint8_t* bitmap);

// Rendering
void render(ILI9341_TFT& display) override;
void renderTransparent(ILI9341_TFT& display);

// Dimensions
uint16_t getWidth() const;
uint16_t getHeight() const;
```

---

### Screen

**Location**: `game/Screen.hpp`

Display abstraction for ILI9341 TFT.

#### Constructor
```cpp
Screen();  // Auto-initializes display
```

#### Public Methods

```cpp
// Get raw display object
ILI9341_TFT& display();

// Touch input (note: non-functional)
bool isTouchPressed() const;
uint16_t getTouchX() const;
uint16_t getTouchY() const;
```

#### Display Drawing API

```cpp
// Fill operations
void fillScreen(uint16_t color);
void fillRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color);
void fillCircle(int16_t x, int16_t y, int16_t r, uint16_t color);

// Outline operations
void drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color);
void drawCircle(int16_t x, int16_t y, int16_t r, uint16_t color);
void drawLine(int16_t x0, int16_t y0, int16_t x1, int16_t y1, uint16_t color);
void drawPixel(int16_t x, int16_t y, uint16_t color);

// Text operations
void setCursor(int16_t x, int16_t y);
void setTextColor(uint16_t c);
void setTextSize(uint8_t s);
void print(const char* text);
void println(int value);
void print(int value);

// Bitmap operations
void drawBitmap(int16_t x, int16_t y, const uint8_t* bitmap,
                int16_t w, int16_t h, uint16_t color);
void drawRGBBitmap(int16_t x, int16_t y, const uint16_t* bitmap,
                   int16_t w, int16_t h);
void drawRGBBitmapTransparent(int16_t x, int16_t y, const uint16_t* bitmap,
                               int16_t w, int16_t h, uint16_t transparentColor);
```

#### Color Constants

```cpp
// Predefined colors (16-bit RGB565)
uint16_t C_BLACK;      // 0x0000
uint16_t C_WHITE;      // 0xFFFF
uint16_t C_RED;        // 0xF800
uint16_t C_GREEN;      // 0x07E0
uint16_t C_BLUE;       // 0x001F
uint16_t C_YELLOW;     // 0xFFE0
uint16_t C_CYAN;       // 0x07FF
uint16_t C_MAGENTA;    // 0xF81F
uint16_t C_ORANGE;     // Custom RGB
uint16_t C_GRAY;       // Custom RGB
```

---

### Joystick

**Location**: `game/Joystick.hpp`

Analog joystick input with calibration and deadzone.

#### Constructor
```cpp
Joystick();
```

#### Public Methods

```cpp
// Raw analog reading (0.0 - 1.0)
float readXNormalized();
float readYNormalized();

// Discrete direction with deadzone (-100 to 100)
// sensitivity: pixels per frame (e.g., 5.0f)
void getDirection(int16_t& dx, int16_t& dy, float sensitivity);

// Button state (active low)
bool isButtonPressed();
```

#### Hardware

- **VRX**: GPIO 26 (ADC0)
- **VRY**: GPIO 27 (ADC1)  
- **SW**: GPIO 28 (button, active-low)

---

### AudioChannel

**Location**: `game/AudioChannel.hpp`

PWM-based sound synthesis on GPIO 14.

#### Constructor
```cpp
AudioChannel(uint8_t pin = 14);  // GPIO pin for audio output
```

#### Public Methods

```cpp
// Initialize
void init();

// Predefined sounds
void playCoin();
void playHit();
void playJump();
void playVictory();

// Custom tone
void playTone(uint16_t frequency, uint16_t durationMs);

// Note-based playback
void playTone(AudioChannel::Note note, uint16_t durationMs);
```

#### Notes Enum

```cpp
// Available notes (semitone steps)
NOTE_C3, NOTE_CS3, NOTE_D3, NOTE_DS3, NOTE_E3, ... NOTE_B6

// Range: C3 (131 Hz) to B6 (1976 Hz)
// Usage: audio.playTone(NOTE_A4, 250);
```

---

### Vector2

**Location**: `game/Vector.hpp`

2D vector for positions, velocities, and directions.

#### Constructor
```cpp
Vector2();           // (0, 0)
Vector2(float x, float y);
Vector2(const Vector2& other);
```

#### Public Members
```cpp
float x, y;
```

#### Operators

```cpp
Vector2 operator+(const Vector2& other) const;  // Addition
Vector2 operator-(const Vector2& other) const;  // Subtraction
Vector2 operator*(float scalar) const;          // Scale
Vector2 operator/(float scalar) const;          // Divide

Vector2& operator+=(const Vector2& other);
Vector2& operator-=(const Vector2& other);
Vector2& operator*=(float scalar);

bool operator==(const Vector2& other) const;
bool operator!=(const Vector2& other) const;
```

#### Methods

```cpp
float magnitude() const;           // Length
float magnitudeSquared() const;    // Length² (faster)
float dot(const Vector2& other) const;
Vector2 normalize() const;
Vector2 lerp(const Vector2& to, float t) const;
float distance(const Vector2& other) const;
```

---

## Utility Classes

### Rect2D

```cpp
struct Rect2D {
    float x, y;
    float width, height;
    
    bool overlaps(const Rect2D& other) const;
    bool contains(const Vector2& point) const;
    Rect2D intersect(const Rect2D& other) const;
};
```

---

## Type Definitions

```cpp
// Integer position types
typedef int16_t pixel_coord;
typedef uint16_t color16;

// Sprite bitmap data (uint8_t or uint16_t depending on format)
typedef const uint8_t* bitmap_mono;
typedef const uint16_t* bitmap_rgb565;

// Callback for collision
typedef void (*CollisionCallback)(GameObject&, GameObject&);

// Time in milliseconds
typedef uint32_t time_ms;
```

---

## Constants

### Screen Dimensions
```cpp
#define SCREEN_WIDTH 240
#define SCREEN_HEIGHT 320
```

### GPIO Pins
```cpp
#define JOYSTICK_VRX 26
#define JOYSTICK_VRY 27
#define JOYSTICK_SW 28
#define AUDIO_PIN 14
```

### ADC
```cpp
#define ADC_JOYSTICK_X_CHANNEL 0  // GPIO 26
#define ADC_JOYSTICK_Y_CHANNEL 1  // GPIO 27
```

---

## Memory Notes

- **Stack limit**: ~4KB (careful with large local arrays)
- **Heap**: ~130KB available for allocations
- **Flash**: 2MB for program code and data

Store large bitmaps in program memory:
```cpp
const uint8_t PLAYER_SPRITE[] = {
    // Bitmap data...
};
```

---

## See Also

- [Game Framework](Game-Framework.md)
- [Hardware Drivers](Drivers.md)
- [Examples](EXAMPLES.md)
- [Build System](Build-System.md)
