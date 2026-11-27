Build options can be used to customize a build while avoiding the need to modify the source code. These options can be added to a new or existing target definition in the corresponding CMakeLists.txt file.


Common build options
--------------------

#### `IO_PA2`

PB4/PA2 pinout selection (STM32F051, STM32G071xB, GD32F350).

#### `IO_PA6`

PB4/PA6 pinout selection (STM32G071xN).

#### `IO_RXTX`

Enable two-wire communication via PA15:RX and PA2:TX when PA2 pinout is selected.


Bootloader build options
------------------------

#### `FAST_EXIT`

Force the bootloader to pass control to the firmware as soon as possible. The only way to enter bootloader mode is via a software reset (bootloader probe via CLI).


Firmware build options
----------------------

#### `<PARAM>=X`

Any default configuration value can be overriden using the corresponding uppercase option. For example, `ARM=0` is equivalent to `arm=0` (disable arming).

#### `ANALOG`

Enable direct analog mode. Startup music, arming and digital input including CLI are disabled.

#### `ANALOG_CHAN=X`

Override analog throttle ADC channel.

#### `DEAD_TIME=X`

Dead time (clock cycles) [0..1023].

#### `COMP_MAP=X`

Motor phase to comparator input pin mapping (123, 231, 312, 321, 213, 132).

#### `HALL_MAP=X`

Hall sensor pin mapping.

#### `SENS_MAP=X`

Telemetry sensor pin mapping.

#### `BEC_MAP=X`

BEC voltage control pin mapping.

#### `BEC_MIN=X`

BEC voltage control minimum value (0).

#### `BEC_MAX=X`

BEC voltage control maximum value (`BEC_MIN` + 3).

#### `LED_MAP=X`

Analog LED pin mapping.

#### `LED_INV`

Treat LED as active low. `LEDx_INV` can be used to invert individual pins.

#### `LED_WS2812`

Enable WS2812 RGB LED.

#### `LED_STAT`

Enable LED status indication.

#### `IO_AUX[=X]`

Enable auxiliary servo PWM channel. `X` selects pin mapping if available.

#### `TEMP_CHAN=X`

Override ESC temperature sensor ADC channel.

#### `TEMP_FUNC=X`

Override ESC temperature sensor function.

#### `TEMP_SENS=X`

Override motor temperature sensor function.

#### `VOLT_MUL=X`

Voltage sensor multiplier (1/10).

#### `CURR_MUL=X`

Current sensor multiplier (mA/mV).

#### `SERIAL_BR=X`

Override native serial protocol baud rate (460800).

#### `INVERTED_HIGH`

Enable inverted high gate logic.

#### `PWM_ENABLE`

Enable PWM/EN driver logic.

#### `FULL_DUTY`

Enable 100% duty cycle driver support.

#### `USE_HSE=X`

Use external crystal oscillator running at `X` Mhz (STM32G071, STM32G431).

#### `USE_XOR`

Use internal Hall XOR signal (STM32G431).

#### `USE_32PIN`

Use 32-pin package (STM32G071).

#### `USE_48PIN`

Use 48-pin package (STM32G431).

#### `USE_SPIN32`

Use STSPIN32 package (STSPIN32G4).
