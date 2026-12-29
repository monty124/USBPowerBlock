# 3D printed case

The case has two parts: a bottom and a snug lid that pushes on.

<img src="./V2%20Case.jpeg" width="500" alt="Printed black case with the V2 lid fitted and five USB sockets showing">

<img src="./render-case_V2.png" width="500" alt="Render of the case bottom with the V2 lid above it">

## Which lid do I need?

The USB sockets are in a different place on V1 and V2 boards, so use the lid that matches your board. Both lids fit the same bottom.

| Board | Lid | Status |
| ----- | --- | ------ |
| **V2** | `lid-snug_V2.stl` | **Current.** Printed and tested on a V2 board |
| V1 | `lid-snug_V1.stl` | **Deprecated.** Only for older V1 boards. Do not use it on a V2 board, the USB holes do not line up |

If you ordered your board from the files in this repo now, you have a V2.

<img src="./render-lids.png" width="650" alt="Renders of the V1 and V2 lids from the top and underside">

Small ribs on the edge of the lid hold it in place. Line up the holes with the USB sockets, then press the lid down evenly.

## Which bottom do I need?

| File | Opening for power |
| ---- | ----------------- |
| `USBPowerBlock Case Bottom.stl` | Round hole, for the 5.5x2.1mm DC power socket |
| `USBPowerBlock Case Bottom USB-C.stl` | 14 x 6 mm slot, for a clip-in [2-wire USB-C socket](https://www.aliexpress.com/item/1005005398071574.html) |

The USB-C socket is used instead of the DC power socket. See [I want USB-C power input](../README.md#i-want-usb-c-power-input) for the wiring.

## Printing

`USBPowerBlock Case.3mf` is a Bambu Studio project with both lids, both bottoms and a print profile that has printed successfully.

| Setting | Value |
| ------- | ----- |
| Printer | Bambu Lab X1 Carbon, 0.4 mm nozzle |
| Filament | PLA |
| Plate | Textured PEI |
| Layer height | 0.16 mm |
| Infill | 15% |
| Supports | None |

For other printers, use the `.stl` files. Print the lid with the flat side down.

## Changing the lid

`lid.py` makes both lids (needs CadQuery). If the lid is too tight or too loose on your printer, change `PRESS` by 0.05 mm at a time. The `.step` files are for editing in CAD software.
