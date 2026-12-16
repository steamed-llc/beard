[![Home](https://img.shields.io/badge/Home-A62207?style=flat)](.)
[![Breadboard](https://img.shields.io/badge/Bread-board-red?style=flat)](breadboard)
[![Raspberry Pi Pico](https://img.shields.io/badge/Pi-pico-orange?style=flat)](pico)
[![Power Supply](https://img.shields.io/badge/Power-supply-yellow?style=flat)](power)
[![Scintillator](https://img.shields.io/badge/Scintillator-green?style=flat)](scintillator)
[![Detector](https://img.shields.io/badge/Detector-cyan?style=flat)](detector)
[![Amplifier](https://img.shields.io/badge/Amplifier-blue?style=flat)](amplifier)
[![Firmware](https://img.shields.io/badge/Firm-ware-magenta?style=flat)](firmware)
[![Data Analysis](https://img.shields.io/badge/Spectrum-741D91?style=flat)](data)

[Raspberry Pi Pico](pico) is powered by 5V from a standard USB connection, and can only provide 3.3V and 5V from pin 36 and 39 as shown below. A [DC-DC boost converter board](https://buy.stripe.com/6oU28r17f80mfgMbhZ3F601) is needed to boost the 5V to a higher voltage to bias the [SiPM](detector).

![SiPM power supply board](https://github.com/user-attachments/assets/2f029b0d-9bf7-4611-bc5e-8bc807e588b2)

The boost converter board goes across the two [breadboards](breadboard). It does not only provide the bias voltage, but also connects the 3.3V, 5V and the ground pins from the Pi Pico to the vertical rails of the two breadboards.

A potentiometer on the board can be used to tune the output voltage up to ~34V.