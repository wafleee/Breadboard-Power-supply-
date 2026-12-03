# Breadboard Power Supply

I got tired of breadboard power supplies that need a wall adapter, only give 3.3 V and 5 V, and keep popping out of the breadboard. So I made my own. It runs off two 18350 cells, charges over USB-C, and clips straight onto the power rails of a normal breadboard. The idea came from the MEGO power supply by EIM Technology.

Made for Hack Club Forge.

[View the PCB in KiCanvas](https://kicanvas.org/?github=https://github.com/wafleee/Breadboard-Power-supply-/blob/main/pcb/Bread%20board%20power%20supply.kicad_pcb)

![PCB front](images/pcb-front.png)

## What it does

- Two outputs at once: a low rail you can switch between 3.3 V and 5 V, and a high rail you can switch between 9 V and 12 V
- The low rail goes into the breadboard through male headers on the bottom of the board
- Four female headers on top so you can pull either rail off with jumper wires
- Charges from any USB-C charger
- A power switch on the back, and two small slide switches on top to pick the voltages
- Two status LEDs for charging

The board is 50 x 46.4 mm and 4 layers.

## How it works

USB-C power goes into a BQ25886. That's a charger that boosts 5 V up to charge the two cells in series (2S, so 6 to 8.4 V). A BQ29209 sits on the pack and watches for overvoltage on either cell, and it balances them if they drift apart. There's also a fuse between the pack and the charger.

From the charger's system output, the power switch feeds two regulators:

- **TPS62160 (buck)** brings the pack down to 3.3 V or 5 V. The switch just swaps which resistor sits in the feedback divider. With 470k/150k I get 3.31 V, and with 770k/150k it's 4.91 V.
- **TPS61088 (boost)** brings the pack up to 9 V or 12 V, the same way. 360k/56k gives 9.0 V and 500k/56k gives 12.0 V.

```
USB-C -> BQ25886 charger -> 2S 18350 pack (BQ29209 + fuse)
                |
               SYS -> power switch -> TPS62160 -> 3.3 / 5 V  -> breadboard + female headers
                                   -> TPS61088 -> 9 / 12 V   -> female headers
```

## Schematic

The KiCad files are in [`pcb/`](pcb/). You can also open the whole project in the KiCanvas link at the top.

## PCB

| Front | Back |
|---|---|
| ![PCB front](images/pcb-front.png) | ![PCB back](images/pcb-back.png) |

## Case

I designed a two-part 3D-printed case in Fusion. It's 2.5 mm walls all round and four M3 screws hold it together. The batteries sit in open-top cradles with slots for the wires. There's a proper USB-C shaped hole, and little printed caps that stick the voltage switches up through the lid. A printed rod pokes out the back for the power switch. The front is open underneath so the male headers can reach the breadboard.

I printed it in PETG at 0.2 mm layers with 4 walls. The base prints flat, and the lid needs supports under the front part and the cradles.

## Building one

1. Get the PCB made.
2. Order the parts from `bom.csv`. Robu and Robocraze don't carry the TI chips, so I got those from DigiKey India.
3. Do the SMD parts first. The QFN chips need hot air or a hotplate. Then do the switches, the USB-C port and the headers. The 2x2 male headers go on the bottom.
4. Solder the battery wires to the BT1 and BT2 pads, and check polarity with a multimeter before you put the cells in.
5. Charge it, check every output with a multimeter, and then put it in the case.

Be careful with the cells. Use a matched pair, don't short them, and don't leave it charging alone until you know it works.

## Things I'd fix next time

- The power switch carries all the battery current, but it's only rated for 500 mA. If you pull a lot from the 12 V rail that's too much. Next time I'll have it switch the regulators' enable pins instead.
- The back switch should be a right-angle one (Würth 450302014072), but the board uses the vertical footprint.
- Some values on the schematic don't exist as real parts: 770k, 500k, 5.7k, 440 and 260 ohm resistors, plus 30 µF and 44 µF caps. The BOM lists the closest ones you can actually buy.
- The 22 µF caps on the 12 V rail need to be 25 V parts. 1206 would hold up better than 0805 at that voltage.
- I need to check the inductor saturation currents, and I haven't picked a fuse value yet.

## Parts list

Prices are for one piece in rupees, with GST where the shop shows it. "check" means I didn't have a price, so look it up on the link. Links marked "search" go to a search page on that shop. The same list is in [`bom.csv`](bom.csv).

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
