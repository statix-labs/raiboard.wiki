# LoRa Communication Guide

Learn to use the SX126x LoRa radio for long-range wireless communication!

## Overview

RaiBoard includes a fully integrated **SX126x LoRa radio** (915MHz) with:
- **Range**: Up to several kilometers in open space
- **Low Power**: Ideal for IoT applications
- **Mesh Capable**: Can relay messages between devices
- **Point-to-Point**: Direct device-to-device communication

## Hardware Setup

**SX126x Radio Pinout** (on Pico):
- **MOSI**: GPIO 7 (SPI1)
- **MISO**: GPIO 4 (SPI1)
- **CLK**: GPIO 6 (SPI1)
- **NSS**: GPIO 5 (Chip Select)
- **RESET**: GPIO 14 (Active Low)
- **DIO1**: GPIO 15 (Interrupt)
- **BUSY**: GPIO 3
- **ANT**: GPIO 2 (for antenna switching, if applicable)

## Library Structure

```
lora/
├── lib/LoRaMac-node/      # LoRaWAN MAC implementation
│   ├── src/radio/         # Low-level radio drivers
│   ├── src/boards/        # Board-specific configurations
│   └── src/system/        # System utilities
├── src/
│   ├── include/           # Public API headers
│   └── LoRaWrapper.cpp    # High-level C++ wrapper
└── examples/
    └── p2p_display/       # Point-to-point demo with display
```

## Basic Usage

### 1. Initialize Radio

```cpp
#include "LoRa.hpp"

int main() {
    stdio_init_all();
    
    // Initialize radio (frequency in Hz)
    LoRa lora(915000000);  // 915 MHz
    
    // Set transmit power (0-22 dBm)
    lora.setTxPower(20);
    
    // Optional: Set spreading factor (7-12, higher = longer range, slower)
    lora.setSpreadingFactor(10);
    
    // Optional: Set bandwidth
    lora.setBandwidth(125000);  // 125 kHz
    
    return 0;
}
```

### 2. Transmit Data

```cpp
// Send a simple message
const char* message = "Hello LoRa!";
lora.transmit((uint8_t*)message, strlen(message));

// Send binary data
uint8_t data[] = {0x01, 0x02, 0x03, 0x04};
lora.transmit(data, sizeof(data));
```

### 3. Receive Data

```cpp
// Check if data received
if (lora.available()) {
    uint8_t rxData[256];
    int rxLen = lora.read(rxData, sizeof(rxData));
    
    // Process received data
    printf("Received %d bytes\n", rxLen);
    for (int i = 0; i < rxLen; i++) {
        printf("%02X ", rxData[i]);
    }
    printf("\n");
}
```

## Example: Point-to-Point Communication

See `examples/lora/p2p_display/receiver.cpp` for a complete example:

```cpp
#include "Screen.hpp"
#include "LoRaWrapper.hpp"

int main() {
    stdio_init_all();
    Screen screen;
    LoRa lora(915000000);
    
    auto& display = screen.display();
    display.fillScreen(display.C_BLACK);
    
    uint32_t packetCount = 0;
    
    while (1) {
        if (lora.available()) {
            uint8_t rxData[256];
            int rxLen = lora.read(rxData, sizeof(rxData));
            
            packetCount++;
            
            // Display on screen
            display.fillScreen(display.C_BLACK);
            display.setCursor(10, 50);
            display.setTextColor(display.C_WHITE);
            display.print("Packets: ");
            display.println(packetCount);
            
            display.setCursor(10, 100);
            display.print("Length: ");
            display.println(rxLen);
            
            // Show first 16 bytes
            for (int i = 0; i < std::min(16, rxLen); i++) {
                display.print("0x");
                if (rxData[i] < 16) display.print("0");
                display.print(rxData[i], HEX);
                display.print(" ");
            }
        }
        
        sleep_ms(100);
    }
    
    return 0;
}
```

## LoRa Parameters

### Frequency

Supported frequencies depend on regulatory region:
- **North America**: 902-928 MHz (ISM band)
- **Europe**: 868 MHz
- **Asia**: 923 MHz
- Select: `LoRa lora(915000000)` for 915 MHz

### Spreading Factor (SF)

