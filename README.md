# STM32 Environmental Desk Dashboard

An interactive, rock-solid smart-desk dashboard built on an **STM32F103C8T6 (Blue Pill)**. This project tracks real-time environmental conditions and displays them cleanly on an SSD1306 OLED screen without electrical cross-talk or hardware instability.

## Features

- **Temperature & Humidity**: Monitored via a DHT11 sensor with a non-blocking 2-second update cycle and custom microsecond delay timing.
- **Ambient Light Tracking**: Measured via an LDR (Light Dependent Resistor) circuit mapped to a real-time percentage scale.
- **Presence Detection**: Tracked via an IR sensor showing active motion/presence status on-screen.
- **Visual Interface**: SSD1306 128x64 OLED display communicating over I2C.

## Hardware Pinout & Assembly Guide

Keep this section handy so you can easily wire everything back up if you ever need to rebuild it!

| Component              | Component Pin | STM32 Blue Pill Pin | Notes                                     |
|------------------------|---------------|---------------------|-------------------------------------------|
| **SSD1306 OLED Display** | VCC           | 3.3V                | Power                                     |
|                        | GND           | GND                 | Ground                                    |
|                        | SCL           | PB6                 | I2C1 Clock                                |
| **LDR Light Sensor Circuit** | Analog Out   | PA0 (ADC1_IN0)      | Connected via voltage divider with fixed resistor |
| **IR Sensor**          | Digital Out   | PA4                 | Configured as standard digital (Active Low) |
| **DHT11 Sensor**       | Data Pin      | PA5                 | Configured as open‑drain with pulluup resistor |
|                        | VCC           | 5V or 3.3V          | Power (match specific DHT11 specs)        |
|                        | GND           | GND                 | Ground                                    |

## Software & Dependencies

- **IDE / Toolchain**: STM32CubeIDE with STM32CubeMX for configuration.
- **Peripherals Used**:
  - **ADC1** (Single‑channel regular conversion for LDR)
  - **I2C1** (OLED communication at 100 kHz)
  - **TIM2** (Configured with a prescaler for precise microsecond delays required by the DHT11 protocol)
- **Libraries**: Independent SSD1306 OLED driver library.

## Getting Started

1. Clone this repository.
2. Open the project in STM32CubeIDE.
3. Configure the peripherals according to the pinout table above.
4. Build and flash the firmware to your STM32F103C8T6 board.
5. Power the board and observe the OLED display for real‑time environmental data.

## License

This project is open source and available under the [MIT License](LICENSE).