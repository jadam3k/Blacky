# Blacky BLDC Motor Controller

Blacky is a small 12 V controller for three-phase BLDC motors. The idea was to make a board that works with different motors and is easy to connect to other devices.

The board is 55 × 46 mm and has four copper layers. It uses the STSPIN32G4 and has CAN, UART and a PWM input. The design target is 5 A RMS per phase.

[Project journal](JOURNAL.md) · [KiCad save history](https://github.com/jadam3k/Blacky/commits/kicad-history/)

<details>
<summary>Five steps from the KiCad archive · December 15, 2026</summary>

The first saved schematic already has wires. These are the original KiCad saves. Use the files on `main` for the latest board.

1. [20:46 · First saved schematic](https://github.com/jadam3k/Blacky/tree/982db7aa6aa471ce7708d491a397f5763c935217)
2. [21:02 · Board layout before routing](https://github.com/jadam3k/Blacky/tree/d6d3d9b2ab400882ab23990f9baf9b49b5c06d23)
3. [21:04 · More vias on the board](https://github.com/jadam3k/Blacky/tree/1d46311e0b43d42b785542ffc13c48651e7cb640)
4. [21:23 · Routed board with 317 vias](https://github.com/jadam3k/Blacky/tree/5195770faadc9f7764076245ed0867a6f17dc486)
5. [22:38 · Shorter notes on the schematic](https://github.com/jadam3k/Blacky/tree/aaa5195c0295181fad115e24aaad65dbc07c6408)

</details>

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

[KiCad project](Boards/BlackyPCB/BlackyPCB.kicad_pro) · [PCB source](Boards/BlackyPCB/BlackyPCB.kicad_pcb) · [Schematic source](Boards/BlackyPCB/BlackyPCB.kicad_sch) · [Schematic PDF](media/BlackyPCB-schematic.pdf) · [BOM](BOM.csv) · [Gerbers](Boards/BlackyPCB/production/BlackyPCB.zip) · [ERC report](Boards/BlackyPCB/docs/ERC.txt) · [DRC report](Boards/BlackyPCB/docs/DRC.txt)

## How it works

Six MOSFETs control the three motor phases. Three shunt resistors help the STSPIN32G4 measure the current. The motor connects to the three screw terminals on the right. Power comes in through J1. The other connectors are for control and programming.

## Connections

| Connector | Pin 1 | Pin 2 | Pin 3 |
| --- | --- | --- | --- |
| J1 - DC input | +12 V | GND | |
| J2 - Motor | U | V | W |
| J3 - CAN | CANH | CANL | GND |
| J4 - UART | TX | RX | GND |
| J5 - PWM input | PWM | GND | GND |
| J6 - SWD | VTref (3.3 V) | SWDIO | GND |
| J7 - SWD | SWCLK | NRST | GND |

Use a 12 V DC supply with a current limit and a three-wire BLDC motor. J4 and J5 use 3.3 V logic. J6 and J7 connect to an SWD programmer. Fit R38 if the board is at the end of the CAN bus.

## Firmware

Blacky needs firmware to run a motor. I left it out so you can choose how to control your motor. You can write your own code for the STSPIN32G4 and upload it through SWD using J6 and J7.

## Bill of materials

| References | Qty | Value | Manufacturer part | LCSC | USD/part | LCSC order qty | Price tier | In stock |
| --- | ---: | --- | --- | --- | ---: | ---: | ---: | ---: |
| C1, C2, C3, C4, C5, C6 | 6 | 100n | CL10B104KB8NNNC | [C1591](https://www.lcsc.com/product-detail/C1591.html) | 0.0056 | 100 | 100+ | 389,200 |
| C7, C8 | 2 | 1u | CL10A105KB8NNNC | [C15849](https://www.lcsc.com/product-detail/C15849.html) | 0.0087 | 50 | 50+ | 212,350 |
| C9, C10, C11, C17 | 4 | 220n | TCC1206X7R224K101DT | [C377088](https://www.lcsc.com/product-detail/C377088.html) | 0.0224 | 20 | 20+ | 9,920 |
| C12 | 1 | 10u | CL21A106KAYNNNE | [C15850](https://www.lcsc.com/product-detail/C15850.html) | 0.0222 | 20 | 20+ | 986,860 |
| C13, C14, C15, C16 | 4 | 10u | CL31A106KBHNNNE | [C13585](https://www.lcsc.com/product-detail/C13585.html) | 0.0671 | 10 | 10+ | 72,070 |
| C18, C19 | 2 | 33n | 0603B333J500NT | [C302029](https://www.lcsc.com/product-detail/C302029.html) | 0.0180 | 50 | 50+ | 1,450 |
| C20, C21 | 2 | 12p | CL10C120JB8NNNC | [C38523](https://www.lcsc.com/product-detail/C38523.html) | 0.0128 | 50 | 50+ | 62,400 |
| C22, C23 | 2 | 220u | 189RV0019 | [C7471881](https://www.lcsc.com/product-detail/C7471881.html) | 0.0987 | 5 | 5+ | 358,085 |
| D1 | 1 | STPS1H100A | STPS1H100A | [C165701](https://www.lcsc.com/product-detail/C165701.html) | 0.1216 | 5 | 5+ | 21,625 |
| D2 | 1 | SMBJ15A | SMBJ15A | [C113988](https://www.lcsc.com/product-detail/C113988.html) | 0.0588 | 10 | 10+ | 37,700 |
| D3 | 1 | GREEN | XL-1608UGC-04 | [C965804](https://www.lcsc.com/product-detail/C965804.html) | 0.0051 | 100 | 100+ | 3,377,500 |
| F1 | 1 | 5A | 0451005.MRL | [C48467](https://www.lcsc.com/product-detail/C48467.html) | 0.2097 | 5 | 5+ | 38,465 |
| J1 | 1 | VIN | WJ500V-5.08-2P | [C8465](https://www.lcsc.com/product-detail/C8465.html) | 0.1293 | 5 | 5+ | 274,295 |
| J2 | 1 | UVW | WJ500V-5.08-03P-14-00A | [C72334](https://www.lcsc.com/product-detail/C72334.html) | 0.2115 | 5 | 5+ | 131,995 |
| J3, J4, J5, J6, J7 | 5 | IO | `2.54-1*3P` | [C49257](https://www.lcsc.com/product-detail/C49257.html) | 0.0293 | 20 | 20+ | 274,680 |
| L1 | 1 | 18uH | MSS6132-183MLC | [C3911597](https://www.lcsc.com/product-detail/C3911597.html) | 2.6942 | 1 | 1+ | 40 |
| Q1, Q2, Q3, Q4, Q5, Q6 | 6 | AON7418 | AON7418 | [C74384](https://www.lcsc.com/product-detail/C74384.html) | 0.6195 | 6 | 1+ | 423 |
| R1, R2, R3 | 3 | 5mR | HoJLR2512-3W-5mR-1% | [C2903482](https://www.lcsc.com/product-detail/C2903482.html) | 0.0964 | 5 | 5+ | 128,115 |
| R4, R5, R6, R7, R8, R9 | 6 | 10R | 0603WAF100JT5E | [C22859](https://www.lcsc.com/product-detail/C22859.html) | 0.0013 | 20 | 20+ | 622,620 |
| R10, R11, R12, R13, R14, R15, R16, R34, R40 | 9 | 100k | 0603WAF1003T5E | [C25803](https://www.lcsc.com/product-detail/C25803.html) | 0.0020 | 100 | 100+ | 8,489,000 |
| R17, R18, R19, R20, R21, R22, R39 | 7 | 1k | 0603WAF1001T5E | [C21190](https://www.lcsc.com/product-detail/C21190.html) | 0.0015 | 100 | 100+ | 7,802,800 |
| R23, R25, R27 | 3 | 18k | 0603WAF1802T5E | [C25810](https://www.lcsc.com/product-detail/C25810.html) | 0.0016 | 100 | 100+ | 317,100 |
| R24, R26, R28, R29 | 4 | 47k | 0603WAF4702T5E | [C25819](https://www.lcsc.com/product-detail/C25819.html) | 0.0034 | 100 | 100+ | 2,255,100 |
| R30, R31, R32, R33 | 4 | 10k | 0603WAF1002T5E | [C25804](https://www.lcsc.com/product-detail/C25804.html) | 0.0017 | 100 | 100+ | 5,613,500 |
| R35, R36, R37 | 3 | 100R | 0603WAF1000T5E | [C22775](https://www.lcsc.com/product-detail/C22775.html) | 0.0017 | 100 | 100+ | 3,768,400 |
| R38 (optional) | 1 | 120R | 0603WAF1200T5E | [C22787](https://www.lcsc.com/product-detail/C22787.html) | 0.0017 | 100 | 100+ | 1,772,500 |
| RT1 | 1 | 10k | NCP18XH103F03RB | [C13564](https://www.lcsc.com/product-detail/C13564.html) | 0.0367 | 10 | 10+ | 651,990 |
| U1 | 1 | STSPIN32G4 | STSPIN32G4 | [C7434864](https://www.lcsc.com/product-detail/C7434864.html) | 8.6198 | 1 | 1+ | 779 |
| U2 | 1 | SN65HVD230DR | SN65HVD230DR | [C12084](https://www.lcsc.com/product-detail/C12084.html) | 0.5739 | 1 | 1+ | 7,269 |
| Y1 | 1 | 16MHz | X322516MLB4SI | [C13738](https://www.lcsc.com/product-detail/C13738.html) | 0.0923 | 5 | 5+ | 110,200 |

**Parts for one board (85 pcs., including R38) — $17.66**

**LCSC order with minimum quantities — $27.94** ($27.77 without R38).

Prices and stock checked on December 21, 2026. Shipping, tax and PCB costs are separate.

The BOM covers the PCB components. The motor and DC supply depend on the setup.

[Download BOM.csv](BOM.csv)

## About this project

I used AI to help find parts, translate text, prepare and revise the KiCad schematic and PCB routing, and write project documentation.
