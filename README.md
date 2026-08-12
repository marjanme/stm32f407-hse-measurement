# STM32F407 HSE measurement

Bare-metal STM32F407VGT6 example that starts the external high-speed oscillator
(HSE), selects it as the system clock, and exposes the HSE signal through MCO1
for measurement with a logic analyzer or oscilloscope.

The project targets the STM32F407G-DISC1 board and configures registers directly
without STM32 HAL or CMSIS device headers.

## Operation

The firmware:

1. Enables the RCC HSE-ready interrupt and RCC IRQ in the NVIC.
2. Starts HSE and waits for `RCC_IRQHandler()` to report that it is stable.
3. Selects HSE as the system clock and waits for the switch to complete.
4. Selects HSE as the MCO1 source with a divide-by-4 prescaler.
5. Configures PA8 as AF0/MCO1.

On the STM32F407G-DISC1, the onboard HSE is 8 MHz. The expected PA8 output is
therefore 2 MHz after the divide-by-4 prescaler.

## Measurement

Connect the measurement instrument to:

```text
PA8  MCO1 output
GND  Instrument ground
```

Use a 3.3 V-compatible input. The firmware remains in an infinite loop after
configuration so MCO1 continues running.

## Build

Requirements:

- CMake 3.20 or newer
- Ninja
- GNU Arm Embedded Toolchain with `arm-none-eabi-gcc` on `PATH`

```sh
cmake --preset Debug
cmake --build --preset Debug
```

The ELF, HEX, and BIN outputs are generated in `build/Debug/`.

## Notes

- The program waits indefinitely if HSE does not become ready.
- The example is specific to the STM32F407 register map and interrupt numbers.
- The default reset clock is HSI; HSE is enabled explicitly before it is used.
