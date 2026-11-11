# Lightsaber

Prop lightsaber with a lathe-turned aluminum and brass hilt and a custom ESP32 board for motion sensing, sound and LED control.

![License](https://img.shields.io/badge/license-All%20rights%20reserved-red) ![MCU](https://img.shields.io/badge/MCU-ESP32-informational) ![PCB](https://img.shields.io/badge/PCB-Altium-informational)

<img src="docs/assets/hilt-render.png" alt="Render of the lightsaber hilt with grip rings and control buttons" width="400">

## Key features

- **Turned and welded metal hilt** — aluminum for low weight and stiffness, brass for detailing and balance, made on a lathe and by welding; designed to take physical impact.
- **Custom PCB** — ESP32, SD card slot, I2S audio amplifier (MAX98357A), MPU-6050 motion sensor, step-down converter (LMS3655) and linear regulator (LD1085) on one board.
- **Sound from an SD card** — the board has an SD socket and an I2S amplifier, so sound sets can be stored on a card.
- **Final version: two accelerometers, BMS and LED driver** — two MPU-6050 sensor boards mounted separately in the hilt for locating the point of impact along the blade, a ready-made BMS module for protected Li-Ion power and a high-power LED driver. These modules are connected to the main board and are not drawn on the schematic in this repository, which shows the main board with a single on-board MPU-6050.

## Hardware

<table>
<tr>
<td><img src="docs/assets/hilt-section.png" alt="Section view of the hilt showing the PCB and battery compartment" width="400"></td>
<td><img src="docs/assets/schematic-overview.png" alt="Overview of the control board schematic" width="400"></td>
</tr>
<tr>
<td colspan="2"><img src="docs/assets/schematic-sd-imu.png" alt="Schematic sheet with the SD card socket and the MPU-6050 sensor" width="600"></td>
</tr>
</table>

Dimensioned drawings of the hilt handle and the blade holder are in [`docs/drawings/`](docs/drawings/).

## Project structure

```
lightsaber/
├── pcb/          # Altium project, schematic, board, 3D STEP, component libraries
└── docs/
    ├── assets/
    └── drawings/
```

## My role

Designed and made the whole prop: hilt (mechanics and machining) and PCB.

## License

Copyright (c) 2026 Radosław Wójcik. All rights reserved. No use, copying, modification or distribution without the author's written permission. See [LICENSE](LICENSE).

## Author

**Radosław Wójcik** — [GitHub](https://github.com/Radek-Wojcik)
