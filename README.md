# Blacky

Blacky is a compact 12 V controller for three-wire brushless motors. I designed the 55 × 46 mm board around the STSPIN32G4 and brought out CAN, UART and a PWM command input so it can fit into different projects without changing the wiring on the power side.

| Component side | Back |
| --- | --- |
| ![Blacky](media/Blacky-3D.png) | ![Back of Blacky](media/Blacky-back.png) |

## PCB layers

| L1 · F.Cu | L2 · In1.Cu |
| --- | --- |
| ![Front copper](media/BlackyPCB-F_Cu.svg) | ![Ground plane](media/BlackyPCB-In1_Cu.svg) |
| **L3 · In2.Cu** | **L4 · B.Cu** |
| ![Inner copper](media/BlackyPCB-In2_Cu.svg) | ![Back copper](media/BlackyPCB-B_Cu.svg) |

## Schematic

![Blacky schematic](media/BlackyPCB.svg)

[KiCad project](Boards/BlackyPCB/BlackyPCB.kicad_pro) · [Schematic PDF](media/BlackyPCB-schematic.pdf) · [BOM](BOM.csv) · [Gerbers](Boards/BlackyPCB/production/BlackyPCB.zip) · [DRC](Boards/BlackyPCB/docs/DRC.txt)

## How it works

The DC input feeds three MOSFET half bridges. A shunt at the bottom of each bridge measures phase current. The STSPIN32G4 combines the gate driver and an STM32G4 microcontroller. The bottom edge carries SWD for programming. The left edge carries CAN, UART and PWM, and the motor connects to the three screw terminals on the right.
