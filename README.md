<div align="center">

<img src="docs/banner.png" alt="Drone Strobe Light PCB" width="100%"/>

**A tiny LED strip board that makes a drone easy to see and orient at night.**

Five addressable WS2812B LEDs on a 44.8 × 8.2 mm board, with surge protection on the input. Routed in KiCad, Gerbers ready to order.

![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![LEDs](https://img.shields.io/badge/LEDs-5%C3%97%20WS2812B-facc15?style=for-the-badge)
![Board](https://img.shields.io/badge/board-2--layer%20%C2%B7%2044.8%C3%978.2%20mm-0ea5e9?style=for-the-badge)
![Status](https://img.shields.io/badge/status-Gerbers%20ready-22c55e?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

## The board

<table>
<tr><td><img src="docs/strobe_light_top.png" alt="Strobe light, top"/><br/><sub><b>Top:</b> five WS2812B LEDs, each with its own 100 nF decoupling cap. Input pads on the left, data-out pad on the right.</sub></td></tr>
<tr><td><img src="docs/strobe_light_bottom.png" alt="Strobe light, bottom"/><br/><sub><b>Bottom:</b> ground pour, with the supply routed underneath.</sub></td></tr>
</table>

<sub>KiCad render. The LED 3D models aren't in the project, so the LEDs show as bare pads.</sub>

## Specs

| | |
|---|---|
| **Size** | 44.8 × 8.2 mm, 2 layers |
| **LEDs** | 5× WS2812B, one data line, chainable through the data-out pad |
| **Protection** | TVS0500DRV surge protection and Schottky diodes on the input |
| **Input** | `VIN` · `S` (data) · `GND` pads, 5 V |
| **Routing** | 74 tracks, 12 vias, ground pours on both layers |

Drive it from a spare flight-controller LED pad (Betaflight and ArduPilot both support WS2812 strips) or any microcontroller pin.

## Files

| File | What it is |
|---|---|
| [`drone-strobe-light.kicad_pro`](drone-strobe-light.kicad_pro) | KiCad project: open this in KiCad 9 or newer |
| [`schematic.pdf`](schematic.pdf) | Schematic |
| [`fabrication/strobe_light_gerbers.zip`](fabrication/strobe_light_gerbers.zip) | Gerbers and drill files, ready to upload to JLCPCB, PCBWay and similar fabs |
| [`BOM_india.xlsx`](BOM_india.xlsx) | Bill of materials with Indian suppliers |

## Schematic

<img src="docs/schematic_drone-strobe-light.png" alt="Schematic" width="100%"/>

## Status

- [x] Schematic
- [x] PCB layout and routing
- [x] Gerbers + BOM
- [ ] Assembled board photos
- [ ] Tested on a flight controller's LED pad (Betaflight / ArduPilot)

## Notes

- The DRC flags small silkscreen text (0.3 mm reference labels). It's cosmetic, and most fabs print it fine. Bump the text size if yours complains.
- Check the BOM against your supplier before ordering.

## License

[MIT](LICENSE) © Prateek Sarkar

---

<div align="center">

**If this helped your night build, drop a ⭐**

[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>
