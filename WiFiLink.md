Overview
--------

[ESCape32 Wi-Fi Link](https://github.com/neoxic/ESCape32-WiFi-Link) is an ESP32-based embedded configurator for the ESCape32 firmware that works over Wi-Fi. It acts as a Wi-Fi access point named *ESCape32-WiFi-Link* that an external device connects to. A configuration window pops up automatically, but in case it doesn't or is limited in functionality, simply navigate to `escape32.local` or `192.168.4.1` in the web browser once Wi-Fi connection has been established. The main highlights are:

* Real time configuration and firmware updates.
* RTTTL music is transparently converted to the native format.
* Any device with Wi-Fi and a web browser can be used (only one device can be connected at one time).

Screenshots
-----------

![](images/wifilink.png)

Installation
------------

1. Download the latest pre-built combined image [here](https://github.com/neoxic/ESCape32-WiFi-Link/releases).
2. Connect the target board to a computer using a **USB data cable** (USB charging cable will not work).
3. Flash the image at offset 0x0 using [ESP Flash Tool](https://www.espressif.com/en/support/download/other-tools) or [Adafruit WebSerial ESPTool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool).

ESP Flash Tool step-by-step instructions:

1) Select _ChipType_.
2) Select _LoadMode_ (USB).

	![](images/wifilink-update1.png)

3) Select and check the downloaded image.
4) Set offset to 0.
5) Select the corresponding COM port.
6) Click _Start_.

	![](images/wifilink-update2.png)

C3 Super Mini board
-------------------

![](images/board1.png)

S2 Mini board
-------------

![](images/board2.png)
