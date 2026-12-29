# USBPowerBlock
Tasmota controlled USB Switching


<img src="./Top_USBPowerBlock.jpg" width=50% />

<img src="./Bottom_USBPowerBlock.jpg" width=50% />


# Why?

So many things are usb powered but can not or are not able to be integrated easily within Home Assistant; or programable.

Want to turn something on or off automatically? you will need to buy [something else](https://www.aliexpress.com/w/wholesale-TZT-sinilink-USB.html?spm=a2g0o.productlist.search.0)! and it still needs a power source

Want it to be integrated into [Home Assistant](https://www.home-assistant.io/) and or control its [privacy](https://www.voanews.com/a/east-asia-pacific_voa-news-china_cybersecurity-experts-worried-chinese-firms-control-smart-devices/6209815.html)? good luck off the shelf, you may need to [flash it](https://templates.blakadder.com/sinilink_XY-WFUSB.html) (if its supported)

Want more than one device powered from a single power source, you will need a powered hub and multiple other devices, or multiple power sources, this effectively combines 5 [sinilinks'](https://www.aliexpress.com/w/wholesale-TZT-sinilink-USB.html?spm=a2g0o.productlist.search.0) into a single unit.

It has been designed to power low current devices, up to 500mA per port, but is flexible. The fuses in the listed BOM are rated for 200mA continuous and can trip on the way to 500mA. If you need the full 500mA per port, fit the 750mA fuse instead (see Options below)

500mA was chosen as a default, as a 5v 2.5A/3A powesupply is very common and affordable (you probably already have one!) and this was intended to switch very low current devices (think, lights, IoT devices, etc)

For more information on USB power draw:

https://en.wikipedia.org/wiki/USB_hardware#Allowable_current_draw

Note, this does not identify itself as a PD or Battery Charging (BC) Device! (yet), technically each port should be limited to 100mA in its current design, but taking some liberties here!

# BOM

[Bill Of Materials](./USBPowerBlock_BOM.csv)

|Reference            |Value                    |Datasheet                                                                                                              |Qty                                                      |Product_Link|
|---------------------|-------------------------|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|------------|
|C1,C3,C4,C6          |0.1UF-0805-25V-_+80_-20%_|https://www.lcsc.com/datasheet/lcsc_datasheet_2304140030_TORCH-CT41G-0805-2X1-50V-0-1-F-K-N_C126469.pdf                |4                                                        |https://www.lcsc.com/product-detail/C126469.html|
|C2,C5                |10UF-0805-16V-10%        |https://www.lcsc.com/datasheet/C1713.pdf|2                                                        |https://www.lcsc.com/product-detail/C1713.html|
|D1 |Blue |https://www.lcsc.com/datasheet/C965817.pdf|1  |https://www.lcsc.com/product-detail/C965817.html|
|D2 |Green|https://wmsc.lcsc.com/wmsc/upload/file/pdf/v2/lcsc/2410121920_Lite-On-LTST-C170KGKT_C98221.pdf  |1  |https://www.lcsc.com/product-detail/C98221.html|
|D3 |Red  |https://wmsc.lcsc.com/wmsc/upload/file/pdf/v2/lcsc/2504101957_XINGLIGHT-XL-2012SURC_C965812.pdf |1  |https://www.lcsc.com/product-detail/C965812.html|
|F1,F2,F3,F4,F5       |JK-SMD0805-020-30V       |https://www.lcsc.com/datasheet/lcsc_datasheet_2007081813_Jinrui-Electronic-Materials-Co--JK-SMD0805-020-30V_C516070.pdf|5                                                        |https://www.lcsc.com/product-detail/C516070.html|
|J1,J2,J3,J4,J5       |USB_A                    | Vertical USB-A                                                                                                                      |5                                                        |https://www.aliexpress.com/item/1005005865561469.html or https://www.lcsc.com/product-detail/C456015.html|
|J6 |IO   |1.27mm pitch pin header, single row, 1x5 pins (only needed for flashing)|1  |https://www.aliexpress.com/item/4000979931385.html|
|J7                   |Power_In                 | XH2.5                                                                                                                      |1                                                        |https://www.aliexpress.com/item/1005003137518807.html|
|Q1,Q2,Q3,Q4,Q5       |LMAK15N10                |https://www.lcsc.com/datasheet/lcsc_datasheet_2504180925_VBsemi-Elec-ME15N10-VB_C710010.pdf                            |5                                                        |https://www.lcsc.com/product-detail/C710010.html|
|R1,R3,R4,R5,R7,R9,R11,R15,R16|10KOHM-0805-1_10W-1%     |https://www.lcsc.com/datasheet/lcsc_datasheet_2410121912_TyoHM-RMC080510K5-N_C269724.pdf                               |9                                                        |https://www.lcsc.com/product-detail/C269724.html|
|R2,R6,R8,R10,R12     |100R                     |https://www.lcsc.com/datasheet/lcsc_datasheet_2411221126_UNI-ROYAL-Uniroyal-Elec-0805W8F1000T5E_C17408.pdf             |5                                                        |https://www.lcsc.com/product-detail/C17408.html|
|R13,R17|68OHM-0805-1_10W-1%|https://www.lcsc.com/datasheet/C17802.pdf|2  |https://www.lcsc.com/product-detail/C17802.html|
|R14    |470OHM-0805-1_10W-1%|https://www.lcsc.com/datasheet/C17710.pdf|1  |https://www.lcsc.com/product-detail/C17710.html|
|U1                   |ESP-WROOM-02             |https://www.espressif.com/sites/default/files/documentation/0c-esp-wroom-02_datasheet_en.pdf                           |1                                                        |https://www.lcsc.com/product-detail/C529584.html|
|U2                   |AMS1117-3.3              |http://www.advanced-monolithic.com/pdf/ds1117.pdf                                                                      |1                                                        |https://www.lcsc.com/product-detail/C2992570.html|

Misc Components:

| Product | Example Link | Qty |
| ------- | -------------| --- |
| 5V 2.5A (min) Power Supply with a 5.5x2.1mm plug, 3A if you want the full 500mA on all 5 ports. See the note below | https://www.wagneronline.com.au/5-volt-3a-switch-mode/power-supplies/power-lighting/smp5v-3a-21r-35234/10297/pd/ | 1 |
| Power Socket 5.5x2.1mm. The link has both 2.1mm and 2.5mm, see the note below | https://www.aliexpress.com/item/1005002601060281.html | 1 |
| 2-wire USB-C Power Socket (optional, use instead of the 5.5x2.1mm socket, see [Options](#i-want-usb-c-power-input)) | https://www.aliexpress.com/item/1005005398071574.html | 1 |
| Hook Up Wire ~24AWG | https://www.aliexpress.com/item/1005007278251470.html | 1x Length Red <br> 1x Length Black |
| PCB | [Here](./USBPowerBlock/gerber) | 1 |
| Case | [Here](./Case) | 1 |
| Flexy Pins | https://core-electronics.com.au/flexypin-pack-of-100.html | 18 |

**Note:** the centre pin size of the power supply plug and the power socket must match. Use 2.1mm for both, or 2.5mm for both. They look almost the same, so check before you order.

# Options

## I want more current! 

- Swap out your power adaptor for something that can supply your desired current along with approx (at least) ~250mA for the ESP
- Replace F1-F5 with a suitable current rating; 0805 package self healing fuse

| Fuse | Continuous (hold) | Trips at | Use for |
| ---- | ----------------- | -------- | ------- |
| [C516070](https://www.lcsc.com/product-detail/C516070.html) (listed BOM) | 200mA | 500mA | Low current devices. It can work above 200mA, but may trip before 500mA, especially when warm |
| [C369151](https://www.lcsc.com/product-detail/C369151.html) | 750mA | 1.5A | **Recommended for the full 500mA per port** |
| [C2830234](https://www.lcsc.com/product-detail/C2830234.html) | 1.1A | 2.2A | Higher current devices |

The hold current is what the fuse can carry all the time. The trip current is where it will switch off.

The MOSFETs have a rated capacity of approx 15A each. They will not reach this here, as the ESP only drives them at 3.3V and the 15A rating needs a higher gate voltage. Test and check for heat before you use higher currents.

## I don't need switched outputs but want like 5 powered USB ports

- leave all components out except J1-J5 + J7
- leave F1-F5 in (and up-rate the fuse value, see above) or replace with 0805 0 Ohm links (https://www.lcsc.com/product-detail/C96345.html)
- solder JP1-JP5
- ensure your power adaptor has enough current

# PCB

Gerber files are available to have printed

- https://www.pcbway.com/
- https://jlcpcb.com/

# 3D Printed Case

STL's are available in this repo to print or have printed

- https://www.pcbway.com/rapid-prototyping/manufacture/?type=2
- https://jlc3dp.com/?source=JLCPCB-top-productbar

# Assembly

See the [Assembly guide](./Assembly/README.md) for step-by-step instructions with photos

# Tasmota

The ESP module needs Tasmota on it. A new module from a parts supplier (including the one in the BOM) will normally **not** have Tasmota, so flash it first, see [ESP Flash](./ESP%20Flash.MD).

Once it is flashed, connect it to your wifi, then use the following template code to enable

`{"NAME":"USBPowerBlock","ARCH":"ESP8266","GPIO":[0,0,0,0,224,225,0,0,226,227,228,0,288,0],"FLAG":0,"BASE":18}`

You can alter your device name and each output name here.

To integrate into Home Assistant, configure your MQTT settings, more information at https://tasmota.github.io

To flash the module you can use the headers next to USB1 to interface with the serial pins on the module to flash, these are 1.27mm pitch headers, and you will need a USB to Serial adaptor OR an ESP wired to serial flash (see [ESP Flash](./ESP%20Flash.MD))

If you dont want to solder a header pin then something like [this](https://www.aliexpress.com/item/1005013230056440.html) may be suitable, ensure it is a 1.27 pitch 5 pin, or go for a 6 pin if you want it to be flexible for a sinilink and dont use one of the end pogo pins! Sinilink shares the same 1.27mm pitch.

## I want USB-C power input

You can use a [2-wire USB-C socket](https://www.aliexpress.com/item/1005005398071574.html) (option 2P-A) instead of the 5.5x2.1mm power socket.

1. Print the USB-C version of the case bottom, see the [Case guide](./Case/Readme.md#which-bottom-do-i-need).
2. Push the socket into the slot from the outside until it clips in.
3. Fit the 2-pin XH plug for J7 to the wires: red to `5V`, black to `GND`. Check the polarity with a multimeter before you connect the board.
4. Use a 5V USB power supply that can deliver enough current for your devices, see the parts list above.

The socket has only two wires, power and ground. Use a USB-A to USB-C cable. A USB-C to USB-C cable may not give any power with this type of socket.

This is for power input only. The 5 outputs are still USB-A.

## I want dimmer LEDs

The blue (D1) and red (D3) LEDs are bright. To make them dimmer, swap R13 (blue) and R17 (red) from 68 ohm to **470 ohm**. Use the same 0805 size. This is the same part as R14 in the [BOM](#bom).

## I want a single switch to control all 5 USB ports

USB port 1 becomes the main switch, and ports 2 to 5 follow it.

1. Set up the template above first. Keep the 5 different relay numbers. If you give them all the same number, only one port will work.
2. In the Tasmota web page, open **Tools** > **Console** (**Consoles** > **Console** on older versions).
3. Paste this line and press Enter:

   `Rule1 ON Power1#state DO Backlog Power2 %value%; Power3 %value%; Power4 %value%; Power5 %value% ENDON`

4. Paste this line and press Enter to turn the rule on:

   `Rule1 1`

5. Turn port 1 on, then off. All 5 ports should do the same, one after the other.

6. Optional: rename the first button so it is clear which one is the main switch. Paste this line and press Enter:

   `WebButton1 ALL USB`

The Tasmota web page will still show 5 buttons. Tasmota shows a button for every relay, and we did not find a setting to hide them. You can still switch ports 2 to 5 on their own.

### Home Assistant

If you want to see only one switch, use Home Assistant. Choose one of these:

- **With the rule above:** add only the port 1 switch to your dashboard. It controls all 5 ports.
- **Without the rule:** group the 5 switches in Home Assistant. You do not need to change anything in Tasmota.
  1. Go to **Settings** > **Devices & services** > **Helpers**.
  2. Select **Create helper** > **Group** > **Switch group**.
  3. Give it a name, add the 5 USB switches, then save it.
  4. Add the new switch to your dashboard.

### Go back to 5 separate switches

1. Open the Tasmota console again.
2. Paste this line and press Enter to turn the rule off:

   `Rule1 0`

3. Paste this line and press Enter to delete the rule. The single `"` is correct:

   `Rule1 "`

4. If you renamed the first button, paste this line and press Enter to go back to the default name:

   `WebButton1 "`

5. Turn port 1 on, then off. Only port 1 should change.

# What Next?

Some notes on desired features! (maybe, but probably not)

- Power from a 12V supply?
- Increased power outputs and PD/BC support?
- Compliant USB-C PD Power Source 
- ~~Completed photos~~
- Flexypin-less design?
- ESP32-C3-WROOM design (ESP-WROOM-02 is EOL) with and without FlexyPin

# AI Usage

This project is designed by a person. AI helped with some of the documentation.

| Item | Made by |
| ---- | ------- |
| Schematic, PCB and Gerber files | monty124 |
| 3D printed case, except the lids | monty124 |
| [Gerber folder Readme](./USBPowerBlock/gerber/README.md) | AI, at monty124's direction |
| Case lids, renders and [Case Readme](./Case/Readme.md) | AI, from monty124's original lid design and test prints |
| Photos | monty124 |
| This README, except the items below | monty124 |
| [Assembly guide](./Assembly/README.md) text | AI, from monty124's photos, design files and instructions |
| [ESP Flash](./ESP%20Flash.MD) text and wiring diagram | AI, from monty124's design files |
| USB-C power input, Dimmer LEDs, Single switch, AI Usage and License sections of this README, the fuse table, and corrections to ratings, flashing notes and part links | AI, at monty124's direction |

The AI used was Claude Opus 5.6 (Anthropic), with Claude Code.

monty124 built the board and confirmed that it works.

# License

Copyright (c) 2025-2026 monty124

This project is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](./License) (CC BY-NC-SA 4.0).

- You can copy, change and share this project for non-commercial purposes.
- You must give credit to monty124, link to the licence, and say if you made changes.
- If you share a changed version, you must use the same licence.
- **Commercial use is not allowed.** This includes selling boards or kits made from these files. Contact me first if you want to do this.
- There is no warranty.

This is a summary only. The licence text applies.

Some component symbols, footprints and 3D models come from other sources and keep their own licences.
