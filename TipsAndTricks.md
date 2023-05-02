Firmware update
---------------

* Download the [ESCape32 firmware update utility](https://github.com/neoxic/ESCape32-Update/releases).
* Connect to the ESC as described in [Installation: Step 5](Installation#step-5).
* Power-off the ESC.
* Run the update utility (it will start probing or counting depending on selected connection type).
* Power-on the ESC immediately.
* Wait until the operation is complete.

Examples:

```
# Use option "-d" to set serial device name
# Use option "-f" to enable forced mode in case of one-way connection
# Use option "-f" twice to add delay after each transmitted byte (needed for Betaflight passthrough)
escape32-update [-d /dev/mySerialDevice] [-f [-f]] ...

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


Migrating from AM32
-------------------

* See [Targets](Targets) to determine the target names for your ESC and download the latest release [here](https://github.com/neoxic/ESCape32/releases).
* Flash the corresponding bootloader revision 2 installer using the __AM32 ESC Config Tool__:
	+ [INSTALL_BOOT1_PA2-rev2.bin](files/INSTALL_BOOT1_PA2-rev2.bin)
	+ [INSTALL_BOOT1_PB4-rev2.bin](files/INSTALL_BOOT1_PB4-rev2.bin)
	+ [INSTALL_BOOT2_PA6-rev2.bin](files/INSTALL_BOOT2_PA6-rev2.bin)
	+ [INSTALL_BOOT2_PB4-rev2.bin](files/INSTALL_BOOT2_PB4-rev2.bin)
	+ [INSTALL_BOOT3_PA2-rev2.bin](files/INSTALL_BOOT3_PA2-rev2.bin)
* Disconnect the signal line and power cycle the ESC.
* Proceed to [Installation: Step 5](Installation#step-5).
