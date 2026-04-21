# VCNL4040_DS28E18

Arduino library to access the VCNL4040 proximity and ambient light sensor through the DS28E18 1-Wire ↔ I2C bridge. Adapts the VCNL4040 driver to run over a DS28E18 device (single or many on a OneWireBus) so you can place the sensor remotely on a simple 1-Wire network.

Overview
- Bridge: DS28E18 1-Wire to I2C bridge (requires a 1-Wire master such as Adafruit DS248x)
- Sensor: `VCNL4040` — proximity + ambient light sensor
- Modes: single DS28E18 device or multiple devices via `OneWireBus`

Highlights
- Use a remote VCNL4040 over a 1-Wire bus (simple wiring, long runs)
- Full feature access: proximity, ambient light, white channel, interrupts, LED drive
- Example sketches in `example/`

Requirements
- Arduino-compatible MCU
- Adafruit DS248x (or compatible) 1-Wire master
- DS28E18 1-Wire-to-I2C bridge
- VCNL4040 sensor

Installation

PlatformIO (recommended)

Add to `platformio.ini`:

```ini
lib_deps =
  https://github.com/tickietackie/VCNL4040_DS28E18.git
  https://github.com/DanielSart/DS28E18_DS2482_Library.git
  adafruit/Adafruit DS248x @ ^1.0.1
```

Arduino IDE

1. Download this repository as ZIP
2. Sketch → Include Library → Add .ZIP Library
3. Also install dependencies: `DS28E18_DS2482_Library` and `Adafruit DS248x`

Quick Start — Common Setup

Basic wiring (I2C master → DS2482 → 1-Wire → DS28E18 → I2C sensor):

```
MCU ──I2C──> DS2482 ──1-Wire──> DS28E18 ──I2C──> VCNL4040
```

Common initialization:

```cpp
#include <Wire.h>
#include <Adafruit_DS248x.h>
#include "DS28E18.h"

Adafruit_DS248x ds2482;
DS28E18 ds28e18(ds2482);

void setup_common() {
  Wire.begin();
  ds2482.begin(&Wire, 0x18);
  ds28e18.begin(true);
  ds28e18.skipROM();
  ds28e18.initializeGPIO();
  ds28e18.resetDeviceStatus();
}
```

VCNL4040 — Proximity & Ambient Light
------------------------------------

Features
- Proximity (0–65535), configurable integration time and resolution
- Ambient light (ALS) and white channel readings
- LED drive and duty cycle control, interrupt thresholds and persistence

Quick Start

```cpp
#include "VCNL4040_DS28E18.h"

VCNL4040_DS28E18 vcnl4040(ds28e18);

void setup() {
  setup_common();
  if (vcnl4040.begin()) {
    Serial.println("VCNL4040 Ready!");
    vcnl4040.powerOnAmbient();
  }
}

void loop() {
  Serial.print("Prox: ");
  Serial.print(vcnl4040.getProximity());
  Serial.print(" ALS: ");
  Serial.println(vcnl4040.getAmbient());
  delay(100);
}
```

API (selected)
- `begin()` — Initialize and configure defaults
- `isConnected()` / `getID()` — Device presence and ID (0x0186)
- `getProximity()` / `powerOnProximity()` / `setProxIntegrationTime()`
- `getAmbient()` / `powerOnAmbient()` / `setAmbientIntegrationTime()`
- `getWhite()` / `enableWhiteChannel()`

See `src/VCNL4040_DS28E18.h` for the complete API.

Examples
- Full example: [example/VCNL4040_DS28E18_Example/](example/VCNL4040_DS28E18_Example)
- Simple example: [example/VCNL4040_DS28E18_Simple_Example/](example/VCNL4040_DS28E18_Simple_Example)

Contributing
- Bug reports, improvements and pull requests are welcome. Please follow repository contribution guidelines.

License
- MIT
