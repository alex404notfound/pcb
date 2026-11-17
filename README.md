# H743 Flight Controller — O-PCB2

A compact STM32H743-based flight-computer PCB with motion and pressure sensing, onboard logging, GPS/ELRS connections and four servo PWM outputs. This repository contains only the latest hardware release, **O-PCB2 (November 5, 2026)**.

| Front | Rear pin guide |
| :---: | :---: |
| ![O-PCB2 front render](images/board-top.png) | ![O-PCB2 rear render and connector pin guide](images/board-bottom.png) |

## Features

- STM32H743VIT6 controller, ICM-42670-L IMU, ADXL345 accelerometer and BMP585 barometer.
- 16 MiB SPI flash, GPS and ELRS UART ports, debug UART and SWD programming.
- Four buffered servo PWM outputs, a nominal 5 V servo supply, and battery/servo-current monitoring.
- 49.8 × 49.8 mm, four copper layers, with all 158 purchased components on the top side.

## Files

| Path | Contents |
| --- | --- |
| [design/](design/) | KiCad project, PCB, eight schematic sheets and project symbol/footprint libraries |
| [schematics/](schematics/) | Eight single-page PDFs, one for each schematic sheet |
| [gerbers/](gerbers/) | Gerbers, plated/non-plated drills, fabrication job and IPC-D-356 test netlist |
| [bom/BOM.csv](bom/BOM.csv) | 158 purchased parts grouped into 53 manufacturer part numbers |
| [images/](images/) | Front and rear CAD renders |

Open [design/pcb.kicad_pro](design/pcb.kicad_pro) in **KiCad 10** with its standard symbol, footprint and 3D-model libraries installed. Custom libraries use project-relative paths. Fabrication specification: 1.6 mm FR-4, ENIG, 1 oz outer / 0.5 oz inner copper, green solder mask, white silkscreen and tented vias. Use the BOM's manufacturer and MPN as the part specification; supplier catalogue fields are historical references.

## Power and status

Supply **6.5–8.7 V at J6**, maintaining at least 6.3 V on the protected battery rail under load. The servo converter is a buck regulator; it cannot boost a low battery. `SERVOS_EN` disables PWM signals while servo power remains energized.

This is prototype hardware. CAD rule and schematic/PCB parity checks pass; assembled-board load, thermal and flight validation remain pending. Firmware is not included. External modules, servos, battery and harnesses are separate.
