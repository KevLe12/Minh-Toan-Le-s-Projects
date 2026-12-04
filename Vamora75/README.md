# Vamora75 — 75% mechanical keyboard

Our team built the Rev 2.0 PCB, flashed QMK over USB, and used it as a keyboard. The renders below show the current three-piece case design. Physical fit of the printed parts still needs confirmation.

The project credits Kevin Le (Minh Toan Le), Sammy DeGraaff, and Mohammed-Mehdi Hamdaoui. It combines an 82-key layout with an on-board RP2040, USB-C, a diode-per-key 6 × 16 matrix, and Kailh hot-swap sockets on a two-layer PCB.

![Keyboard assembly — CAD render](images/assembled.png)

## The detail worth a closer look

**Put the electronics and hot-swap sockets on one assembly face.** All SMT parts sit on the bottom of the PCB, including the RP2040, flash, power circuitry, key diodes, and sockets. This makes the assembly plan simpler by avoiding SMT placement on both faces. The integrated controller also removes the need for a controller module mounted on headers beneath the board.

The tradeoff is that the bare RP2040 needs its own power, clock, flash, and USB support circuitry. The design includes a 12 MHz crystal, 2 MB flash, USB ESD protection, a 0.5 A resettable fuse, and BOOT/RESET buttons. The controller core follows Raspberry Pi's reference design; the project does not claim that circuit as an original invention.

## Design gallery

| 82-key layout | Exploded assembly |
| --- | --- |
| [![Keyboard viewed from above](images/top.png)](images/top.png) | [![Keycaps, plate, PCB and case separated vertically](images/exploded.png)](images/exploded.png) |

| Rev 2.0 PCB, top | Rev 2.0 PCB, bottom |
| --- | --- |
| [![Top of the Vamora75 PCB](images/pcb_top.png)](images/pcb_top.png) | [![Underside of the Vamora75 PCB](images/pcb_bottom.png)](images/pcb_bottom.png) |

| Printed switch plate | PCB and plate together |
| --- | --- |
| [![Switch openings in the printed plate](images/plate_top.png)](images/plate_top.png) | [![Rev 2.0 PCB with the switch plate in place](images/pcb_plate.png)](images/pcb_plate.png) |

| Rear of the case | Side profile with 3° incline |
| --- | --- |
| [![Rear view of the keyboard case](images/rear.png)](images/rear.png) | [![Keyboard viewed from the side](images/side.png)](images/side.png) |

## Schematic and project files

The Rev 2.0 schematic covers USB-C, power, the RP2040, and the switch matrix. [View the schematic (PDF)](https://github.com/KevLe12/Vamora75/blob/main/Manufacturing/PCB/Vamora75_schematic.pdf)

The hardware repository contains the KiCad source, print files, and the QMK firmware we used. [Open the Vamora75 repository](https://github.com/KevLe12/Vamora75)

## Credits

See [the original attribution](ATTRIBUTION.md) and [license notices](Licenses/). These preserve the team and third-party credits, including ScottoKicad footprints/models and the Raspberry Pi controller reference circuit. This folder is a curated showcase, not the complete manufacturing/source package referenced by the original attribution.
