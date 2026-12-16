[![Home](https://img.shields.io/badge/Home-A62207?style=flat)](.)
[![Breadboard](https://img.shields.io/badge/Bread-board-red?style=flat)](breadboard)
[![Raspberry Pi Pico](https://img.shields.io/badge/Pi-pico-orange?style=flat)](pico)
[![Power Supply](https://img.shields.io/badge/Power-supply-yellow?style=flat)](power)
[![Scintillator](https://img.shields.io/badge/Scintillator-green?style=flat)](scintillator)
[![Detector](https://img.shields.io/badge/Detector-cyan?style=flat)](detector)
[![Amplifier](https://img.shields.io/badge/Amplifier-blue?style=flat)](amplifier)
[![Firmware](https://img.shields.io/badge/Firm-ware-magenta?style=flat)](firmware)
[![Data Analysis](https://img.shields.io/badge/Spectrum-741D91?style=flat)](data)

## Non-inverting voltage amplifier

The voltage drop over a load resistor (RL) connected to [SiPM](detector) can be fed into the positive input (Vin) of an [op-amp][]-based [non-inverting voltage amplifier](https://www.electronics-tutorials.ws/opamp/opamp_3.html) as shown in the figure below:

![non-inverting voltage amplifier](https://www.electronics-tutorials.ws/wp-content/uploads/2018/05/opamp-opamp61.gif)

The gain is defined as Vout/Vin and equals to 1 + Rf/Rin, which can be approximated by Rf/Rin when Rf is much larger than Rin.

Such a configuration can be chained together for multi-stage amplification because the input impedance of the next stage is large enough (a few MΩ of a typical op-amp positive input) to have negligible impact on the previous stage.

Most general-purpose op-amp IC chips can be used, such as [LM358][] or its alternatives. The chip needs to be in [DIP]-8 package (shown below) so that it can be directly pushed into a [breadboard](breadboard). The semi-circle or a full dot on the chip indicates its orientation. Pin on the left of the circle/dot is pin 1 when viewed from the top.

<img src="https://cdn-reichelt.de/bilder/web/xxl_ws/A200%2FDIP-8.png" alt="PDIP-8 image" width="15%">

The definition of pins of an [LM358][] and its integration in the analog part of the circuit are shown below. The black chip labeled "Opamp" is located in between the detector on the top and the comparator at the bottom. The yellow wire directs the voltage over the load resistor (RL) to pin 3 of [LM358][], positive Vin. The orange line going across the chip diagonally directs the output of the first stage of amplification (pin 1) to the positive Vin of the second stage (pin 5). Two blue lines going out of pin 7, the output of second stage of amplification, split the signal to one ADC channel on a [Raspberry Pi Pico](pico) and one of the input of the comparator to generate the trigger signal.

NOTE that Rin in the amplification circuit diagram above is renamed to Rg and R'g in the figure below.

![LM358 Pinout](https://www.homemade-circuits.com/wp-content/uploads/2019/06/LM358-internal-layout.png)
<img src="https://stripe-camo.global.ssl.fastly.net/a879648a082c9f50ae844e5e8a7f0a6b9acbcce62cd0c6bd45c6cfbda81adf4f/68747470733a2f2f66696c65732e7374726970652e636f6d2f6c696e6b732f4d44423859574e6a64463878564868684e584245623235426554457a596a643466475a7358327870646d5666646e68464d554a59656b356e63475648546c64545647397955546c4d563249323030754c4c426b635572/6d65726368616e745f69643d616363745f315478613570446f6e4179313362377826636c69656e743d50524f445543545f415049" alt="analog circuit" style="clip-path: inset(0 0 200px 300px); margin: 0 0 -200px -300px">

[op-amp]: https://www.electronics-tutorials.ws/opamp/opamp_1.html
[LM358]: https://en.wikipedia.org/wiki/LM358
[DIP]: https://en.wikipedia.org/wiki/Dual_in-line_package