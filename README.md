# Temperature and light control system

A temperature and porch-light controller on a PIC18F43K22 microcontroller, written in Embedded C and simulated in Proteus.

## How it works

- **Temperature.** An LM35 sensor on `AN0` gives the room temperature (10 mV per °C). You set a target on a keypad, 25 °C by default. If the temperature drops more than 1 °C below the target, the controller switches on the heater (`RA1`). If it rises more than 1 °C above, it switches on the fan (`RA2`).
- **Porch light.** A light-dependent resistor (LDR) on `AN3` measures the surrounding light. When it gets dark, the controller switches on the porch lamp (`RD7`), and switches it off again in daylight.
- **Display and keypad.** A 16x2 LCD shows the target and the current temperature. Keypad presses arrive through external interrupts. `#` confirms a new target and `*` clears the input.

## Files

| File | What it is |
|---|---|
| `main.c` | Control loop: temperature and light checks, keypad handling and display |
| `adc.c`, `adc.h` | Analog-to-digital converter setup and reading |
| `lcd.c`, `lcd.h` | LCD driver |
| `keypad.c`, `kpd.h` | Keypad scanning |
| `config.h` | Microcontroller configuration bits |
| `Temp & light control system.hex` | Compiled firmware |
| `TLCS Proteus Simulation.pdsprj` | Proteus simulation of the circuit |

## Running the simulation

1. Open `TLCS Proteus Simulation.pdsprj` in Proteus.
2. Point the PIC18F43K22 to `Temp & light control system.hex` if Proteus asks.
3. Start the simulation. Change the LM35 temperature and the LDR light level to watch the heater, fan and lamp switch, and type a new target on the keypad.

To rebuild the firmware, open the sources in MPLAB X with the XC8 compiler.

## Authors

- Wubshet Zeleke ([GitHub](https://github.com/wubeZ), [LinkedIn](https://www.linkedin.com/in/wubshet-zeleke))
- Tesfamichael Asfaw ([GitHub](https://github.com/tesfaymebre), [LinkedIn](https://www.linkedin.com/in/tesfamichael-asfaw))

## License

[MIT](LICENSE)
