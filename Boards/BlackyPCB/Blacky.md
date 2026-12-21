# Blacky hardware notes

Blacky 0.2 is a 12 V sensorless BLDC controller. The PCB is 55 × 46 mm with four layers. See the [PCB layout](Blacky-layout.md) and [pin map](Blacky-layout.html).

The design target is 5 A RMS per phase. Set the DC supply current limit separately. F1 uses a 5 A fuse as a starting value.

## KiCad libraries

The project has 30 part types with footprints. The local libraries are included. Keep `libs/lcsc` for U1 and Q1–Q6. MOSFET pad 9 is the drain. U1 pad 65 is VSS. The footprints for L1, J1 and J2 are in `Blacky.pretty`. Fit R38 only at the end of the CAN bus.

Before ordering the PCB, check the package size, orientation and paste openings against the exact parts.

- [L1, Coilcraft, page 2](https://www.coilcraft.com/getmedia/e52733c0-a71f-4ba0-abab-05a009fe643f/mss6132.pdf)
- [J1 and J2, WJ500V](https://datasheet.lcsc.com/datasheet/pdf/5a3d038c44f6e3872ef57456c5bdf975.pdf?productCode=C8465)
- [Q1–Q6, AON7418](https://www.aosmd.com/sites/default/files/res/datasheets/AON7418.pdf)

## Connectors

Pin order starts at pin 1.

| Ref | Pins | Function |
| --- | --- | --- |
| J1 | +12 V, GND | DC input |
| J2 | U, V, W | Motor |
| J3 | CANH, CANL, GND | Classic CAN, PA11 RX and PA12 TX through U2 |
| J4 | TX, RX, GND | 3.3 V UART, PA9 and PA10 |
| J5 | PWM, GND, GND | 3.3 V input, PA15 TIM2_CH1 |
| J6 | VTref, SWDIO, GND | SWD, PA13 |
| J7 | SWCLK, NRST, GND | SWD, PA14 and PG10 |

## Changes in rev 0.2

The schematic has 85 parts and 57 used nets. It has 20 unused pins, including the NC pins on U1 and Vref on U2. PWR_FLAG marks the external supply after F1 and the ground return. BOOT1–3 are passive capacitor nodes. Internal diodes charge these capacitors. ERC does not check their voltage.

| Parts | Old | New | Reason |
| --- | --- | --- | --- |
| R24, R26, R28 | 18 kΩ | 47 kΩ, C25819 | ADC range for current in both directions |
| C9, C10, C11 | 1 µF 0603 | 220 nF 1206, C377088 | Lower startup charge from C13 |

The other 79 parts keep their LCSC numbers. See `bom.csv` for the part list.

## Current and voltage readings

| Phase | Gate outputs from U1 | OPAMP + | OPAMP − | OPAMP output |
| --- | --- | --- | --- | --- |
| U | GHS1 / GLS1 | PA1 | PA3 | PA2 |
| V | GHS2 / GLS2 | PA7 | PC5 | PA6 |
| W | GHS3 / GLS3 | PB0 | PB2 | PB1 |

The three internal OPAMPs use external feedback. The ideal output is

`Vout = 19 × (47 × Vsense+ + 3.3 V) / 48 − 18 × Vsense−`

With the lower shunt pad at ground, this gives 1.306 V + 0.0930 V/A × I. At ±7.07 A, the output is about 0.65–1.96 V. The calculation uses nominal values. A 10 mV change in common-mode voltage can cause an output error of about 6 mV. Calibrate all three channels. Read the current during the low-side conduction time.

PA0 measures VM through a 47 kΩ / 10 kΩ divider. At 12 V, the ADC input is about 2.105 V. The ideal ADC range ends at about 18.8 V. C18 and the divider form a filter at about 585 Hz. Check PA0 voltage and injection current during bus spikes.

PC4 reads NTC RT1. The nominal value at 25 °C is 1.65 V.

SCREF is about 0.293 V with the typical internal 400 kΩ resistance. It sets the VDS fault level. Use the comparators and hardware timer break for phase current protection. Check the DAC levels and reaction time. Keep the bridge off during reset, loss of commands and observer faults.

## Motor control settings

- UART 115200 bit/s, classic CAN 500 kbit/s and external 16 MHz clock.
- Base PWM frequency for the bridge is 20 kHz. J5 is a separate command input.
- Use SWD to leave PA15 free for TIM2. J6.1 is VTref for the programmer. Power the board through J1.
- Set up the motor profile and open-loop startup before using the sensorless observer. The reliable handover speed and current limit depend on the motor.

## Hardware checks

- VCC is normally 8 V. The STSPIN32G4 has a 3.3 V regulator rated for up to 150 mA total. At 100 mA, the LDO loss is about 0.47 W. Check total current and U1 temperature, including CAN traffic and low input voltage.
- With C13 at 10 µF and three 220 nF bootstrap capacitors, the ideal VCC drop when they charge together is about 0.50 V. A 65 nC gate charge would drop a 220 nF capacitor by about 0.30 V. Check actual capacitance, recharge, dead time, ringing and the BOOT-to-OUT voltage. Allow time for bootstrap recharge.
- F1 protects the DC input. A 5 mΩ shunt at 5 A RMS has a loss of 0.125 W. Check switching loss, connector temperature and ripple current in C22 and C23. The design has no dedicated reverse-polarity switch or active brake circuit. D2 helps limit voltage spikes. Its energy rating is limited. Check bus voltage and supply behaviour during braking.
- Keep C17 near VM and C13 close to VCC and D1. C9–C11 go between BOOT and OUT. C14–C16 are close to the half bridges. Check the current measurement error from the shared ground. Consider separate Kelvin returns if needed. Keep analog signals and HSE away from switching nodes. Two 12 pF crystal capacitors give 9 pF load with about 3 pF stray capacitance.
- Use the GND plane as the return path. Check CAN differential impedance for the chosen PCB stack. Aim for 120 Ω and avoid long branches. CAN and UART share ground with the board. Consider ESD protection for long cables. Keep VM, VCC8, 3V3, GND and the OPAMP outputs accessible for checks.
- Check pad 1, footprints, paste mask, thermal vias and screw terminal clearance. See the [PCB layout notes](Blacky-layout.md) for results from KiCad and checks for the power stage.

## Datasheets

- [ST DS13630, tables 6 and 26, sections 5 and 7](https://www.st.com/resource/en/datasheet/dm00767609.pdf) (pin map, power, bootstrap and OPAMPs)
- [ST EVSPIN32G4 schematic](https://www.st.com/content/ccc/resource/technical/layouts_and_diagrams/schematic_pack/group1/93/fd/a5/0b/9f/4a/44/47/EVSPIN32G4_schematics/files/EVSPIN32G4_schematics.pdf/jcr%3Acontent/translations/en.EVSPIN32G4_schematics.pdf) (reference design)
- [ST AN5789](https://www.st.com/resource/en/application_note/an5789-considerations-on-bootstrap-circuitry-for-gate-drivers-stmicroelectronics.pdf) (bootstrap capacitor)
- [TI SN65HVD230](https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf) (CAN transceiver, RS to GND and Vref open)
