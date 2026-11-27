Please note that most BlHeli_32/AM32 ESCs are supported. If you don't see your ESC in the chart, please join our Discord server for thorough investigation into your ESC.

PA2 input pin is required for serial input support (iBUS/SBUS/CRSF/etc). See [`input_mode`](Settings#input_mode-0) for more information.

<table>
<tr><th rowspan="2">MCU</th>
	<th rowspan="2">Input<br>pin</th>
	<th colspan="2">Target name</th>
	<th rowspan="2">Compatible ESCs</th>
</tr>
<tr><th>Bootloader</th>
	<th>Firmware</th>
</tr>
<tr><td rowspan="10" valign="top">STM32F051</td>
	<td rowspan="6" valign="top">PA2</td>
	<td rowspan="6" valign="top">BOOT1_PA2</td>
	<td valign="top">AIRBOT2</td>
	<td>
		Airbot Wraith32 Mini 25A<br>
	</td>
</tr>
<tr><td valign="top">EMAX1</td>
	<td>
		EMAX Formula 45A (no telemetry pad)<br>
		NewBeeDrone Infinity305 45A 4-in-1<br>
	</td>
</tr>
<tr><td valign="top">FLYCOLOR1</td>
	<td>
		Flycolor Francy<br>
	</td>
</tr>
<tr><td valign="top">HGLRC1</td>
	<td>
		HGLRC T-Rex 35A<br>
		HGLRC Zeus 60A<br>
	</td>
</tr>
<tr><td valign="top">HOBBYWING1</td>
	<td>
		Foxeer Reaper Mini 40A/60A 4-in-1<br>
		Hobbywing XRotor 40A/60A 4-in-1<br>
	</td>
</tr>
<tr><td valign="top">TMOTOR1</td>
	<td>
		Racerstar Tattoo 8A<br>
		T-Motor F45A<br>
	</td>
</tr>
<tr><td rowspan="4" valign="top">PB4</td>
	<td rowspan="4" valign="top">BOOT1_PB4</td>
	<td valign="top">HAKRC1</td>
	<td>
		HAKRC 35A<br>
	</td>
</tr>
<tr><td valign="top">IFLIGHT1</td>
	<td>
		EXUAV Lighting 70A<br>
		iFlight SucceX 55A<br>
	</td>
</tr>
<tr><td valign="top">RHINO1</td>
	<td>
		RhinoESC VE80A<br>
	</td>
</tr>
<tr><td valign="top">TMOTOR2</td>
	<td>
		Aikon AK32 35A<br>
		GEPRC G50A 4-in-1<br>
		FlightOne MegaBolt Extreme 50A 4-in-1<br>
		RevvitRC 50A<br>
		Skystars KM-55A<br>
		Spedix GS 35A<br>
		T-Motor F35A/F55A<br>
	</td>
</tr>
<tr><td rowspan="16" valign="top">STM32G071</td>
	<td rowspan="5" valign="top">PA2</td>
	<td rowspan="5" valign="top">BOOT2_PA2</td>
	<td valign="top">ESCAPE1</td>
	<td>
		ESCape32 Axen 60A<br>
		ESCape32 Hybrid 60A (black)<br>
	</td>
</tr>
<tr><td valign="top">ESCAPE2</td>
	<td>
		ESCape32 Mini 25A<br>
	</td>
</tr>
<tr><td valign="top">ESCAPE4</td>
	<td>
		ESCape32 Hybrid 60A (purple)<br>
	</td>
</tr>
<tr><td valign="top">ESCAPE5</td>
	<td>
		ESCape32 Mini2 25A<br>
	</td>
</tr>
<tr><td valign="top">VWING1</td>
	<td>
		VWING 60A<br>
	</td>
</tr>
<tr><td rowspan="3" valign="top">PA6</td>
	<td rowspan="3" valign="top">BOOT2_PA6</td>
	<td valign="top">IFLIGHT2</td>
	<td>
		iFlight BLITZ E55 55A Single<br>
	</td>
</tr>
<tr><td valign="top">IFLIGHT4</td>
	<td>
		Aikon AK32Pro 50A 4-in-1<br>
		iFlight BLITZ E55 55A 4-in-1 (G071xN)<br>
	</td>
</tr>
<tr><td valign="top">TMOTOR3</td>
	<td>
		T-Motor F35A Single<br>
		Zeez 55A 3030 V3 4-in-1<br>
	</td>
</tr>
<tr><td rowspan="8" valign="top">PB4</td>
	<td rowspan="8" valign="top">BOOT2_PB4</td>
	<td valign="top">FLYCOLOR2</td>
	<td>
		Flycolor Francy 2<br>
		Flycolor Raptor 5<br>
	</td>
</tr>
<tr><td valign="top">FLYCOLOR3</td>
	<td>
		Flycolor X-Cross HV3<br>
	</td>
</tr>
<tr><td valign="top">IFLIGHT3</td>
	<td>
		iFlight BLITZ E55 55A 4-in-1 (G071xB)<br>
	</td>
</tr>
<tr><td valign="top">HAKRC3</td>
	<td>
		HAKRC 7133 50A<br>
	</td>
</tr>
<tr><td valign="top">SEQURE1</td>
	<td>
		NeutronRC Lighting 70A<br>
		Sequre SQESC 2670<br>
	</td>
</tr>
<tr><td valign="top">SEQURE2</td>
	<td>
		Sequre SQESC 28120/12100/12200/14200<br>
	</td>
</tr>
<tr><td valign="top">SEQURE3</td>
	<td>
		Sequre SQESC 20180<br>
	</td>
</tr>
<tr><td valign="top">TMOTOR4</td>
	<td>
		Flycolor Trinx G20 60A 4-in-1<br>
		NeutronRC 50A 4-in-1<br>
		Sequre E70 4-in-1<br>
		T-Motor F35A 4-in-1<br>
		T-Motor Velox V2 45A 4-in-1<br>
	</td>
</tr>
<tr><td rowspan="1" valign="top">STM32G431</td>
	<td rowspan="1" valign="top">PA2</td>
	<td rowspan="1" valign="top">BOOT4_PA2</td>
	<td valign="top">PHOTONDRIVE1</td>
	<td>
		PhotonDrive ESC-R-150<br>
	</td>
</tr>
<tr><td rowspan="1" valign="top">STM32L431</td>
	<td rowspan="1" valign="top">PA2</td>
	<td rowspan="1" valign="top">BOOT4_PA2</td>
	<td valign="top">NEUTRON3</td>
	<td>
		NeutronRC X-CLASS 120A/140A Single<br>
	</td>
</tr>
<tr><td rowspan="14" valign="top">AT32F421</td>
	<td rowspan="14" valign="top">PA2</td>
	<td rowspan="13" valign="top">BOOT3_PA2</td>
	<td valign="top">AIRBOT1</td>
	<td>
		Airbot Wraith32 V2.2 35A<br>
		Holybro Tekko32 F4 45A<br>
	</td>
</tr>
<tr><td valign="top">ESCAPE3</td>
	<td>
		ESCape32 Mini 25A<br>
	</td>
</tr>
<tr><td valign="top">FLYINGRC1</td>
	<td>
		BAYCKRC Swordfish 55A 4-in-1<br>
		FlyingRC Mini 40A<br>
		MicoAir 743 AIO 35A/45A<br>
	</td>
</tr>
<tr><td valign="top">FREELYRC1</td>
	<td>
		FreelyRC F4 V2 35A/70A<br>
	</td>
</tr>
<tr><td valign="top">GEPRC1</td>
	<td>
		GEPRC Taker H60 V2 60A 4-in-1<br>
	</td>
</tr>
<tr><td valign="top">HAKRC2</td>
	<td>
		HAKRC 35A (converted to PA2)<br>
	</td>
</tr>
<tr><td valign="top">HOBBYWING2</td>
	<td>
		Foxeer Reaper F4 Mini 45A/60A 4-in-1<br>
		Hobbywing XRotor G2 45A/65A 4-in-1<br>
	</td>
</tr>
<tr><td valign="top">LYI1</td>
	<td>
		KingModel 30A<br>
		LYI32 Racing 60A 4-in-1<br>
	</td>
</tr>
<tr><td valign="top">NEUTRON1</td>
	<td>
		Aikon AK32 F4 55A 4-in-1<br>
		NeutronRC 45A 4-in-1<br>
	</td>
</tr>
<tr><td valign="top">NEUTRON2 (!)</td>
	<td>
		NeutronRC AIO Mini 12A<br>
	</td>
</tr>
<tr><td valign="top">ODDITYRC1</td>
	<td>
		OddityRC Vortex F65 (no telemetry pad)<br>
	</td>
</tr>
<tr><td valign="top">WBP1</td>
	<td>
		WBP Atlas 16S80A G1/G2<br>
		WBP Atlas 16S120A G1<br>
	</td>
</tr>
<tr><td valign="top">WBP2</td>
	<td>
		WBP Atlas 16S160A G1/G2<br>
		WBP Atlas 16S200A G1<br>
		WBP Atlas 16S240A G1<br>
	</td>
</tr>
<tr><td rowspan="1" valign="top">BOOT3_PA2_FE</td>
	<td valign="top">AART1</td>
	<td>
		AART Remora1 eCom<br>
	</td>
</tr>
<tr><td rowspan="2" valign="top">GD32E230</td>
	<td rowspan="2" valign="top">PA2</td>
	<td rowspan="2" valign="top">BOOT1_PA2</td>
	<td valign="top">HHOBBIES1</td>
	<td>
		Holmes Hobbies Crawlmaster Mini V3.1<br>
	</td>
</tr>
<tr><td valign="top">SKYSTARS1</td>
	<td>
		Skystars Talon32 40A (converted to PA2)<br>
	</td>
</tr>
<tr><td rowspan="2" valign="top">GD32F350</td>
	<td rowspan="2" valign="top">PB4</td>
	<td rowspan="2" valign="top">BOOT1_PB4</td>
	<td valign="top">HOLYBRO1</td>
	<td>
		Holybro Tekko32 F3 35A<br>
	</td>
</tr>
<tr><td valign="top">LUMENIER1</td>
	<td>
		Lumenier Razor Pro F3 45A<br>
	</td>
</tr>
</table>

(!) Inverted gate logic.
