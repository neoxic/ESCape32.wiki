<table>
<tr><th rowspan="2">MCU</th><th colspan="2">Target name</th><th rowspan="2">Compatible ESCs</th></tr>
<tr><th>Bootloader</th><th>Firmware</th></tr>
<tr><td rowspan="4" valign="top">STM32F051</td><td rowspan="2" valign="top">BOOT_F0_PA2</td>
	<td valign="top">F051_PA2_A</td>
	<td>
		EMAX Formula 45A<br>
		Foxeer Reaper Mini 45A/60A<br>
		HGLRC T-Rex 35A<br>
		HGLRC T-Rex 60A<br>
	</td>
</tr>
<tr>
	<td valign="top">F051_PA2_B</td>
	<td>
		RacerStar Tatoo 8A<br>
		T-Motor 45A<br>
	</td>
</tr>
<tr><td rowspan="2" valign="top">BOOT_F0_PB4</td>
	<td valign="top">F051_PB4_A</td>
	<td>
		Aikon AK32 35A<br>
		iFlight SucceX-E Mini 35A<br>
		iFlight SucceX 55A<br>
		NeutronRC<br>
		SkyStars KM-55A<br>
		T-Motor 55A<br>
	</td>
</tr>
<tr>
	<td valign="top">F051_PB4_B</td>
	<td>
		HAKRC 35A<br>
	</td>
</tr>
<tr><td rowspan="4" valign="top">STM32G071</td><td rowspan="2" valign="top">BOOT_G0_PA6</td>
	<td valign="top">G071_PA6_A</td>
	<td>
		Aikon AK32Pro 50A<br>
		iFlight BLITZ E55 Single 55A<br>
	</td>
</tr>
<tr>
	<td valign="top">G071_PA6_B</td>
	<td>
		T-Motor G071<br>
	</td>
</tr>
<tr><td rowspan="2" valign="top">BOOT_G0_PB4</td>
	<td valign="top">G071_PB4_A</td>
	<td>
		NeutronRC G071<br>
	</td>
</tr>
<tr>
	<td valign="top">G071_PB4_B</td>
	<td>
		iFlight BLITZ E55 4-in-1 55A<br>
	</td>
</tr>
<tr><td rowspan="1" valign="top">STSPIN32F0</td><td rowspan="1" valign="top">BOOT_F0_PA6</td>
	<td valign="top">SPIN</td>
	<td>STEVAL_SPIN32 (sensored control)</td>
</tr>
</table>

Please note that if you don't see your ESC in the chart, it doesn't mean it's not supported. Determine the MCU and (optionally) input pin, and go from there trying all the available variants. Please open an issue or get in touch in case your ESC is compatible or if it may require a new target.
