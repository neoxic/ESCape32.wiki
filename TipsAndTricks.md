Tuning for rock crawlers
------------------------

Sine startup mode is designed for use in crawlers. In this mode, all three phases are energized using sinusoidal commutation. Since BEMF sensing is not available in this mode, there is no way to detect a rotor's position unlike in trapezoidal 6-step commutation (trap mode), hence throttle controls rotation speed rather than duty cycle. The following general approach can be used for tuning:

1. Reset settings to defaults.
2. Enable bidirectional throttle by setting `throt_mode` to 1 (forward/reverse).
3. Make sure the motor runs well in trap mode. You may need to adjust motor PWM frequency and/or other settings in some corner cases.
4. Enable sine startup mode via `sine_range`.
5. Set desired power level using `sine_power`. ___Use caution because high values may lead to overheating.___
6. Increase the stall protection ERPM threshold using `prot_stall` until the motor gets a sufficient power boost for smooth transition between sine startup and trap mode. This value should not be too high (2200-2800 in most cases) to keep `sine_power` low without losing step.
7. You may need to bump `duty_min` a notch to further smooth out transition in some cases.
8. Enable temperature protection by setting `prot_temp` to 80˚C or so. __(IMPORTANT!!!)__
9. Set drag brake using `duty_drag` if needed.


Tuning for RC cars
------------------

Proportional brake mode is designed for use in RC cars. In this mode, proportional motor brake is engaged the first time throttle goes into reverse. General steps:

1. Reset settings to defaults.
2. Enable proportional brake mode by setting `throt_mode` to 2 (forward/brake/reverse) or 3 (forward/brake).
3. Disable damped mode (complementary PWM) to allow the motor to coast while running.


Tuning for inertial load
------------------------

In cases when a motor drives an inertial load (a propeller or a flywheel), it may be necessary to limit maximum power at lower RPM during a full throttle punch in order to prevent desyncing or even frying the motor/ESC due to oversaturation of the coils. The `duty_ramp` parameter (maximum duty cycle ramp) enables maximum power limit to linearly change from `duty_spup` (at zero RPM) to 100% (at `duty_ramp` kERPM) depending on RPM. The `duty_rate` parameter (duty cycle slew rate) is used to control the speed of power change (higher values bring more agility).


Migrating from AM32
-------------------

1. See [Targets](Targets) to find the target names for your ESC and download the latest firmware image [here](https://github.com/neoxic/ESCape32/releases).
2. With the bootloader target name from the previous step, determine and flash the corresponding __bootloader installer__ as regular firmware (not as bootloader!) from the list below using __AM32 ESC Config Tool 1.97__ or higher (!!!):
	* [INSTALL_BOOT1_PA2-rev4.bin](files/INSTALL_BOOT1_PA2-rev4.bin)
	* [INSTALL_BOOT1_PB4-rev4.bin](files/INSTALL_BOOT1_PB4-rev4.bin)
	* [INSTALL_BOOT2_PA2-rev4.bin](files/INSTALL_BOOT2_PA2-rev4.bin)
	* [INSTALL_BOOT2_PA6-rev4.bin](files/INSTALL_BOOT2_PA6-rev4.bin)
	* [INSTALL_BOOT2_PB4-rev4.bin](files/INSTALL_BOOT2_PB4-rev4.bin)
	* [INSTALL_BOOT3_PA2-rev4.bin](files/INSTALL_BOOT3_PA2-rev4.bin)
	* [INSTALL_BOOT4_PA2-rev4.bin](files/INSTALL_BOOT4_PA2-rev4.bin)
3. Disconnect the USB adapter and power cycle the ESC. __(IMPORTANT!!!)__
4. Proceed to firmware update.

_Note: This method will not work on some MCUs with read-out protection enabled._


Firmware update
---------------

The most convenient and hassle-free way to update the firmware is using an ESCape32 Wi-Fi Link board. Ubiquitous and cheap _C3 Super Mini_ and _S2 Mini_ boards are available on AliExpress and Amazon. Please see the [Wi-Fi Link](WiFiLink) page for more information.

Alternative steps:

1. Download [ESCape32 Update Utility](https://github.com/neoxic/ESCape32-Tools/releases).
2. Connect to the ESC as described in [Installation: Step 5](Installation#step-5).
3. Power-off the ESC.
4. Run the update utility (it will start probing or counting depending on selected connection type).
5. Power-on the ESC immediately.
6. Wait until the operation is complete.

Examples:

```
# Use option "-d" to override path to serial device
# Use option "-f" to force update in case of one-way connection
escape32-update [-d /dev/mySerialDevice] [-f] ...

# Print ESC info
escape32-update

# Flash firmware
escape32-update firmware.bin

# Flash bootloader
escape32-update -B bootloader.bin

# Disable write protection
escape32-update -P0

# Enable bootloader write protection
escape32-update -P1

# Enable full write protection
escape32-update -P2
```
