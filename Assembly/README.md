# USBPowerBlock assembly

This guide shows you how to build the USBPowerBlock. You need basic soldering skills. You do not need to know the parts by sight, because each section tells you what the part looks like.

## Choose your version

| Version | What it does | Do these parts |
|---|---|---|
| **Always-on** | All five USB sockets have power all the time. No Wi-Fi. | 1 to 4 |
| **Switched** | Tasmota turns each USB socket on or off. | 2, 3 and 5 to 10 |

> [!IMPORTANT]
> The jumpers JP1 to JP5 make a USB socket always on. Solder them only for the always-on version (Part 1).

## Before you start

### Safety

> [!WARNING]
> - Use a **5 V DC** power supply only. A higher voltage can damage the board and your USB devices.
> - The board has no protection against reversed power. Check the polarity before you connect it (Part 3).
> - Disconnect the power before you solder.
> - Work in a place with good airflow. Wash your hands after you solder.

### Tools

- Soldering iron with a small tip, thin solder and flux
- Fine tweezers
- Multimeter
- Wire cutter and wire stripper
- Crimp tool for JST XH contacts
- Heat gun, for the heat-shrink tube
- Magnifier (helpful)

### Know your parts

The board has a printed label next to each part, for example `R1`. The letter tells you the type of part.

| Label | Part | What it looks like | Direction matters? |
|---|---|---|---|
| R | Resistor | Small black chip with a number on top | No |
| C | Capacitor | Small brown chip with no marking | No |
| F | Resettable fuse | Small dark chip, marked `2` in these photos | No |
| D | LED | Small pale chip with a clear top | **Yes** |
| Q | MOSFET (electronic switch) | Black square, large metal tab, marked `ME15N10` in these photos | Fits one way |
| U2 | 3.3 V regulator | Black rectangle, three legs on one side, wide tab on the other, marked `AMS1117` | Fits one way |
| U1 | Wi-Fi module (ESP-WROOM-02) | Metal cover with a blue antenna end | **Yes** |
| J1 to J5 | USB sockets | Tall metal sockets | Fits one way |
| J7 | Power connector | White, two pins | **Yes** |

Resistor numbers:

| Value | Number on the part | Labels |
|---|---|---|
| 10 kΩ | `1002` or `103` | R1, R3, R4, R5, R7, R9, R11, R15, R16 |
| 100 Ω | `1000` or `101` | R2, R6, R8, R10, R12 |
| 68 Ω | `680` or `68R0` | R13, R17 |
| 470 Ω | `471` or `4700` | R14 |

> [!TIP]
> The 10 µF and 0.1 µF capacitors have no marking and look almost the same. Keep each value in its labelled bag until you need it.

