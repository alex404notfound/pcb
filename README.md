# H743 Flight Controller — O-PCB2

**Fabrication hold, November 23, 2026.** The working board in `design/` is **O-PCB2-D**. The U4 and U8 package layouts still require hardware review. The November 5 Gerbers, drills and ZIPs represent the earlier O-PCB2 board and contain the old J7 hole size. Do not order from those files.

This STM32H743 board includes motion and pressure sensing, onboard logging, GPS/ELRS connections and four servo PWM outputs. The [draft RFQ and assembly notes](bom/RFQ.md) record the mounting hardware, header configuration and order quantities for this review.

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
| [gerbers/](gerbers/) | Archived November 5 manufacturing data |
| [bom/BOM.csv](bom/BOM.csv) | 158 purchased parts grouped into 53 manufacturer part numbers |
| [images/](images/) | Front and rear CAD renders |

Open [design/pcb.kicad_pro](design/pcb.kicad_pro) in **KiCad 10** with its standard symbol, footprint and 3D-model libraries installed. Custom libraries use project-relative paths. Fabrication specification: 1.6 mm FR-4, ENIG, 1 oz outer / 0.5 oz inner copper, green solder mask, white silkscreen and tented vias. Use the BOM's manufacturer and MPN as the part specification; supplier catalogue fields are historical references.

## Power and status

Supply **6.5–8.7 V at J6**, maintaining at least 6.3 V on the protected battery rail under load. The servo converter is a buck regulator; it cannot boost a low battery. `SERVOS_EN` disables PWM signals while servo power remains energized.

The November 5 CAD results apply to the archived board. The working revision has no new KiCad design-check results. Assembled-board load, temperature and functional performance remain unverified.
