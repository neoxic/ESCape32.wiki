Typical pinouts
---------------

Variations are possible depending on configuration, e.g. custom gate-to-feedback mapping, analog LEDs, no voltage/current sense, etc.


#### STM32F051, AT32F421, GD32E230, GD32F350

| Pin  | I/O | Description        |
|------|-----|--------------------|
| PA2  | I/O | Signal line        |
| PA15 | IN  | AUX input (*)      |
| PB6  | I/O | Telemetry          |
| PB7  | OUT | WS2812 LED         |
| PA8  | OUT | High gate A        |
| PA9  | OUT | High gate B        |
| PA10 | OUT | High gate C        |
| PA7  | OUT | Low gate A         |
| PB0  | OUT | Low gate B         |
| PB1  | OUT | Low gate C         |
| PA0  | AIN | Feedback A         |
| PA4  | AIN | Feedback B         |
| PA5  | AIN | Feedback C         |
| PA1  | AIN | Feedback reference |
| PA6  | AIN | Voltage sense      |
| PA3  | AIN | Current sense      |


#### STM32G071 (except for xN)

| Pin  | I/O | Description        |
|------|-----|--------------------|
| PA2  | I/O | Signal line        |
| PA15 | IN  | AUX input (*)      |
| PB6  | I/O | Telemetry          |
| PB8  | OUT | WS2812 LED         |
| PA8  | OUT | High gate A        |
| PA9  | OUT | High gate B        |
| PA10 | OUT | High gate C        |
| PA7  | OUT | Low gate A         |
| PB0  | OUT | Low gate B         |
| PB1  | OUT | Low gate C         |
| PA1  | AIN | Feedback A         |
| PA3  | AIN | Feedback B         |
| PB4  | AIN | Feedback C         |
| PA0  | AIN | Feedback reference |
| PB7  | AIN | Feedback reference |
| PA6  | AIN | Voltage sense      |
| PA4  | AIN | Current sense      |

(*) PA15 can be used as RX and PA2 as TX for two-wire connection to bootloader/CLI (enabled via `IO_AUX`).


Typical schematics
------------------

![](images/schematic1.png)
