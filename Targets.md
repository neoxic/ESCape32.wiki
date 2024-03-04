Please note that most BlHeli_32/AM32 ESCs are supported. If you don't see your ESC in the chart, please join our Discord server for thorough investigation into your ESC.

<table>
<tr><th rowspan="2">MCU</th>
	<th rowspan="2">Input<br>pin</th>
	<th colspan="2">Target name</th>
	<th rowspan="2">Compatible ESCs</th>
</tr>
<tr><th>Bootloader</th>
	<th>Firmware</th>
</tr>
<tr><td rowspan="9" valign="top">STM32F051</td>
	<td rowspan="6" valign="top">PA2</td>
	<td rowspan="6" valign="top">BOOT1_PA2</td>
	<td valign="top">AIRBOT2</td>
	<td>
		Airbot Wraith32 Mini 25A<br>
	</td>
</tr>
<tr><td valign="top">DYS1</td>
	<td>
		DYS Aria 70A<br>
	</td>
</tr>
<tr><td valign="top">EMAX1</td>
	<td>
		EMAX Formula 45A<br>
		Foxeer Reaper Mini 45A/60A<br>
		NewBeeDrone Infinity305 4-in-1 45A<br>
	</td>
</tr>
<tr><td valign="top">FLYCOLOR1</td>
	<td>
		Flycolor Francy 20A/30A/40A/50A<br>
	</td>
</tr>
<tr><td valign="top">HGLRC1</td>
	<td>
		HGLRC T-Rex 35A<br>
		HGLRC Zeus 60A<br>
	</td>
</tr>
<tr><td valign="top">TMOTOR1</td>
	<td>
		Racerstar Tattoo 8A<br>
		T-Motor F45A<br>
	</td>
</tr>
<tr><td rowspan="3" valign="top">PB4</td>
	<td rowspan="3" valign="top">BOOT1_PB4</td>
	<td valign="top">HAKRC1</td>
	<td>
		HAKRC 35A<br>
	</td>
</tr>
<tr><td valign="top">IFLIGHT1</td>
	<td>
		iFlight SucceX 55A<br>
	</td>
</tr>
<tr><td valign="top">TMOTOR2</td>
	<td>
		Aikon AK32 35A<br>
		FlightOne MegaBolt Extreme 4-in-1 50A<br>
		NeutronRC F051<br>
		Skystars KM-55A<br>
		T-Motor F35A/F55A<br>
	</td>
</tr>
<tr><td rowspan="9" valign="top">STM32G071</td>
	<td rowspan="2" valign="top">PA2</td>
	<td rowspan="2" valign="top">BOOT2_PA2_X</td>
	<td valign="top">ESCAPE1</td>
	<td>
		ESCape32 50A<br>
	</td>
</tr>
<tr><td valign="top">ESCAPE2</td>
	<td>
		ESCape32 Mini 25A<br>
	</td>
</tr>
<tr><td rowspan="3" valign="top">PA6</td>
	<td rowspan="3" valign="top">BOOT2_PA6</td>
	<td valign="top">AIKON1</td>
	<td>
		Aikon AK32Pro 50A<br>
	</td>
</tr>
<tr><td valign="top">IFLIGHT2</td>
	<td>
		iFlight BLITZ E55 Single 55A<br>
	</td>
</tr>
<tr><td valign="top">TMOTOR3</td>
	<td>
		T-Motor G071<br>
	</td>
</tr>
<tr><td rowspan="4" valign="top">PB4</td>
	<td rowspan="4" valign="top">BOOT2_PB4</td>
	<td valign="top">FLYCOLOR2</td>
	<td>
		Flycolor Francy 2 20A/30A/40A/50A<br>
	</td>
</tr>
<tr><td valign="top">IFLIGHT3</td>
	<td>
		iFlight BLITZ E55 4-in-1 55A<br>
	</td>
</tr>
<tr><td valign="top">NEUTRONRC1</td>
	<td>
		NeutronRC G071 Single 70A<br>
	</td>
</tr>
<tr><td valign="top">NEUTRONRC3</td>
	<td>
		NeutronRC G071 4-in-1 50A<br>
	</td>
</tr>
<tr><td rowspan="5" valign="top">AT32F421</td>
	<td rowspan="5" valign="top">PA2</td>
	<td rowspan="4" valign="top">BOOT3_PA2</td>
	<td valign="top">AIRBOT1</td>
	<td>
		Airbot Wraith32 V2.2 35A<br>
		Holybro Tekko32 F4 45A<br>
	</td>
</tr>
<tr><td valign="top">HAKRC2</td>
	<td>
		HAKRC 35A (converted to PA2)<br>
	</td>
</tr>
<tr><td valign="top">NEUTRONRC2</td>
	<td>
		NeutronRC 4-in-1 45A<br>
	</td>
</tr>
<tr><td valign="top">NEUTRONRC4</td>
	<td>
		NeutronRC AIO Mini 12A<br>
	</td>
</tr>
<tr><td rowspan="1" valign="top">BOOT3_PA2_X</td>
	<td valign="top">ESCAPE3</td>
	<td>
		ESCape32 Mini 25A<br>
	</td>
</tr>
<tr><td rowspan="1" valign="top">GD32E230</td>
	<td rowspan="1" valign="top">PA2</td>
	<td rowspan="1" valign="top">BOOT1_PA2</td>
	<td valign="top">SKYSTARS1</td>
	<td>
		Skystars Talon32 40A (converted to PA2)
	</td>
</tr>
<tr><td rowspan="1" valign="top">GD32F350</td>
	<td rowspan="1" valign="top">PB4</td>
	<td rowspan="1" valign="top">BOOT1_PB4</td>
	<td valign="top">LUMENIER1</td>
	<td>
		Lumenier Razor Pro F3 45A
	</td>
</tr>
</table>

Bootloader suffix notation:
- `X`: extended (capable of two-wire communication via PA15:RX and PA2:TX)
- `F`: fast exit (minimum startup delay)
