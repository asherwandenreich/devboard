# Devboard notes

An ESP32 board with Wi-Fi, a small screen for GIFs and download progress, and a USB hub for my mouse and keyboard receivers.

![The board with every main part labeled](images/board.png)

## What I actually need to remember

1. Power needs a full loop: 5V in, GND back out.
2. A capacitor goes from a power pin to GND. It isn't a wire.
3. Labels only connect if the names match exactly.
4. Looking connected in KiCad doesn't mean it's connected. Run ERC.
5. Save in BOTH editors, schematic and PCB.

I don't need to memorize pin numbers, resistor values, or part names. That's what datasheets are for.

## How the board works

![Block diagram of power and USB data](images/map.png)

Orange is power, blue is data. 5V comes in from my Mac and the regulator drops it to 3.3V for the ESP32. The USB-A ports and the hub chip run on the 5V directly.

The hub is there because a USB data line can only go to one thing at a time. It's like a network switch with one uplink: my Mac plugs into one side, and the mouse, keyboard, and ESP32 all share the other.

## Electricity

- Voltage (V) is how hard it's being pushed, like water pressure
- Current (A) is how much is flowing
- Resistance (Ω) is how narrow the pipe is
- GND is the way back, and it counts as 0V. "5V" just means 5V higher than GND.

![A full loop works, a missing GND doesn't](images/loop.png)

I had the picture on the right at first. The USB-C ground pins weren't connected to the rest of GND, so the board would've just been dead.

## USB-C and the two 5.1k resistors

USB-C chargers don't send 5V until they know something is plugged in. They check by reading the voltage on a pin called CC.

![What the charger reads with and without the resistor](images/cc.png)

The math: 5V × 5.1 / (56 + 5.1) = about 0.4V. Two resistors splitting a voltage like this is called a voltage divider.

- There are two CC pins because the cable can go in either way, so each one gets its own resistor (R1 and R2)
- D+ and D- are the data wires. They show up twice on the connector for the same reason, so the matching ones get tied together.

Here's the real thing in my schematic, USB-C on the left and the regulator on the right:

![USB-C port and regulator from my schematic](images/sch-power.png)

## Regulator (U1)

It's like the power supply in a PC: one voltage comes in, and the voltage the parts actually need comes out. Here that's 5V in and 3.3V out, because 5V would fry the ESP32.

I swapped the first one out because it could only do about 200mA, and Wi-Fi can spike to around 500mA. The AP2112K does 600mA.

## Capacitors

A capacitor is a tiny energy tank. When a chip suddenly wants more power, the capacitor covers it until the supply catches up.

![Right and wrong way to wire a capacitor](images/cap.png)

- It doesn't short 3.3V to GND because there's a gap inside, so steady current can't get through
- Big ones (10uF) handle slow dips, small ones (100nF) handle fast spikes. The ESP32 gets one of each.
- They go as close to the chip's power pin as possible

## ESP32 (U2)

It's a module, so the chip, storage, crystal, and antenna are already inside. I picked it because the RP2040 and STM32F103 don't have Wi-Fi.

- SW1 is reset. It pulls the EN (enable) pin to GND, which turns the chip off until I let go.
- SW2 is boot. Hold it while resetting to force the ESP32 to accept new code, in case bad code locks me out.
- IO0, IO3, IO45, and IO46 get read at startup to pick how it boots (kinda like BIOS settings), so I don't plug anything into them
- IO pins are 3.3V only. Never put 5V into one.

## USB hub (U3) and crystal (Y1)

<img src="images/sch-hub.png" width="560" alt="USB hub and crystal from my schematic">

- USB_D+ and USB_D- on the left go to my Mac. The pairs on the right go to the ESP32 and the two USB-A ports. Port 4 is unused, so it gets X's.
- The crystal vibrates at exactly 12MHz, like a metronome. USB needs timing that precise.
- C6 and C7 go from each side of the crystal to GND. I had them at 1uF, which was about 50,000 times too big. They're 20pF for now, and the real value depends on which crystal I buy.

## Reading a schematic

J = connector, R = resistor, C = capacitor, U = chip, SW = button, Y = crystal.

![Matching labels connect, a label by itself doesn't](images/labels.png)

GND, +3V3, and VBUS (USB's 5V) work the same way. Every GND symbol is secretly one big wire.

## Symbol vs footprint

![Symbol, footprint, and real part](images/parts.png)

- A pad is bare copper that a part gets soldered to. A footprint is all the pads for one part.
- Pin 1 on the symbol has to be pad 1 on the footprint, or the board is wired wrong even if the schematic is perfect
- The footprint has to match the exact part I buy, so check the datasheet before ordering
- 0805 is just a size, 2.0 × 1.25mm. Small, but I can still solder it by hand.

## Pin headers (J2 and J3)

![Male pins and a female socket](images/headers.png)

Both kinds fit the same holes, so I can decide when I buy parts.

J2 is in the same order as the Waveshare 1.69" screen:

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Goes to | 3.3V | GND | IO11 | IO12 | IO10 | IO9 | IO8 | IO7 |
| Screen calls it | VCC | GND | DIN | CLK | CS | DC | RST | BL |

J3 is for whatever I want to plug in later:

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Goes to | GND | 3.3V | IO1 | IO2 | IO4 | IO5 | IO6 |

## KiCad cheat sheet

| Key | Does |
|---|---|
| A | add a part |
| P | add a power symbol |
| W | draw a wire |
| L | add a label |
| Q | put an X on an unused pin |
| E | edit a part |

ERC checks the schematic and DRC checks the board. Both are under Inspect.

| ERC says | Do this |
|---|---|
| Pin not connected | wire it, or press Q if it's unused |
| Input Power pin not driven | add a PWR_FLAG to that power line |
| Label connected to only one pin | add the same label on the other end |
| Unconnected wire endpoint | drag it onto the pin, or delete it |

Stuff that got me:

- KiCad was open for a week and I never saved. File > Local History had all of it.
- Change Symbol keeps the old part name. Fix the Value too, or I'll order the wrong chip.
- Two parts can't share a name. I had two J2s and KiCad merged them.
- Push before switching computers, pull before starting. KiCad files don't merge well.

## Where I'm at (Dec 15)

- [x] Schematic, 0 ERC errors
- [x] Parts placed
- [x] USB data lines and crystal routed
- [ ] Everything else: GND, 5V, 3.3V, buttons, CC resistors, and the header pins. DRC says 72 connections left, and half of them are GND.
- [ ] 0 DRC errors, then order it
