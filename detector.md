[![Home](https://img.shields.io/badge/Home-A62207?style=flat)](.)
[![Breadboard](https://img.shields.io/badge/Bread-board-red?style=flat)](breadboard)
[![Raspberry Pi Pico](https://img.shields.io/badge/Pi-pico-orange?style=flat)](pico)
[![Power Supply](https://img.shields.io/badge/Power-supply-yellow?style=flat)](power)
[![Scintillator](https://img.shields.io/badge/Scintillator-green?style=flat)](scintillator)
[![Detector](https://img.shields.io/badge/Detector-cyan?style=flat)](detector)
[![Amplifier](https://img.shields.io/badge/Amplifier-blue?style=flat)](amplifier)
[![Firmware](https://img.shields.io/badge/Firm-ware-magenta?style=flat)](firmware)
[![Data Analysis](https://img.shields.io/badge/Spectrum-741D91?style=flat)](data)

Silicon photomultiplier ([SiPM][]) is a diode, which needs to be reversely biased, that is, its cathode needs to be connected to a higher voltage than its anode. The [bias voltage](power) is about 27 V for OnSemi [MICROFC-60035][]. The resistance of a reversely biased SiPM is about tens of MΩ, orders of magnitude larger than filtering and load resistors chained in series. Virtually, all bias voltage is applied to the SiPM.

[![6x6 mm2 SiPM on PCB](https://private-user-images.githubusercontent.com/4230658/743977428-7f4dcef9-2354-466b-a8e5-6ef4c62a607a.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTczODg1NjIsIm5iZiI6MTc5NzM4ODI2MiwicGF0aCI6Ii80MjMwNjU4Lzc0Mzk3NzQyOC03ZjRkY2VmOS0yMzU0LTQ2NmItYThlNS02ZWY0YzYyYTYwN2EucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MTIxNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMTZUMDIzMTAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9OGMzYTUzYTE5ZGMzYjBiZjY3MzdkZjcwYWFjYjQ5YzIyMmEwZDcxNWY5MzRkZGMzZjY5Y2Q3ZWE5MTA0MmU1NiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.by07jJYmj5rsB32RFt2pokzAPQvZIwdUJb87sjR43v8)](https://buy.stripe.com/bJe3cv03b0xU0lSadV3F603)

Photons may trigger avalanche in the active area of a SiPM. The current flows down to the ground through the load resistor (RL), gets turned into a positive voltage signal Vout = I x RL, which is proportional to the avalanche current and the value of RL. RL can hence be regarded as a current-to-voltage amplifier.

Isn't then RL the larger the better? Not necessarily. The internal capacitance of the SiPM, Cd, together with RL, can be regarded a RC circuit with a time constant CdRL. When RL is too large, it takes too long to discharge Cd, the current pulse becomes longer in time and smaller in its height (with the same area proportional to the total amount of charges), which may get submerged into a noisy baseline.

[SiPM]: https://hub.hamamatsu.com/us/en/technical-notes/mppc-sipms/what-is-an-SiPM-and-how-does-it-work.html
[MICROFC-60035]: https://www.digikey.com/en/products/detail/onsemi/MICROFC-60035-SMT-TR/9742618