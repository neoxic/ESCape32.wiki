Overview
--------

[ESCape32 Wi-Fi Link](https://github.com/neoxic/ESCape32-WiFi-Link) is an ESP32-based embedded configurator for ESCape32 firmware that works over Wi-Fi. It acts as a Wi-Fi AP named *ESCape32-WiFi-Link* that an external device connects to. A configuration window pops up automatically, but in case it doesn't or is limited in functionality, simply navigate to `escape32.local` or `192.168.4.1` in the web browser once Wi-Fi connection has been established. The main highlights are:

* Real time configuration and firmware updates.
* RTTTL music is transparently converted into the internal format.
* Any device with Wi-Fi and a web browser can be used (only one device can be connected at one time).
* A signal diode between the RX(+) and TX(-) pins must be installed for one-wire operation.

Screenshots
-----------

![](images/wifilink.png)

Dedicated Wi-Fi Link board
--------------------------

![](images/wifilink-board.jpg)

C3 Super Mini board
-------------------

![](images/board1.png)

S2 Mini board
-------------

![](images/board2.png)
