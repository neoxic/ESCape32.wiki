_This page corresponds to the latest firmware revision. Previous versions can be found [here](Settings/_history)._

#### `arm: 1`

Wait for 250ms zero throttle on startup:
- `0`: off
- `1`: on

#### `damp: 1`

Damped mode (complementary PWM, active freewheeling):
- `0`: off
- `1`: on

#### `revdir: 0`

Reversed motor direction:
- `0`: off
- `1`: on

#### `brushed: 0`

Brushed mode:
- `0`: off
- `1`: on

_Power cycle is required for changes to take effect._

In this mode, the ESC can be used with brushed motors connected to phases A and B (or C and B). The following settings have no effect: `timing`, `sine_range`, `sine_power`, `freq_min`, `duty_spup`, `duty_ramp`, `duty_lock`, `throt_ztc`, `prot_stall`.

#### `timing: 16`

Motor timing (15˚/16) [1..31].

#### `sine_range: 0`

Sine startup range (%) [0 - off, 5..25]. This value sets the portion of throttle range dedicated to sine startup mode (crawler mode). Stall protection can be used for seamless transition between sine startup and trap mode (see `prot_stall`).

#### `sine_power: 8`

Sine startup power (%) [1..15]. ___Use caution because high values may lead to overheating.___

#### `freq_min: 24`

Minimum PWM frequency (kHz) [16..48]. This setting has no effect in sine startup mode.

#### `freq_max: 48`

Maximum PWM frequency (kHz) [16..96]. This setting has no effect in sine startup mode. Smooth transition from minimum to maximum PWM frequency happens across [30..60] kERPM range.

#### `duty_min: 1`

Minimum duty cycle (%) [1..100]. This value sets power level at minimum throttle (excluding sine startup range).

#### `duty_max: 100`

Maximum duty cycle (%) [1..100]. This value sets power level at maximum throttle.

#### `duty_spup: 15`

Maximum duty cycle during spin-up (%) [1..100]. Higher values give more power to the motor until the first sync'ed revolution, yet may increase the risk of overheating and frying things should the motor get jammed during a full throttle punch. ___Do not exceed the default value unless you know what you are doing!!!___

#### `duty_ramp: 0`

Maximum duty cycle ramp (kERPM) [0..100]. This value enables maximum power limit to linearly change from `duty_spup` (at zero RPM) to 100% (at `duty_ramp` kERPM) depending on RPM. It is most useful for taming a full throttle punch and/or preventing desync due to oversaturation of the coils at lower RPM.

#### `duty_rate: 30`

Duty cycle slew rate (0.1%/ms) [1..100]. This value controls the speed of power change. Should the motor stutter on a full throttle punch, try decreasing this value or enable `duty_ramp` instead if higher values are required for maximum agility. Alternatively, you can try increasing `timing` albeit at the cost of efficiency and torque.

#### `duty_drag: 0`

Drag brake power (%) [0..100]. This value is also the minimum brake power in proportional brake mode (see `throt_mode`).

#### `duty_lock: 0`

Active drag brake:
- `0`: off
- `1`: soft
- `2`: hard

When set to _"off"_ (passive drag brake) or _"soft"_, brake is applied only when the motor is stationary. When set to _"hard"_, brake is applied immediately on zero throttle. Active drag brake power is set using `duty_drag`. ___Use caution because high values may lead to overheating.___

#### `throt_mode: 0`

Throttle mode:
- `0`: forward
- `1`: forward/reverse
- `2`: forward/brake/reverse
- `3`: forward/brake

Modes 2 and 3 are proportional brake modes. They are unavailable when active drag brake is enabled (see `duty_lock`).

#### `throt_rev: 0`

Maximum reverse throttle:
- `0`: 100%
- `1`: 75%
- `2`: 50%
- `3`: 25%

This setting is useful for transmitters with asymmetric forward/reverse throttle travel.

#### `throt_brk: 100`

Maximum brake power in proportional brake mode (%) [0..100]. See also `duty_drag`.

#### `throt_set: 0`

Preset throttle (%) [0..100]. This value also serves as minimum throttle in analog mode. Arming must be disabled before a non-zero value can be set. For example:

```
set arm 0
set volume 0
set throt_set 10
```

#### `throt_ztc: 0`

Zero-throttle coasting:
- `0`: off
- `1`: on

This setting activates motor coasting on zero throttle (helicopter mode).

#### `throt_cal: 1`

Automatic throttle calibration:
- `0`: off
- `1`: on

This mode works by aligning the internal clock with servo PWM period. The following standard servo PWM frequencies are supported: 50/100/125/200/250/333/500Hz, 11/22ms (Spektrum).

#### `throt_min: 1000`

Minimum throttle setpoint (µs).

#### `throt_mid: 1500`

Middle throttle setpoint (µs). This setting has no effect in unidirectional throttle mode.

#### `throt_max: 2000`

Maximum throttle setpoint (µs).

#### `analog_min: 100`

Minimum analog throttle setpoint (mV).

#### `analog_max: 3200`

Maximum analog throttle setpoint (mV).

#### `input_mode: 0`

