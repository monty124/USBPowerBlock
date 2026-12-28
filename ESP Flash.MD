# ESP Flash

*USBPowerBlock · ESP-WROOM-02 · header J6 · Tasmota*

An ESP32 DevKit V1 as the USB-serial adapter for the ESP-WROOM-02 on the USBPowerBlock. The DevKit's own ESP32 is held in reset, so its USB-serial chip and 3.3 V regulator drive header J6 directly. One button on IO0 selects flash mode.

![Schematic: ESP32 DevKit V1 with EN tied to ground. Its 3V3, RX0, TX0 and GND connect straight to USBPowerBlock header J6 pin 1 3V3, pin 2 RXD, pin 3 TXD and pin 5 GND. A push button connects J6 pin 4 IO0 to ground.](./ESP%20Flash.svg)

Four wires run from the DevKit to J6, plus the EN tie on the DevKit itself. TX and RX run straight through because the DevKit's labels are from the ESP32's side and the USB chip already crosses them. SW1 shorts IO0 to ground; R4 on the USBPowerBlock pulls it back up when released. J6 has no reset pin, so the ESP-WROOM-02 is reset by cycling its power.

> [!WARNING]
> **Before plugging in**
>
> - Disconnect the 5 V supply from J7 whenever the DevKit is connected, so the two 3.3 V regulators don't feed each other.
> - J6 is a 1.27 mm pitch header beside USB1. Match each wire to the silkscreen labels: 3V3, RXD, TXD, IO0, GND.

## Wire list

| DevKit | J6 | Note |
|---|---|---|
| 3V3 | 1 3V3 | From the DevKit's AMS1117. Never the 5V/VIN pin |
| RX0 | 2 RXD | Straight, not crossed |
| TX0 | 3 TXD | Straight, not crossed |
| SW1 | 4 IO0 ↔ GND | Momentary push button |
| GND | 5 GND | Common ground for everything |
| EN | DevKit GND | Solder or permanent jumper. The DevKit's own EN button stops doing anything |

## Flashing

1. **Flash mode:** with the DevKit's USB unplugged, hold SW1 BOOT, plug the USB in, then release BOOT.
2. Flash with the Tasmota web installer, or run esptool with `--before no-reset --after no-reset`. Neither can reset the ESP-WROOM-02 through J6.
3. To retry a failed connection, unplug the USB and repeat step 1.
4. After flashing, unplug the USB and plug it back in without touching SW1 to boot the new firmware.

---

## About this page

**AI-generated:** the text and the wiring diagram on this page were made by Claude Opus 5.6 (Anthropic), using Claude Code. The J6 connections come from the USBPowerBlock schematic and PCB files, which are the original work of monty124.

AI can make mistakes. Check each connection against the [schematic](./USBPowerBlock.pdf) before you connect power.
