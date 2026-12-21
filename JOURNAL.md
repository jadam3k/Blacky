# Blacky devlog

*Retrospective notes. The dates are rough stage labels and the times are estimates.*

## December 10 - Getting started

I wanted to make a small BLDC controller for 12 V motors, mostly because it would be nice to have one board I can use in different projects.

I started with the STSPIN32G4. It has an STM32 and a three-phase gate driver inside, which is really useful for a small board. I chose the AON7418 MOSFETs and the other parts from LCSC, then got them into KiCad.

Here are the parts before I connected everything.

![First component sheet](media/journal/01-components.png)

**~1.5 h**

## December 11 - Power supply

I wanted to run this from a normal 12 V supply. I added a fuse, a TVS diode and two 220 µF capacitors on the input.

The STSPIN32G4 already has most of the power supply circuit inside. I just needed to add the parts around the 8 V buck converter and the capacitors for 3.3 V. I went with an 18 µH inductor.

![Power supply schematic](media/journal/02-power.png)

**~2 h**

## December 12 - Motor phases

Now for the actual motor driver.

Each output needs two MOSFETs and I also wanted to measure the current in all three phases. I used 5 mΩ shunts and the OPAMPs in the STSPIN32G4. Most of the work here was getting one phase right and then repeating it for U, V and W.

I'm aiming for 5 A RMS per phase. It will be interesting to see how much current this small board can actually handle.

![One half bridge and its current sense circuit](media/journal/03-half-bridge.png)

**~2.5 h**

## December 14 - The MCU and IO

I added the crystal, reset and BOOT0, as well as voltage and temperature readings.

![Controller schematic](media/journal/04-controller.png)

I also wanted CAN, UART and a PWM input on the board. I used the SN65HVD230 for CAN and left the termination resistor optional. There are two SWD headers for programming with an ST-Link.

Having to think about the pinout while placing so many labels is a bit annoying, but the communication part is fairly simple now :)

<!-- SCREENSHOT: CAN, UART, PWM and SWD in the schematic editor -->

**~2.5 h**

## December 14 - Schematic done

Everything is connected. I moved a few blocks around, reduced the spacing and changed the section names so the whole thing is easier to read.

The three phase circuits look the same, which makes the current sense part much easier to check. The current schematic has 0 ERC errors.

![Full schematic](media/journal/06-schematic.png)

[Full PDF](media/BlackyPCB-schematic.pdf)

**~1.5 h**

## December 15 - Placement

Finally time to work on the PCB.

I decided to go with four layers and an outline of 55 x 46 mm. The three motor outputs are on the right, with the six MOSFETs next to them. I put the power input on the top edge and the MCU in the middle-left. Most of the IO fits on the left and bottom edges.

<!-- SCREENSHOT: first placement, before routing -->

There are a lot of small parts around U1. I got everything inside the outline, but I still wanted to move some of it before routing.

**~3.5 h**

## December 16 - Fixing the placement

I changed a few of the parts around the MCU. C17 moved closer to the VM pin and I moved C9, C10 and C11 to give the bootstrap connections more room.

I also turned a few resistors and changed the spacing around the crystal and current sense parts. Small changes like these make a pretty big difference later when routing.

<!-- SCREENSHOT: updated placement with the same board outline -->

<!-- SCREENSHOT: closer view around U1 after moving the parts -->

The size stayed at 55 x 46 mm, which I'm happy with.

**~2 h**

## December 17 - Starting the routing

I started with the power connections on F.Cu, especially around the MOSFETs and the motor terminals. There are large copper areas for the three phases and shorter tracks for the gate and supply connections.

<!-- SCREENSHOT: earlier F.Cu routing -->

I then routed more of the tracks around U1. Some of the small signal tracks need to go to other layers because there isn't much room between the pads.

<!-- SCREENSHOT: finished F.Cu routing -->

**~3.5 h**

## December 18 - Ground plane

The second layer is a GND plane. I filled the zone and checked that ground was connected across the board. This was quite quick compared to routing all the signals.

<!-- SCREENSHOT: In1.Cu ground plane -->

**~15 min**

## December 19 - Power plane

I split In2.Cu between VM and 3.3 V. It also has a few short signal traces where I needed to change layers.

<!-- SCREENSHOT: In2.Cu power areas -->

**~30 min**

## December 19 - Back copper

Most of the remaining signals could fit on the bottom layer, including the lines from the current shunts. I added some extra copper for the phase outputs and moved a few stitching vias to make space for the traces.

<!-- SCREENSHOT: B.Cu routing and copper zones -->

At this point the layout was finally connected. Pretty nice to see all the ratlines gone :)

**~3 h**

## December 20 - Finished

I went through the DRC results and the final board. KiCad shows zero violations, zero unconnected pads and zero PCB and schematic differences in the finished project.

The board is 55 x 46 mm with four layers and 85 components. I really like the black solder mask with the white connector labels.

![Finished Blacky](media/journal/14-finished-angle.png)

| Front | Back |
| --- | --- |
| ![Front view](media/journal/13-finished-top.png) | ![Back view](media/journal/15-finished-back.png) |

**~1 h 15 min**

---

**Total estimated time ~24 h**
