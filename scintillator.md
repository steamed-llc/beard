[![Home](https://img.shields.io/badge/Home-A62207?style=flat)](.)
[![Breadboard](https://img.shields.io/badge/Bread-board-red?style=flat)](breadboard)
[![Raspberry Pi Pico](https://img.shields.io/badge/Pi-pico-orange?style=flat)](pico)
[![Power Supply](https://img.shields.io/badge/Power-supply-yellow?style=flat)](power)
[![Scintillator](https://img.shields.io/badge/Scintillator-green?style=flat)](scintillator)
[![Detector](https://img.shields.io/badge/Detector-cyan?style=flat)](detector)
[![Amplifier](https://img.shields.io/badge/Amplifier-blue?style=flat)](amplifier)
[![Firmware](https://img.shields.io/badge/Firm-ware-magenta?style=flat)](firmware)
[![Data Analysis](https://img.shields.io/badge/Spectrum-741D91?style=flat)](data)

## Scintillating Crystal

Some inorganic crystals, such as NaI(Tl), CsI(Tl), BGO, etc., can absorb radiation and turn it into optical photons that can be detected by photon detectors, such as [SiPM](detector).

![BGO crystal on SiPM](https://github.com/user-attachments/assets/46dece92-9ab6-409f-8fb4-18bb62b45cfe)

A very thin layer of optical grease is often applied between the SiPM and one side of the crystal to increase the light collection efficiency. The grease is sticky, which keeps the crystal in place when we wrap the crystal on the SiPM board with high density Teflon tape. A 3D printed plastic cover is needed to prevent ambient photons getting onto the SiPM. Some [blue tack](https://www.amazon.com/s?k=blue+tack) is needed to seal the gaps between the cover and the SiPM board. A few layers of black electric tape are wrapped around the cover to further improve the light-tightness. The finished [assembly](https://buy.stripe.com/eVq28rg29eoK7Ok4TB3F604) is shown below. Drag it with mouse to examine it from different angles.

<model-viewer src="assets/images/BGO6x6x10SiPM6x6.glb"
    alt="Detector 3D model" 
    ar 
    camera-controls 
    touch-action="pan-y" 
    shadow-intensity="1">
</model-viewer>