Input mode:
- `0`: servo/Oneshot125/DSHOT
- `1`: analog
- `2`: serial
- `3`: iBUS (FlySky)
- `4`: SBUS/SBUS2 (FrSky/Futaba)
- `5`: CRSF (TBS/ELRS)
- `6`: EXBUS (Jeti)
- `7`: HoTT (Graupner)

_Power cycle is required for changes to take effect._

Analog mode:

* Available on ESCs with PA2/PA6 input pin.
* Throttle is unidirectional.
* Minimum throttle is `analog_min` (anything below is zero throttle).
* Maximum throttle is `analog_max` and above.

Serial mode:

* Available on ESCs with PA2 input pin.
* See [Serial Protocol](SerialProtocol) for more information.

SBUS/SBUS2 is uninverted on AT32F421 MCU. To enable SBUS2 telemetry, `telem_mode` must be set to KISS, and an instance ID must be assigned using `telem_phid` to select telemetry slot range:

| ID | Slots  |
|:--:|:------:|
|  1 |  2..7  |
|  2 | 10..15 |
|  3 | 18..23 |
|  4 | 26..31 |

Four sensors are exposed on the bus by the firmware (ID=1 as an example):
1) SBS-01T - slot 2 (ESC temperature)
2) SBS-01T - slot 3 (motor temperature)
3) SBS-01C - slot 4 (current), slot 5 (voltage), slot 6 (consumption)
4) SBS-01R - slot 7 (RPM)

#### `input_ch1: 0`

Throttle channel [0 - off, 1..32].

#### `input_ch2: 0`

Auxiliary channel [0 - off, 1..32]. This setting activates drag brake adjustment between zero and `duty_drag` with fixed endpoints of 1100µs and 1900µs.

#### `telem_mode: 0`

Telemetry mode:
- `0`: KISS
- `1`: KISS auto
- `2`: iBUS (FlySky)
- `3`: S.Port (FrSky)
- `4`: CRSF (TBS/ELRS)
- `5`: MSB (Multiplex)
- `6`: HoTT (Graupner)

_Power cycle is required for changes to take effect._

In KISS auto and CRSF modes, telemetry data is sent every 32ms.

S.Port is uninverted on AT32F421 MCU.

#### `telem_phid: 0`

Telemetry physical ID [0 - off, 1..2 - iBUS/MSB, 1..4 - SBUS2, 1..8 - CRSF, 1..28 - S.Port]. This value assigns a unique ID to each ESC on the bus to prevent conflicts. _Power cycle is required for changes to take effect._

#### `telem_poles: 14`

Number of motor poles for RPM telemetry [2..100].

#### `telem_volt: 0`

Voltage sensor calibration (~0.6%) [-80..160].

#### `telem_curr: 0`

Current sensor calibration (~0.5%) [-100..200].

#### `prot_stall: 0`

Stall protection (ERPM) [0 - off, 1500..3500]. If enabled, up to 8% power boost is applied to prevent the motor from slowing down below the threshold. This value also overrides the default maximum RPM in sine startup mode (2300 ERPM).

#### `prot_temp: 0`

Temperature threshold (˚C) [0 - off, 60..140]. If enabled, maximum power is reduced when temperature is above this value. The maximum power reduction is 75% for trap mode, 50% for sine startup and 60% for active drag brake at 15˚C above the theshold.

#### `prot_sens: 0`

Temperature sensor:
- `0`: ESC
- `1`: motor
- `2`: both

This setting selects temperature source for `prot_temp`.

#### `prot_volt: 0`

Low voltage cutoff per battery cell (V/10) [0 - off, 28..38].

#### `prot_cells: 0`

Number of battery cells [0 - auto, 1..24]. ___Do not use auto detection for 5S or higher!___

#### `prot_curr: 0`

Maximum current (A) [0..999].

#### `prot_park: 0`

Parking speed [0..4]. If enabled, a parking routine kicks in after the motor has stopped. The `sine_power` setting is used to set parking power. Hardware support with a connected unidirectional Hall parking sensor is required for this feature to work.

#### `music`

Startup music. A sequence of characters is translated into music in the following way:
- An optional number in the beginning defines tempo (BPM);
- `_` (underscore) is a pause;
- `cdefgab` are low notes;
- `CDEFGAB` are high notes;
- `#` (pound) after a note makes it a sharp note;
- _`n`_ (number) after a note or pause is a duration: 1 - 1/16 (default), 2 - 1/8, 3 - 3/16, 4 - 1/4, etc.
- `+` (plus) enables octave shift;
- `-` (minus) disables octave shift;

#### `volume: 25`

Sound volume (%) [0..100].

#### `beacon: 50`

Beacon volume (%) [0..100].

#### `bec: 0`

BEC voltage:
- `0`: 5.5V
- `1`: 6.5V
- `2`: 7.4V
- `3`: 8.4V
- `4`: 12V

_Power cycle is required for changes to take effect._

#### `led: 0`

LED on/off bits [0..15].

When LED status indication is enabled and `led` is 0, the following RGB status codes are reported:
- R: solid - temperature/voltage/current protection;
- G: blinking slow/fast - forward/reverse, inversed/normal blinking - sine startup/trap mode;
- B: blinking once/twice - passive/active drag brake;

In case of fewer availabe LEDs, patterns are combined.
