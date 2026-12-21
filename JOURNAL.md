# Blacky devlog

*Retrospective project notes for December 10–20, 2026. The dates are approximate timeline labels. The hours are estimates for each design task. The pictures come from saved KiCad files and views of the finished board.*

## Devlog #1 — The idea and parts

**December 10, 2026**

I wanted to make a small BLDC controller that I could use in more than one project. The plan was to use 12 V from a normal power supply and a motor with three phase wires.

I chose the STSPIN32G4 because it has an STM32G4 inside and can control all three half bridges. That saves quite a bit of space. I also selected six AON7418 MOSFETs, a CAN transceiver and the smaller parts from LCSC.

Here is the first component sheet in KiCad, before the wires were added.

![First Blacky component sheet](media/journal/01-components.png)

**Estimated time ~2 h**

## Devlog #2 — Power supply

**December 11, 2026**

Time to deal with the power supply. The main input has a 5 A fuse, a TVS diode and two 220 µF capacitors.

The STSPIN32G4 helps here too. It has a buck converter for the 8 V gate supply and an internal 3.3 V regulator for the logic. I added the 18 µH inductor, the diode and the small capacitors around that circuit.

I wanted to keep all of this in one section so it would be easier to check and place on the PCB later.

![Power supply blocks](media/journal/02-power.png)

*Power section from the finished schematic.*

**Estimated time ~2.5 h**

## Devlog #3 — Three phases

**December 12, 2026**

This is the main part of Blacky. Each phase has two N-channel MOSFETs, gate resistors, a bootstrap capacitor and a 5 mΩ shunt.

I used the same circuit for U, V and W. The shunts go to the three OPAMPs inside the controller, which gives the MCU a way to read the current. The design target is 5 A RMS per phase.

There are quite a few small resistors for just three phase outputs. Keeping the same layout for all of them should make routing easier later :)

![One of the three half bridges](media/journal/03-half-bridge.png)

**Estimated time ~3.5 h**

## Devlog #4 — MCU and connectors

**December 14, 2026**

I added a 16 MHz crystal, reset and BOOT0 resistors, and the connections for bus voltage and temperature readings. The STSPIN32G4 has a lot of pins, so I wanted to keep the groups easy to read.

For communication I went with CAN, UART and a PWM input. The CAN uses a SN65HVD230DR. I also added two small SWD headers for programming with an ST-Link.

I like having more than one way to talk to the board. It should make Blacky a little more useful in other projects.

![STSPIN32G4 and analog readings](media/journal/04-controller.png)

![Clock, CAN, UART, PWM and SWD blocks](media/journal/05-interfaces.png)

**Estimated time ~3 h**

## Devlog #5 — Cleaning up the schematic

**December 14, 2026**

The circuit is all on one sheet now. The earlier layout had a lot of free space between the parts, especially around the power and current sense sections. I wanted the three motor phases to look the same and made the section titles shorter.

The full design has 85 components. I also went through the input and output pin names again. It is much easier to find a part now compared to the first component sheet. The current schematic has no ERC errors.

![Complete Blacky schematic](media/journal/06-schematic.png)

[Full schematic in PDF](media/BlackyPCB-schematic.pdf)

**Estimated time ~2 h**

## Devlog #6 — Component placement

**December 15, 2026**

Finally, PCB time. I went with a 55 x 46 mm board and four layers. There are four small mounting holes, and all the parts are on the top.

The power input is at the top and the three motor outputs are on the right. I put the MOSFETs and shunts near these outputs. The MCU is closer to the middle, so the control signals can go to the left edge and the SWD pins can go to the bottom.

Here is the saved placement before routing the tracks. Some of the bigger copper areas are already in place.

![First PCB placement](media/journal/07-placement.png)

**Estimated time ~4.5 h**

## Devlog #7 — A few placement changes

**December 16, 2026**

The first placement was quite compact. U1 needed more space for routing, so I moved a few of the small resistors and capacitors. I changed the position of C17 and moved the bootstrap capacitors C9, C10 and C11.

I also turned a few parts around the crystal and current sense circuits. The goal was to have more space for short traces without making the whole board bigger.

The 55 x 46 mm outline stayed the same.

![Adjusted PCB placement](media/journal/08-placement-update.png)

![Comparison of part positions near U1](media/journal/08-placement-detail.png)

**Estimated time ~2.5 h**

## Devlog #8 — Front copper (L1)

**December 17, 2026**

The front layer is mostly for the power stage, the connections near the MOSFETs and the short traces around the MCU. I wanted to use wide copper areas for the 12 V input and motor phases.

The little tracks around the controller need a lot more care than the big phase copper. The gate driver and buck converter also need short connections.

Here is an earlier routing view, before the last changes to the vias and copper zones.

![Earlier front copper routing](media/journal/09-routing-draft.png)

And here is the front layer in the finished layout.

![Final front copper](media/journal/09-front-copper.png)

**Estimated time ~4 h**

## Devlog #9 — Ground plane (L2)

**December 18, 2026**

The second layer is a ground plane. It is useful for all the small signals around the MCU and the gate driver.

I kept this layer as continuous as possible, with vias going down to it from the top and bottom. It looks pretty simple compared to the front copper, which is exactly what I wanted for this layer.

![Inner ground plane](media/journal/10-ground-plane.png)

**Estimated time ~1.5 h**

## Devlog #10 — Power layer (L3)

**December 19, 2026**

The third layer has copper areas for the motor supply (VM) and the 3.3 V logic supply. This helped free up space around the controller and the bridges.

There are also a few signal traces on this layer. I tried to keep the split between the supply areas simple, so the other layers would still be easy to route.

![Inner power layer](media/journal/11-power-layer.png)

**Estimated time ~2 h**

## Devlog #11 — Back copper (L4)

**December 19, 2026**

The last layer has many of the signal traces, including the current sense lines. I also added extra copper on the back for the phase outputs and the input return.

Some of the stitching vias had to move because they were too close to the signal traces. It was easier to fix those small areas than to move the larger parts again.

This helped fit the remaining signal paths and gave the phase outputs more copper.

![Final back copper](media/journal/12-back-copper.png)

**Estimated time ~3.5 h**

## Devlog #12 — Finished PCB

**December 20, 2026**

Finally, all the routes are in place. The board has 529 track segments, 317 vias and 30 copper zones.

The KiCad checks for the finished board show 0 DRC violations, 0 unconnected pads and 0 differences between the PCB and schematic. I added simple markings for the connectors and the motor phases so it is easier to see what goes where.

I am quite happy with how compact the board turned out. The black solder mask and the white text look pretty good together :)

![Blacky finished board](media/journal/14-finished-angle.png)

| Top | Back |
| --- | --- |
| ![Top view](media/journal/13-finished-top.png) | ![Back view](media/journal/15-finished-back.png) |

**Estimated time ~2 h**

---

**Total estimated design time ~33 h**
