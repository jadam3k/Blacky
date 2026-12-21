# Blacky journal :P

I wanted a small 12 V controller for a motor with just three wires. I also wanted to try different ways to control it, so I kept PWM, UART and CAN on the board.

The circuit pictures below are details from the finished schematic. The PCB pictures come from saved versions of the layout.

## Picking the controller

The first choice was how much to fit on one chip. The STSPIN32G4 has an STM32 and a gate driver inside. That leaves six MOSFETs outside the chip, two for each motor phase.

Finding the parts took an extra step. EasyEDA stopped the import after 24 parts. The 18 µH inductor had a part number but no symbol or footprint in the import library. L1 now uses a footprint from the local Blacky library.

[Parts list](BOM.csv)

**Time spent** 1 h 30 min

## From 12 V to the logic supply

I started at J1. The input goes through a 5 A fuse. D2 and the two 220 µF capacitors sit across the supply after the fuse.

![J1, fuse, TVS diode and input capacitors](media/journal/details/input.png)

There are two more voltages to keep track of. L1, D1 and C13 are part of the 8 V supply. The logic runs at 3.3 V. I put its capacitors together on the drawing so the values are easy to check.

![8 V converter and 3.3 V capacitors](media/journal/details/rails.png)

**Time spent** 15 min

## One motor phase

Here is phase U. Q1 connects the motor wire to VM. Q2 connects it to the 5 mΩ resistor R1. The circuit below R1 sends the current reading to the first op-amp in U1.

![Phase U and its current measurement circuit](media/journal/details/phase.png)

V and W use the same circuit. Keeping the parts in the same order makes it easier to spot a wrong label when comparing the three phases.

**Time spent** 20 min

## What the MCU reads

The supply can reach 12 V, so it needs a divider before the ADC. R29 and R30 bring 12 V down to about 2.11 V. RT1 is for temperature. The last pair of resistors sets the SCREF voltage.

![Bus voltage, thermistor and SCREF](media/journal/details/sensing.png)

**Time spent** 1 h

## Clock and programming

The 16 MHz crystal uses two 12 pF capacitors. Reset and BOOT0 sit next to it on the sheet.

![Clock, reset and boot circuits](media/journal/details/clock.png)

The programming pins are split across two headers. SWDIO is on J6, but the clock and reset are on J7. I added the pin order under both connectors.

![J6 and J7 pin order](media/journal/details/debug.png)

**Time spent** 20 min

## Three ways to connect

J4 is for serial data. J5 takes a PWM signal. They look similar, but pin 2 is RX on J4 and ground on J5.

![UART and PWM headers](media/journal/details/serial.png)

CAN needs a transceiver, so J3 goes through U2. The cross on R38 means it is left off by default. It is an option for the end of the bus.

![CAN transceiver and optional termination](media/journal/details/can.png)

**Time spent** 40 min

## Checking the complete schematic

The first drawing had a lot of empty space around the symbols. In this version the power circuits are on the left, U1 is in the middle and the three motor phases line up on the right.

![STSPIN32G4 pin assignments](media/journal/details/controller.png)

The first ERC run on a copy gave 10 warnings. The copy was missing the footprint table and the local Blacky footprints. After adding them back, ERC showed zero errors and zero warnings with the project settings.

![Complete Blacky schematic](media/journal/details/full.png)

[Open the PDF](media/BlackyPCB-schematic.pdf) · [ERC report](Boards/BlackyPCB/docs/ERC.txt)

**Time spent** 1 h

## First placement

The board is 55 × 46 mm. The power cable comes in at the top and the three motor wires leave on the right. That gave the six MOSFETs a place close to J2. The small headers fit along the left and bottom edges.

![First saved layout before routing](media/journal/details/placement.png)

**Time spent** 1 h 30 min

## Making room around U1

The tight spot was the right side of U1. In the first layout C9, C10 and C11 formed a straight column. Moving C9 up, turning C10 by 90 degrees and moving C11 down opened space between them. C17 also moved to the right, just above U1.

| First placement | After moving the capacitors |
| --- | --- |
| ![First U1 placement](media/journal/details/before.png) | ![Updated U1 placement](media/journal/details/after.png) |

**Time spent** 15 min

## Front copper

The short gate tracks and the wide paths to the motor share the top layer. The biggest change between these two saved layouts is around J2. The rows of small holes are vias that join copper on different layers.

| First routed version | Final phase connections |
| --- | --- |
| ![Earlier phase routing](media/journal/details/front-draft.png) | ![Updated phase routing](media/journal/details/front.png) |

**Time spent** 2 h

## Inside the board

These are the two inner layers of the finished board. The ground plane covers almost the whole board. On the power layer, the split between VM and 3.3 V bends around the controller. A few signals also pass through this area.

| L2 · Ground | L3 · Power and signals |
| --- | --- |
| ![In1.Cu ground plane](media/journal/details/ground.png) | ![In2.Cu power areas](media/journal/details/power.png) |

**Time spent** 25 min

## Back copper

The longer signal tracks run around the left side and under U1. On the right, the three blue areas at J2 line up with the rows of vias on the front.

![Bottom layer viewed from above](media/journal/details/back.png)

**Time spent** 30 min

## Final check

The earlier routed file had 144 vias. The last one has 317. The board outline stayed the same.

![Top layer of the finished layout](media/journal/details/top.png)

KiCad found no unconnected pads or differences between the board and the schematic. The [DRC report](Boards/BlackyPCB/docs/DRC.txt) lists the checks that were turned off.

![Blacky in the 3D viewer](media/journal/14-finished-angle.png)

| Front | Back |
| --- | --- |
| ![Front render](media/journal/13-finished-top.png) | ![Back render](media/journal/15-finished-back.png) |

**Time spent** 1 h

---


**Total time logged** 10 h 45 min
