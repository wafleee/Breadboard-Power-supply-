# Breadboard Power Supply

A pocket-sized, rechargeable power supply that plugs straight onto the edge of a breadboard. It is inspired by the [MEGO breadboard power supply](https://www.tindie.com/products/evoinmotion/new-mego-4-24v-breadboard-power-supply/), and runs from two 18350 Li-ion cells that charge over USB-C.

Built for Hack Club **Forge**.

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?github=https://github.com/wafleee/Breadboard-Power-supply-/tree/main/pcb)

![3D render of the board](images/3d-top.png)

## Why?

Standard breadboard supplies (like the MB102) need a wall adapter or a USB cable, give you only 3.3 V and 5 V, and fall off the breadboard. This one:

- runs on its own batteries, so there are no cables on your desk
- gives two low-voltage rails **and** a high-voltage rail at the same time
- plugs onto the breadboard power rails with male headers underneath
- has female headers on top, so you can take extra power off with jumper wires
- charges from any USB-C charger

## Features

| | |
|---|---|
| Battery | 2 × 18350 Li-ion in series (2S, 6.0–8.4 V) |
| Charging | USB-C, 5 V, TI BQ25886 boost charger with PowerPath |
| Battery protection | TI BQ29209 overvoltage protection + automatic cell balancing, plus a fuse |
| Low-voltage rail | **3.3 V or 5 V**, selected by a slide switch (TI TPS62160 buck, up to 1 A) |
| High-voltage rail | **9 V or 12 V**, selected by a slide switch (TI TPS61088 boost) |
| Breadboard outputs | 2 × 2×2 male headers on the bottom (low-voltage rail + GND) |
| Jumper outputs | 2 × 1×2 female headers for the low-voltage rail, 2 × 1×2 for the high-voltage rail |
| Controls | Power slide switch at the back, two voltage-select switches on top |
| Indicators | Two status LEDs |
| Board size | 50.0 × 46.4 mm, 2-layer |

## How it works

```
USB-C 5 V ──► BQ25886 boost charger ──► 2S 18350 pack (6.0–8.4 V)
                       │                     │
                       │               BQ29209 OVP + balancing, fuse
                       ▼
                     SYS ──► SW1 power switch ──► VIN
                                                   ├──► TPS62160 buck  ──► 3.3 V / 5 V  (SW3)
                                                   │                        ├─ male headers → breadboard rails
                                                   │                        └─ 2 × female headers
                                                   └──► TPS61088 boost ──► 9 V / 12 V   (SW2)
                                                                            └─ 2 × female headers
```

1. **Charging.** USB-C (power-only, with 5.1 k CC pull-downs) feeds the BQ25886, which boosts 5 V up to charge the two cells in series. Resistors set the charge current, input current limit and charge voltage.
2. **Protection.** The BQ29209 watches each cell. If either goes over voltage it trips its output, and it balances the cells when they drift apart. A fuse sits between the pack and the charger.
3. **Power switch.** SW1 connects the charger's system output to the regulators.
4. **Low-voltage rail.** The TPS62160 steps the pack down. SW3 swaps the feedback divider: 470 k / 150 k gives 3.31 V, and 770 k / 150 k gives 4.91 V.
5. **High-voltage rail.** The TPS61088 steps the pack up. SW2 swaps the feedback divider: 360 k / 56 k gives 9.0 V, and 500 k / 56 k gives 12.0 V.

## Schematic

![Schematic](images/schematic.png)

## PCB

| Front | Back |
|---|---|
| ![PCB front](images/pcb-front.png) | ![PCB back](images/pcb-back.png) |

## 3D view

| Top | Bottom |
|---|---|
| ![3D top](images/3d-top.png) | ![3D bottom](images/3d-bottom.png) |

## Case

A 3D-printed two-part case (base and lid), designed in Fusion for FDM printing:

- 2.5 mm walls, held together with four M3 screws
- open-top battery cradles with slots for the cell wires
- a USB-C shaped port opening
- slots for the voltage-select switches, with small printed caps that extend the levers
- a printed push-rod for the rear power switch
- an open bottom at the front, so the male headers reach the breadboard

![Case](images/case.png)

Print in PETG, 0.2 mm layers, 4 perimeters. Print the base floor-down; the lid needs supports under the front section and the cradles.

## Photos

![Assembled power supply on a breadboard](images/photo-breadboard.jpg)

## Repository layout

```
├── README.md
├── bom.csv            parts list with Indian suppliers
├── pcb/               KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb)
├── cad/               case files (Fusion .f3d, STEP, STL)
├── images/            renders, screenshots and photos used in this README
└── production/        Gerbers, drill files, pick-and-place, if you order the PCB
```

## Building one

1. Order the PCB (and optionally assembly) using the files in `production/`.
2. Order the parts in [`bom.csv`](bom.csv). The TI chips are not stocked by Robu or Robocraze, so get them from DigiKey India.
3. Solder the SMD parts first (the QFN chips need hot air or a reflow plate), then the switches, the USB-C port and the headers. The 2×2 male headers go on the **bottom**.
4. Solder the battery wires to the BT1/BT2 pads. Check polarity with a multimeter **before** fitting the cells.
5. Charge over USB-C, check every rail with a multimeter, then fit the board in the case.

> ⚠️ **Li-ion safety:** use a matched pair of cells, never short the pack, and don't leave it charging unattended until you've tested it.

## Known issues / next revision

- **Power switch current:** SW1 carries the whole battery current, but the WS-SLTV switch is rated only 500 mA. Heavy loads on the 12 V rail can exceed that. Next revision: use the switch to drive the regulators' enable pins or a load-switch MOSFET.
- **SW1 footprint:** the rear power switch should be right-angle (Würth 450302014072), but the PCB uses the vertical WS-SLTV footprint for all three switches.
- **Non-standard values:** R12 (770 k), R15 (500 k), R5 (5.7 k), R22 (440 Ω) and R21/R23 (260 Ω) are not standard values, and C3 (30 µF) and C6 (44 µF) don't exist as single 0805 parts. The BOM lists the nearest real parts.
- **Capacitor voltage:** the 22 µF output capacitors on the 9/12 V rail must be rated 25 V. A 1206 footprint would keep more of their capacitance at 12 V.
- **Inductors:** check the 1008 inductors' saturation current against the charge current and the boost current limit.
- **Fuse:** F1 has no value set yet.

## Bill of materials

Prices are single-unit, in INR, including GST where the shop shows it. "check" means look up the price on the link (search links are marked "search"). A full CSV version is in [`bom.csv`](bom.csv).

| Ref | Qty | Part | Package | Spec | Where to buy | Price (₹) | Notes |
|---|---|---|---|---|---|---|---|
| U1 | 1 | BQ25886RGER | VQFN-24 4x4 mm | 2S boost charger with PowerPath | [DigiKey India](https://www.digikey.in/en/products/result?keywords=BQ25886RGER) | check | Not stocked by Robu or Robocraze. Order BQ25886RGER or BQ25886RGET |
| U2 | 1 | TPS62160DSGR | WSON-8 2x2 mm | 3-17 V in 1 A buck | [DigiKey India](https://www.digikey.in/en/products/result?keywords=TPS62160DSGR) | check | Not stocked by Robu or Robocraze |
| U3 | 1 | TPS61088RHLR | VQFN-20 3.5x4.5 mm | 2.7-12 V in boost to 12.6 V | [DigiKey India](https://www.digikey.in/en/products/detail/texas-instruments/TPS61088RHLR/5253864) | 241.95 | Not stocked by Robu or Robocraze |
| U4 | 1 | BQ29209DRBR | SON-8 3x3 mm | 2S overvoltage protection + cell balancing | [DigiKey India](https://www.digikey.in/en/products/detail/texas-instruments/BQ29209DRBR/2350205) | 85.19 | Not stocked by Robu or Robocraze |
| Q1 | 1 | AO3400A | SOT-23 | 30 V N-MOSFET | [DigiKey India](https://www.digikey.in/en/products/detail/alpha-omega-semiconductor-inc/AO3400A/1855772) | 48.46 | UMW AO3400A on DigiKey India is cheaper (about Rs 16) |
| F1 | 1 | PTC fuse | 1812 | Pick hold current above max battery current (e.g. 3 A) | [Robu (search)](https://robu.in/?s=1812+PTC+fuse) | check | No value set in schematic. Choose rating before ordering |
| J1 | 1 | USB-C 6-pin power-only | GCT USB4135-GF-A footprint | 5 V 3 A receptacle | [Robu](https://robu.in/?p=521618) | 16 (pack) | Generic part: check pad layout matches USB4135 footprint. Exact GCT USB4135-GF-A from DigiKey India |
| J2 J7 | 2 | 2x2 male header | 2.54 mm | Straight pin header | [Robu (search)](https://robu.in/?s=male+header+2.54) | check | Mounted on bottom side; plugs into breadboard rails |
| J3 J4 J5 J6 | 4 | 1x2 female header | 2.54 mm | Straight socket | [Robu (search)](https://robu.in/?s=female+header+2.54) | check | Cut from a 1x40 strip |
| SW1 SW2 SW3 | 3 | Wurth 450301014042 (WS-SLTV) | 10 x 2.5 mm THT | SPDT slide; rated 500 mA 12 V | [DigiKey India](https://www.digikey.in/en/products/result?keywords=450301014042) | check | Robocraze generic SPDT slide (Rs 9) is cheaper but may not fit the footprint. SW1 should be right-angle Wurth 450302014072 |
| BT1 BT2 | 2 | 18350 Li-ion cell | Battery pads | 3.7 V 900 mAh | [Robu](https://robu.in/?p=1698915) | 229 | Buy a matched pair. Protected cells are longer: check case fit |
| D1 D2 | 2 | LED | 0603 | Any colour | [Robu (search)](https://robu.in/?s=0603+led) | check | Charge status / power good |
| L1 | 1 | 1 uH | 1008 (2520) | Isat at least 4 A | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=1uH+1008+inductor) | check | Charger inductor. Check saturation current against charge current |
| L2 | 1 | 2.2 uH | 1008 (2520) | Isat at least 1.5 A | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=2.2uH+1008+inductor) | check | Buck inductor |
| L3 | 1 | 1.2 uH | 1008 (2520) | Isat above boost current limit | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=1.2uH+1008+inductor) | check | Boost inductor. Check against ILIM setting |
| C15 C16 C17 | 3 | 22 uF | 0805 | 25 V X5R | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=22uF+25V+0805) | check | On the 9/12 V rail: needs 25 V |
| C14 | 1 | 1 uF | 0603 | 25 V X7R | [Robu (search)](https://robu.in/?s=1uF+0603) | check | On the 9/12 V rail |
| C1 | 1 | 1 uF | 0603 | 25 V X7R | [Robu (search)](https://robu.in/?s=1uF+0603) | check | USB VBUS |
| C10 | 1 | 22 uF | 0805 | 10 V X5R | [Robu](https://robu.in/?p=2048699) | 9 | 5 V rail |
| C3 | 1 | 30 uF (fit 22 uF) | 0805 | 16 V X5R | [Robu](https://robu.in/?p=2048699) | 9 | 30 uF is not a standard single 0805 value. 10 V part shown; 16 V preferred |
| C6 | 1 | 44 uF (fit 22 uF) | 0805 | 16 V X5R | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=22uF+16V+0805) | check | 44 uF is not a standard single 0805 value |
| C2 C7 C8 C9 | 4 | 10 uF | 0805 | 16 V X7R | [Robu](https://robu.in/?p=2109824) | 4 | Yageo CC0805KKX7R7BB106 |
| C5 | 1 | 4.7 uF | 0805 | 10 V X5R | [Robu (search)](https://robu.in/?s=4.7uF+0805) | check |  |
| C13 | 1 | 2.2 uF | 0805 | 10 V X5R | [Robu (search)](https://robu.in/?s=2.2uF+0805) | check |  |
| C11 C12 C20 C21 C23 | 5 | 0.1 uF | 0603 | 25 V X7R | [Robu (search)](https://robu.in/?s=100nF+0603) | check |  |
| C22 | 1 | 0.33 uF | 0603 | 16 V X7R | [Robu (search)](https://robu.in/?s=330nF+0603) | check |  |
| C4 C19 | 2 | 47 nF | 0603 | 16 V X7R | [Robu (search)](https://robu.in/?s=47nF+0603) | check |  |
| C18 | 1 | 1.5 nF | 0603 | 50 V C0G | [Robu (search)](https://robu.in/?s=1.5nF+0603) | check |  |
| R1 R2 | 2 | 5.1 k | 0603 | 1% | [Robu (search)](https://robu.in/?s=5.1k+0603) | check | USB-C CC pull-downs |
| R9 R19 R20 | 3 | 100 k | 0603 | 1% | [Robu](https://robu.in/?p=1798140) | 0.60 | Yageo RC0603FR-07100KL |
| R4 R11 R13 | 3 | 150 k | 0603 | 1% | [Robu (search)](https://robu.in/?s=150k+0603) | check |  |
| R16 R18 | 2 | 56 k | 0603 | 1% | [Robu (search)](https://robu.in/?s=56k+0603) | check | Boost feedback |
| R8 | 1 | 10 k | 0603 | 1% | [Robu (search)](https://robu.in/?s=10k+0603) | check |  |
| R10 | 1 | 470 k | 0603 | 1% | [Robu (search)](https://robu.in/?s=470k+0603) | check | Buck feedback (3.3 V) |
| R12 | 1 | 770 k (use 768 k) | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=768k+0603) | check | 770 k is not a standard value. 768 k gives 4.90 V |
| R15 | 1 | 500 k (use 499 k) | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=499k+0603) | check | 500 k is not a standard value. 499 k gives 12.01 V |
| R17 | 1 | 360 k | 0603 | 1% | [Robu (search)](https://robu.in/?s=360k+0603) | check | Boost feedback (9 V) |
| R14 | 1 | 255 k | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=255k+0603) | check | Boost switching frequency |
| R7 | 1 | 30.1 k | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=30.1k+0603) | check |  |
| R6 | 1 | 5.23 k | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=5.23k+0603) | check |  |
| R5 | 1 | 5.7 k (use 5.76 k) | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=5.76k+0603) | check | 5.7 k is not a standard value. Sets charge current |
| R3 | 1 | 383 | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=383+ohm+0603) | check | Sets input current limit |
| R22 | 1 | 440 (use 442) | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=442+ohm+0603) | check | 440 is not a standard value |
| R21 R23 | 2 | 260 (use 261) | 0603 | 1% E96 | [DigiKey India (search)](https://www.digikey.in/en/products/result?keywords=261+ohm+0603) | check | 260 is not a standard value |
| R24 | 1 | 1 k | 0603 | 1% | [Robu (search)](https://robu.in/?s=1k+0603) | check |  |
| R25 | 1 | 100 | 0603 | 1% | [Robu (search)](https://robu.in/?s=100+ohm+0603) | check |  |
| H1 H2 | 2 | M3 mounting hole | - | - | - | 0 | Not a part. Use M3 screws for the case |

## Credits

Designed by Arham (wafleee). Inspired by the MEGO breadboard power supply from EIM Technology.
