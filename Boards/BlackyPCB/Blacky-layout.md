# Blacky PCB layout

**55 × 46 mm · 4 layers · 85 parts · 4 M2 holes**

J2 has motor phases W, V and U from top to bottom. Open the [pin map](Blacky-layout.html) to find a part or a net. See the [hardware notes](Blacky.md) for more about the circuit.

## Copper layers

| Layer | Use |
| --- | --- |
| F.Cu | Parts, half bridges, power, decoupling, signals and shunts |
| In1.Cu | GND plane |
| In2.Cu | VM and +3V3 planes, some signals |
| B.Cu | Signals, current sense, extra phase copper and input ground return |

The board has 529 track segments, 30 copper zones and 317 vias. Four ViaStitcher groups connect copper on different layers. Check clearances after refilling the groups.

## KiCad checks

KiCad 10.0.6 checked the board with all zones filled. The repository version has zero DRC violations, zero unconnected pads and zero schematic and PCB differences. All 289 electrical pad connections match the netlist.

## Power stage

- SH_U, SH_V and SH_W have separate sense lines. R18, R20 and R22 share ground. Check the current offset and noise from switching.
- The target is 5 A RMS per phase. Check narrow copper paths, voltage drop and the temperature of the terminals, bridges and shunts.
- Confirm the layer stack, CAN impedance and via sizes with the PCB maker. Check signal returns across the VM and +3V3 split, thermal pad paste and access to the terminal screws.

DRC checks layout geometry. The current rating, temperature and EMC need further checks.