For part numbers and links, see the [parts list](../README.md#bom).

### Top and bottom

- The **top** is the side with the USB sockets.
- The **bottom** is the side with the fuses F1 to F5.

### How to solder a small chip

1. Put flux on both pads.
2. Melt a little solder onto one pad.
3. Hold the part in position with tweezers.
4. Melt the solder on that pad again and move the part into it.
5. Remove the iron. Hold the part still until the solder is solid.
6. Solder the other end.
7. Make sure that both joints are shiny and that no solder touches the next part.

---

## Part 1: Solder the jumpers (always-on version only)

> [!IMPORTANT]
> **Switched version: skip this part.** Leave JP1 to JP5 open and go to Part 2.

Do this first, while the board is empty and the jumpers are easy to reach.

1. Find the jumpers JP1 to JP5 on the top. Each one is two small pads in a printed box, next to Q1 to Q5.
2. Put solder across both pads of each jumper, so that they join.

<img src="./20251019_123642.jpg" width="300" alt="Top of the empty board with solder across the five jumpers next to Q1 to Q5">

---

## Part 2: Make the power cable

**You need:** DC socket (5.5 × 2.1 mm, the centre pin must match your power supply plug) with its nut, red wire, black wire, red and black heat-shrink tube, 2-pin XH plug and two metal contacts.

<img src="./20251019_125116.jpg" width="400" alt="Parts for the power cable: nut, DC socket, white plug, two metal contacts, red and black wire, red and black heat-shrink tube">

> [!NOTE]
> If you use a case, check that the white plug can pass through the socket hole and the nut. If it cannot, put the socket in the case before you fit the plug.

1. Cut one red wire and one black wire. Make them long enough to reach from the case hole to J7.
2. Remove a few millimetres of insulation from each end.
3. Find the tab that connects to the **centre pin** of the DC socket. Use the continuity (beep) setting on your multimeter.
4. Solder the red wire to the centre pin tab.
5. Solder the black wire to the tab for the outer contact.

<img src="./20251019_125226.jpg" width="300" alt="Red and black wires soldered to the two tabs of the DC socket"> <img src="./20251019_125239.jpg" width="400" alt="Close view of the two solder joints on the DC socket">

6. Slide the heat-shrink tube along each wire and over the solder joint. Make sure that no bare metal shows.

<img src="./20251019_125322.jpg" width="400" alt="Heat-shrink tube in position over each solder joint, before heating">

7. Heat the tube until it is tight.

<img src="./20251019_125403.jpg" width="400" alt="Heat-shrink tube after heating, tight on each joint">

8. Crimp a metal contact onto the free end of each wire.

<img src="./20251019_130804.jpg" width="400" alt="Metal contacts crimped onto the red and black wires">

Do not push the contacts into the white plug yet. You do this in Part 3, when you can see the `5V` and `GND` labels on the board.

---

## Part 3: Fit the fuses, USB sockets and power connector

Both versions need these parts.

> [!NOTE]
> The photos in Parts 1 and 3 show an older board. Your board has `V2` printed on it. The part positions are the same.

### Fuses (bottom)

**You need:** F1 to F5.

> [!NOTE]
> The fuses in the parts list carry 200 mA all the time. For the full 500 mA per socket, use the 750 mA fuse. See [the fuse options](../README.md#i-want-more-current).

1. Solder F1 to F5 on the bottom of the board.

<img src="./20251019_123500.jpg" width="300" alt="Bottom of the board with fuses F1 to F5 fitted">

### USB sockets (top)

**You need:** J1 to J5.

> [!TIP]
> For the switched version, you can fit the USB sockets after Part 8. The board stays flat and the small parts are easier to reach. The photos show the sockets fitted first.

1. Put a USB socket in the holes from the top.
2. Turn the board over. Solder one pin only.
3. Make sure that the socket is straight and flat on the board. If it is not, melt the solder and move the socket.
4. Solder the other pins and the two large metal tabs.
5. Do the same for the other sockets.

<img src="./20251019_124036.jpg" width="300" alt="Top of the board with five USB sockets fitted"> <img src="./20251019_124030.jpg" width="300" alt="Bottom of the board with the USB socket pins and tabs soldered">

### Power connector (top)

**You need:** J7.

1. Put J7 in its holes from the top. Match its shape to the photo.
2. Solder both pins on the bottom.

<img src="./20251019_124120.jpg" width="300" alt="White power connector J7 on the top of the board, next to the 5V and GND labels"> <img src="./20251019_124127.jpg" width="250" alt="Bottom of the board with both J7 pins soldered">

### Finish the power cable

1. Hold the white plug above J7 in the direction that it fits.
2. Push the **red** contact into the hole on the `5V` side.
3. Push the **black** contact into the hole on the `GND` side.
4. Pull each wire gently. The contacts must stay in the plug.

<img src="./20251019_130838.jpg" width="400" alt="Power cable connected to J7, with the red wire on the 5V side and the black wire on the GND side">

### Check the power cable

Do this check before you connect the cable to the board.

1. Disconnect the cable from J7.
2. Connect the 5 V power supply to the DC socket.
3. Set the multimeter to DC volts. Put the red probe on the red wire contact and the black probe on the black wire contact.
4. The multimeter must show about **+5 V**. If it shows a minus sign, the wires are reversed. Correct them before you continue.
5. Disconnect the power supply.

---

## Part 4: Test the always-on version

**Switched version: skip this part.** Go to Part 5.

1. With no power connected, measure the resistance between `5V` and `GND` at J7. It must not be close to 0 Ω.
2. Connect the power cable and the power supply.
3. Measure the voltage at each USB socket, or connect a low-cost USB device. Each socket must have about 5 V.

Your always-on version is complete. Do not do the other parts.

If you want a power light, you can also fit R14 and D2 (Part 7).

---

## Part 5: Fit the MOSFETs

A MOSFET is an electronic switch. Each USB socket has one MOSFET and two resistors.

**You need:**

| USB socket | MOSFET (top) | 10 kΩ (top) | 100 Ω (bottom) |
|---|---|---|---|
| J1 | Q1 | R1 | R2 |
| J2 | Q2 | R5 | R6 |
| J3 | Q3 | R7 | R8 |
| J4 | Q4 | R9 | R10 |
| J5 | Q5 | R11 | R12 |

1. Put flux on the large pad and the two small pads for Q1.
2. Put a little solder on one small pad.
3. Put Q1 in position, with the metal tab on the large pad. Solder one leg to hold it.
4. Solder the other leg. The short middle leg does not need solder.
5. Solder the metal tab to the large pad. This pad takes a lot of heat, so hold the iron there for longer.
6. Solder R1 on the top.
7. Turn the board over. Solder R2 on the bottom.

<img src="./20261228_141114.jpg" width="300" alt="Top of the board with MOSFET Q1 and resistor R1 fitted next to USB socket J1"> <img src="./20261228_141139.jpg" width="300" alt="Bottom of the board with resistor R2 fitted">

8. Do the same for the other four sockets. Use the table to find the correct resistors.

The photos show the first set only.

---

## Part 6: Fit the 3.3 V regulator

The regulator changes 5 V to 3.3 V for the Wi-Fi module. All these parts are on the **bottom**.

**You need:** U2, C2 and C5 (10 µF), C3 and C6 (0.1 µF).

1. Put U2 in position, with its wide tab on the large pad.
2. Solder one leg to hold it. Then solder the other two legs and the tab.
3. Make sure that no solder joins the legs together.
4. Solder C2 and C5 (10 µF).
5. Solder C3 and C6 (0.1 µF).

<img src="./20261228_141700.jpg" width="300" alt="Bottom of the board with regulator U2 and capacitors C2, C5 and C6 fitted"> <img src="./20261228_142349.jpg" width="300" alt="The same parts after cleaning">

C3 is not fitted yet in these photos. You can see it in Part 8.

6. Measure the resistance between `5V` and `GND` at J7. It must not be close to 0 Ω.

---

## Part 7: Fit the LEDs and test the power

**You need:**

| LED (top) | Colour | Resistor | Meaning |
|---|---|---|---|
| D2 (`5V`) | Green | R14, 470 Ω (top) | The board has 5 V |
| D1 (`3V3`) | Blue | R13, 68 Ω (top) | The regulator works |
| D3 (`OK`) | Red | R17, 68 Ω (**bottom**) | Controlled by the Wi-Fi module |

> [!IMPORTANT]
> An LED works in one direction only. Check the direction before you solder it.

1. Find the small **colour mark** at one end of the LED. It is green on the LEDs in these photos. This is the negative end (cathode).
2. Look at the printed box on the board. One end is **closed** by a line. The other end is **open**.
3. Put the colour mark at the **closed** end of the box.

<img src="./LED_direction_D1.jpg" width="300" alt="Close view of D1: the green marks on the LED are at the closed end of the printed box"> <img src="./LED_direction_D3.jpg" width="300" alt="Close view of D3: the green marks on the LED are at the closed end of the printed box">

If you cannot see a mark, use the diode setting on your multimeter. When the LED lights, the black probe is on the negative end.

### 5 V light

1. Solder R14 and D2.
2. Connect the power. D2 must be green.
3. Disconnect the power.

<img src="./20261228_142317.jpg" width="300" alt="D2 and R14 fitted, power off"> <img src="./20261228_142323.jpg" width="300" alt="D2 lit green with the power on">

### 3.3 V light

1. Solder R13 and D1.
2. Connect the power. D1 must be blue and D2 must be green.
3. Disconnect the power.

<img src="./20261228_142708.jpg" width="300" alt="D1 and R13 fitted, power off"> <img src="./20261228_142714.jpg" width="300" alt="D1 lit blue and D2 lit green with the power on">

> [!WARNING]
> If D1 does not light, find the fault before you fit the Wi-Fi module. Look at the direction of D1 and the joints on U2.

### Status light

1. Solder D3 on the top.
2. Solder R17 on the bottom.

D3 does not light yet. It needs the Wi-Fi module.

<img src="./20261228_143141.jpg" width="300" alt="Top of the board with all three LEDs fitted">

---

## Part 8: Fit the parts for the Wi-Fi module

All these parts are on the **bottom**.

**You need:** R3, R4, R15 and R16 (10 kΩ), C1 and C4 (0.1 µF).

1. Solder R3, R4, R15 and R16.
2. Solder C1 and C4.
3. Compare your board with the photo. Make sure that every part is there and that no solder joins two parts.

<img src="./20261228_143657.jpg" width="300" alt="Bottom of the board with all resistors and capacitors around the Wi-Fi module fitted">

---

## Part 9: Fit the Flexy Pins

Flexy Pins are thin gold spring wires. They hold the Wi-Fi module, so you can remove it without soldering.

**You need:** 18 Flexy Pins, 9 for each side of the module.

Each position has two holes: a small round hole near the outside, and a long slot near the centre.

1. Work from the **bottom** of the board. Put one end of the pin in the round hole.
2. Put the other end through the long slot. The loop stays on the bottom and the free end comes out on the top.

<img src="./20261228_143900.jpg" width="300" alt="Bottom of the board with the first Flexy Pin: one end in the round hole, the other end through the slot"> <img src="./20261228_143912.jpg" width="300" alt="Top of the board with the free end of the first pin coming out of the slot">

3. Make sure that the pin is straight and matches the photos.
4. Solder the pin in the **round hole only**.

> [!IMPORTANT]
> Do not put solder in the long slot. The free end must move like a spring.

<img src="./20261228_143947.jpg" width="300" alt="Top of the board with the first pin soldered in the round hole"> <img src="./20261228_144027.jpg" width="300" alt="Bottom of the board with the first pin soldered">

5. Fit the other 17 pins. Keep them all at the same height and angle.
6. Make sure that no pin or solder touches the next one. Use the continuity setting on your multimeter if you are not sure.

<img src="./20261228_145204.jpg" width="300" alt="Bottom of the board with both rows of Flexy Pins fitted"> <img src="./20261228_145211.jpg" width="300" alt="Top of the board with both rows of Flexy Pins fitted">

---

## Part 10: Fit the Wi-Fi module and test

**You need:** U1.

1. Disconnect the power.
2. Hold the module with the metal cover up. Point the blue antenna end at the end of the board, away from the USB sockets. It must match the printed outline.
3. Put the module between the two rows of pins. Push it down gently and evenly.
4. Make sure that each pin touches one gold contact on the edge of the module. Do not solder the module.

<img src="./20261228_145312.jpg" width="300" alt="Wi-Fi module held by the Flexy Pins, with the blue antenna at the end of the board">

5. Measure the resistance between `5V` and `GND` at J7 again. It must not be close to 0 Ω.
6. Connect the power. D2 (green) and D1 (blue) must light.
7. Set up Tasmota. See [Tasmota](../README.md#tasmota) in the main guide. If the module is new, flash it first.
8. Turn each USB socket on and off in Tasmota. Measure the voltage at the socket, or use a low-cost USB device.

A new module normally does not have Tasmota on it. To flash it, see [ESP Flash](../ESP%20Flash.MD). You need the J6 connection for this.

---

## If something does not work

| Problem | What to check |
|---|---|
| No lights | Power supply, power cable polarity, J7 joints |
| D2 lights but D1 does not | Direction of D1, R13, joints on U2 |
| D1 and D2 light, but there is no Wi-Fi | Module direction, Flexy Pin contact, Tasmota on the module, R3, R4, R15 and R16 |
| One USB socket never turns on | Its MOSFET, two resistors and fuse |
| One USB socket never turns off | Its jumper (JP1 to JP5) must be open. Then check its 10 kΩ resistor and MOSFET |
| A fuse gets hot or the power drops out | Disconnect the power. Look for solder joins, and check how much current the USB device uses |

---

## About this guide

**AI-generated:** the text of this guide was written by Claude Opus 5.6 (Anthropic), using Claude Code. It is based on the author's photos, PCB design files and instructions.

**Not AI-generated:** the photos. They show real boards, built and photographed by monty124.

**Tested:** monty124 built the board and confirmed that it works.

AI can make mistakes. If something does not match your board, stop and check it against the [schematic](../USBPowerBlock.pdf). Please report errors as an [issue](https://github.com/monty124/USBPowerBlock/issues).