Higher SF = longer range, slower rate:
- **SF7**: 2.6 kbps (shortest range, fastest)
- **SF8**: 1.46 kbps
- **SF9**: 812 bps
- **SF10**: 488 bps
- **SF11**: 276 bps
- **SF12**: 153 bps (longest range, slowest)

```cpp
lora.setSpreadingFactor(10);  // Default: 10
```

### Bandwidth

Wider = faster, more power:
- `62500` Hz
- `125000` Hz (default)
- `250000` Hz

```cpp
lora.setBandwidth(125000);
```

### Transmit Power

0-22 dBm (higher = longer range, more power):

```cpp
lora.setTxPower(20);  // Maximum (~100mW)
```

## Advanced Features

### RSSI (Received Signal Strength)

```cpp
if (lora.available()) {
    int rssi = lora.readRSSI();  // RSSI in dBm
    int snr = lora.readSNR();    // Signal-to-Noise Ratio
    
    printf("RSSI: %d dBm, SNR: %d dB\n", rssi, snr);
}
```

### Message Format

LoRa works with raw binary data:
- **Packet size**: Up to 255 bytes
- **No framing**: Use your own protocol for packet boundaries
- **Timeout**: Receiving blocks by default

### Collision Avoidance

For multiple devices:
1. Use different spreading factors
2. Implement CSMA (Carrier Sense Multiple Access)
3. Add random backoff delays

```cpp
// Simple random backoff
sleep_ms(rand() % 1000);
lora.transmit(data, len);
```

## Example: Sensor Data

```cpp
// Transmit sensor reading
typedef struct {
    uint16_t temperature;  // 16-bit temperature
    uint16_t humidity;     // 16-bit humidity
} SensorData;

SensorData sensor = {2550, 6200};  // 25.50°C, 62.00%
lora.transmit((uint8_t*)&sensor, sizeof(sensor));

// Receive and parse
if (lora.available()) {
    SensorData rxSensor;
    lora.read((uint8_t*)&rxSensor, sizeof(rxSensor));
    
    float temp = rxSensor.temperature / 100.0f;
    float humidity = rxSensor.humidity / 100.0f;
    printf("Temp: %.2f°C, Humidity: %.2f%%\n", temp, humidity);
}
```

## Building LoRa Examples

```bash
cd build
ninja game1          # Build game with LoRa support
ninja p2p_receiver   # Build LoRa point-to-point example
```

## Troubleshooting

### No Reception

1. Check antenna connection
2. Verify frequency matches on both devices
3. Use same spreading factor and bandwidth
4. Ensure sufficient transmit power
5. Check GPIO pinouts

### Weak Signal

1. Increase spreading factor (SF10-SF12)
2. Increase transmit power to 20 dBm
3. Check antenna orientation
4. Reduce distance or add line-of-sight
5. Check for RF interference in area

### High Packet Loss

1. Lower spreading factor for faster rate
2. Reduce transmission rate (add delays)
3. Implement retransmission protocol
4. Add error correction (CRC, FEC)

## Power Consumption

Typical currents:
- **Sleep**: < 100 µA
- **RX**: ~50 mA
- **TX (20dBm)**: ~100 mA

For battery operation:
1. Use sleep mode between packets
2. Limit TX power if possible
3. Use highest practical spreading factor
4. Batch and compress data

## Integration with Games

Combine LoRa with games for multiplayer features:

```cpp
// In your game's onUpdate()
if (lora.available()) {
    uint8_t opcode;
    lora.read(&opcode, 1);
    
    switch(opcode) {
        case 0x01:  // Player position update
            {
                uint8_t data[4];
                lora.read(data, 4);
                // Update remote player position
            }
            break;
        case 0x02:  // Score update
            // Handle score update
            break;
    }
}

// Transmit local state periodically
if (getFrameCount() % 30 == 0) {  // Every 30 frames
    uint8_t packet[] = {0x01, playerX, playerY, playerScore};
    lora.transmit(packet, sizeof(packet));
}
```

## See Also

- [Home](Home.md)
- [Examples](EXAMPLES.md)
- [API Reference](API-Reference.md)
- SX126x Datasheet: Available in `lora/lib/` documentation
