# Blacky BLDC Motor Controller

Blacky is a small 12 V controller for three-phase BLDC motors. The idea was to make a board that works with different motors and is easy to connect to other devices.

The board is 55 × 46 mm and has four copper layers. It uses the STSPIN32G4 and has CAN, UART and a PWM input. The design target is 5 A RMS per phase.

| Front | Back |
| --- | --- |
| ![Blacky PCB](media/Blacky-3D.png) | ![Back of the PCB](media/Blacky-back.png) |

## PCB layers

| L1 · F.Cu | L2 · In1.Cu |
| --- | --- |
| ![Front copper](media/BlackyPCB-F_Cu.svg) | ![Ground plane](media/BlackyPCB-In1_Cu.svg) |
| **L3 · In2.Cu** | **L4 · B.Cu** |
| ![Power and signals](media/BlackyPCB-In2_Cu.svg) | ![Back copper](media/BlackyPCB-B_Cu.svg) |

## Schematic

![Blacky schematic](media/BlackyPCB.svg)

[KiCad project](Boards/BlackyPCB/BlackyPCB.kicad_pro) · [Schematic PDF](media/BlackyPCB-schematic.pdf) · [BOM](BOM.csv) · [Gerbers](Boards/BlackyPCB/production/BlackyPCB.zip) · [DRC report](Boards/BlackyPCB/docs/DRC.txt)

## How it works

Six MOSFETs control the three motor phases. Three shunt resistors help the STSPIN32G4 measure the current. The motor connects to the three screw terminals on the right. Power comes in through J1. The other connectors are for control and programming.

## About this project

I used AI to help with English translations and finding components.
