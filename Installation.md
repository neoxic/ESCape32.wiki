General steps
-------------

+ See [Targets](Targets) to determine the target names for your ESC and download the latest release [here](https://github.com/neoxic/ESCape32/releases).

+ If installing on a blank ESC, perform full chip erase and flash the bootloader using an ST-LINK probe.

+ Flash the firmware via the [ESCape32 firmware update utility](https://github.com/neoxic/ESCape32-Update/releases) using a generic USB-TTL adapter.

+ See [Configuration](Configuration) on how to change configuration settings.


Step-by-step tutorial
---------------------

Tools needed:

1. ST-LINK probe
2. USB-TTL adapter

Please note that the bootloader needs to be installed only __once__. If you have already installed it, proceed to step 5.

### Step 1

Download and install the [ST-LINK utility](https://www.st.com/en/development-tools/stsw-link004.html#get-software) or [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html#get-software).

### Step 2

Connect the ST-LINK probe to the ESC:

| MCU  | ST-LINK       |
|------|---------------|
| PA13 | SWDIO (white) |
| PA14 | SWDCLK (blue) |
| GND  | GND (black)   |

![](images/step1.jpg)

Make sure connection mode is set to _Normal_ and reset mode is set to _Software System Reset_ in the ST-LINK utility. If you are still unable to connect to the target, try swapping the SWDIO/SWDCLK wires on the probe.

### Step 3

Disable read-out and flash protection:

![](images/step2.jpg)

### Step 4

Flash the bootloader:

![](images/step3.jpg)

At this stage, you can also flash the firmware at address `0x8001000` in order to skip the remaining steps.

Don't forget to power cycle the ESC before proceeding to the next step!

### Step 5

Plug in the USB-TTL adapter and determine its COM port number:

![](images/step4.jpg)

Although not strictly required (see below), the following simple circuit is needed to convert two RX/TX pins on the USB-TTL adapter into one wire for a __two-way__ communication with the ESC:

![](images/onewire.png)

Alternatively, you can use Betaflight KISS ESC passthrough mode. Type in Betaflight CLI, for example:

```
escprog ki 0
```

For a simplified __one-way__ communication, connect the ESC to the TX and GND pins:

![](images/oneway1.jpg)

### Step 6

Run the firmware update utility to upload the firmware to the ESC. For example:

```
C:\> escape32-update.exe -d /dev/ttyS8 firmware.bin
```

In the above example, COM9 is specified as `/dev/ttyS8`, i.e. COM10 -> `/dev/ttyS9`, COM11 -> `/dev/ttyS10`, etc. Those using CygWin can run `ls -la /dev/ttyS*` to see the list of available serial devices.

In case of a simplified __one-way__ communication when the ESC is connected to the TX and GND pins, run the firmware update utility with the option `-f` to force an update. For example:

```
C:\> escape32-update.exe -f -d /dev/ttyS8 firmware.bin
```
