# O-PCB2-D quotation and assembly notes

**Draft, November 23, 2026. Fabrication is on hold.** U4 and U8 package-layout review is open. The November 5 manufacturing files and quotation packet describe the previous board.

## Quote quantities

| Option | Boards fabricated in total | Fully populated | Delivered bare |
| --- | ---: | ---: | ---: |
| Base | 5 | 1 | 4 |
| Alternate | 5 | 2 | 3 |

Please give the delivered total in USD for each option, including fabrication, setup, stencil, assembly, components, minimum purchases, shipping and taxes. Show the one-board price first and itemize any eligible assembly discount. For each quantity, also quote mounting all SMT parts and supplying all six stock headers loose. In the loose-header option the customer removes J7 pin 7 and solders the headers.

Quote the existing single-sided assembly on the 49.8 × 49.8 mm, four-layer, 1.6 mm FR-4 board with ENIG and tented vias. Use your standard process wherever it meets the drawings. Itemize any premium for the J7 hole tolerance, process rails or extra inspection separately. Mounting hardware and cables are customer-supplied.

## Assembly details

- **H1 next to J6 BAT+.** Use an all-nylon M2 mounting stack, including the screw, standoff, nut and any washers. Keep conductive enclosure parts clear of the battery pad on both faces. Exposed battery positive begins 2.90 mm from the center of H1, upstream of F1. Leave J6 unwired at delivery.
- **J7 debug header.** Fit Würth 62201021121, an unshrouded ten-position header. Remove the entire pin at position 7 before inserting the header. Leave that hole empty and solder the other nine pins. Identify pin 1 from the square pad. Inspect the vacant position and pin-1 orientation before handoff. The working board specifies 0.65 mm finished plated holes at J7 with the drawing tolerance of ±0.05 mm. [Würth drawing, page 1](https://www.we-online.com/components/products/datasheet/62201021121.pdf)
- **Assembly count.** Each fully populated board has 152 top-side SMT parts and six through-hole headers. J1–J5 contribute 15 solder joints and J7 contributes nine, for **24 through-hole joints**. The purchasing BOM contains 158 parts across 53 MPNs. [BOM](BOM.csv)
- **C22.** Fit Samsung CL05B104KB54PNC, 100 nF, 50 V, X7R, 0402. The same MPN supplies the other capacitors on its grouped BOM line. [Part listing](https://jlcpcb.com/partdetail/CL05B104KB54PNC/C307331)
- **U8 assembly.** Bosch specifies at least 50 µm solder height after reflow. Preserve the body mask opening and protect the pressure port from flux, wash liquids and debris. Confirm the proposed assembly process can meet the standoff and cleanliness requirements. [Bosch BMP585 datasheet, section 9.3](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmp585-ds003.pdf)

Leave JP1 open. Use manufacturer and MPN for purchasing. The specified Littelfuse D1, KEMET C16/C17, ECS Y1 and precision YAGEO R5/R6 are exact-part selections. Report any proposed substitutions with the quote.
