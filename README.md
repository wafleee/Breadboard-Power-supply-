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
2. Order the parts from `bom.csv`. Most of it comes from Robu. The two TI chips Robu doesn't have, the Würth switches, the fuse and the female headers come from Mouser India.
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

Everything comes from two shops: Robu, and Mouser India for the parts Robu doesn't sell. Prices are what each shop listed for one piece in December 2026, in rupees. The male header is one 40-pin strip, which covers both 2x2 headers. The full list with notes is in [`bom.csv`](bom.csv).

The TPS62160DSGR was out of stock at Robu, Mouser and element14 when I checked. If it's still out of stock, the TPS62170DSGR uses the same footprint and Robu has it, but it only does 0.5 A.

| Ref | Qty | Part | Manufacturer part | Shop | Price (₹) | Total (₹) |
|---|---|---|---|---|---|---|
| U1 | 1 | BQ25886 2S boost charger (VQFN-24) | TI BQ25886RGER | [Mouser India](https://www.mouser.in/ProductDetail/595-BQ25886RGER) | 353.5 | 353.50 |
| U2 | 1 | TPS62160 buck, adjustable (WSON-8 2x2) | TI TPS62160DSGR | [Robu](https://robu.in/product/tps62160dsgr-texas-instruments-dc-dc-switching-step-down-regulator-adjustable-3v-17vin-2-25-mhz-0-9v-6v-1aout-wson-8/) | 77 | 77.00 |
| U3 | 1 | TPS61088 boost (VQFN-20) | TI TPS61088RHLR | [Robu](https://robu.in/product/tps61088rhlr-texas-instruments-boost-type-adjustable-4-5v12-6v-2-7v12v-10a-vqfn-20-ep3-6x4-6-dc-dc-converters-rohs/) | 205 | 205.00 |
| U4 | 1 | BQ29209 2S overvoltage + balancing (SON-8 3x3) | TI BQ29209DRBR | [Mouser India](https://www.mouser.in/ProductDetail/595-BQ29209DRBR) | 109.87 | 109.87 |
| Q1 | 1 | N-MOSFET 30 V (SOT-23) | HUASHUO AO3400A | [Robu](https://robu.in/product/1-month-warranty-414/) | 4.5 | 4.50 |
| F1 | 1 | Resettable fuse 2 A, 16 V (1812) | Bel Fuse 0ZCG0200AF2B | [Mouser India](https://www.mouser.in/ProductDetail/530-0ZCG0200AF2B) | 31.53 | 31.53 |
| J1 | 1 | USB-C 6-pin power-only (SMD) | Generic 6-pin USB-C | [Robu](https://robu.in/product/usb-3-1-type-c-6-pin-for-power-charging-reversible-connector-pack-of-5/) | 4 | 4.00 |
| J2 J7 | 2 | 2x2 male header (cut from strip) (2.54 mm) | 1x40 berg strip | [Robu](https://robu.in/product/1x40-berg-strip-male-connector/) | 4.99 | 4.99 |
| J3 J4 J5 J6 | 4 | 1x2 female header (2.54 mm) | Same Sky SSK02-FPH-254-A2 | [Mouser India](https://www.mouser.in/ProductDetail/179-SSK02FPH254A2) | 22.93 | 91.72 |
| SW2 SW3 | 2 | Slide switch SPDT, vertical (10 x 2.5 mm THT) | Wurth 450301014042 | [Mouser India](https://www.mouser.in/ProductDetail/710-450301014042) | 205.41 | 410.82 |
| SW1 | 1 | Slide switch SPDT, right-angle (10 x 2.5 mm THT) | Wurth 450302014072 | [Mouser India](https://www.mouser.in/ProductDetail/710-450302014072) | 232.16 | 232.16 |
| BT1 BT2 | 2 | 18350 Li-ion cell 900 mAh (-) | Orange ICR18350 | [Robu](https://robu.in/product/orange-a-grade-icr18350-900mah-4c-li-ion-battery/) | 279 | 558.00 |
| D1 D2 | 2 | LED, red (0603) | Lite-On LTST-C191KRKT | [Robu](https://robu.in/product/ltst-c191krkt-lite-on-20ma-54mcd-water-clear-55%e2%84%8385%e2%84%83-631nm-red-130-75mw-2v-0603-led-indication-discrete-rohs/) | 2 | 4.00 |
| L1 | 1 | 1 uH, 3.8 A (1008) | Murata DFE252012P-1R0M=P2 | [Robu](https://robu.in/product/dfe252012p-1r0mp2-murata-power-inductor-smd-1-%c2%b5h-shielded-3-8-a1008-2520-metric/) | 4 | 4.00 |
| L2 | 1 | 2.2 uH, 3.3 A (1008) | Murata DFE252012F-2R2M=P2 | [Robu](https://robu.in/product/dfe252012f-2r2mp2-murata-power-inductor-smd-2-2-%c2%b5h-shielded-3-3-a/) | 3.23 | 3.23 |
| L3 | 1 | 1.0 uH, 3.8 A (design says 1.2 uH) (1008) | Murata DFE252012P-1R0M=P2 | [Robu](https://robu.in/product/dfe252012p-1r0mp2-murata-power-inductor-smd-1-%c2%b5h-shielded-3-8-a1008-2520-metric/) | 4 | 4.00 |
| C15 C16 C17 | 3 | 22 uF 25 V X5R (0805) | FH 0805X226M250NT | [Robu](https://robu.in/product/0805x226m250nt-fh-25v-22uf-x5r%c2%b120-0805-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs/) | 14 | 42.00 |
| C3 C6 C10 | 3 | 22 uF 16 V X5R (0805) | Samsung CL21A226KOQNNNE | [Robu](https://robu.in/product/cl21a226koqnnne-samsang-16v-22uf-x5r-%c2%b110-0805-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs/) | 10 | 30.00 |
| C2 C7 C8 C9 | 4 | 10 uF 16 V X7R (0805) | Yageo CC0805KKX7R7BB106 | [Robu](https://robu.in/product/cc0805kkx7r7bb106-yageo-16v-10uf-x7r-%c2%b110-0805-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs/) | 4.62 | 18.48 |
| C5 | 1 | 4.7 uF 16 V X7R (0805) | Murata GRM21BR71C475KE51L | [Robu](https://robu.in/product/grm21br71c475ke51l-murata-electronics-16v-4-7uf-x7r-%c2%b110-0805-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs/) | 1.82 | 1.82 |
| C13 | 1 | 2.2 uF 16 V X7R (0805) | Murata GCM21BR71C225KA64L | [Robu](https://robu.in/product/gcm21br71c225ka64l-murata-electronics-16v-2-2uf-x7r-%c2%b110-0805-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs-2/) | 1.45 | 1.45 |
| C1 C14 | 2 | 1 uF 25 V X5R (0603) | Samsung CL10A105KA8NNNC | [Robu](https://robu.in/product/cl10a105ka8nnnc-samsung-electro-mechanics-smd-multilayer-ceramic-capacitor-1-%c2%b5f-25-v-0603-1608-metric-%c2%b1-10-x5r-cl/) | 0.99 | 1.98 |
| C11 C12 C20 C21 C23 | 5 | 100 nF 50 V X7R (0603) | Samsung CL10B104KB8NNNC | [Robu](https://robu.in/product/cl10b104kb8nnnc-samsang-50v-100nf-x7r-%c2%b110-0603-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs/) | 0.89 | 4.45 |
| C22 | 1 | 330 nF 25 V X7R (0603) | Samwha CS1608X7R334K250NRB | [Robu](https://robu.in/product/cs1608x7r334k250nrb-samwha-25v-330nf-x7r-0603-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs/) | 0.22 | 0.22 |
| C4 C19 | 2 | 47 nF 100 V X7R (0603) | CCTC TCC0603X7R473K101CT | [Robu](https://robu.in/product/tcc0603x7r473k101ct-cctc-smt-ceramic-capacitors-0603-x7r-473k47nf%c2%b110-rated-voltage100v-thickness0-80mm-tape/) | 0.41 | 0.82 |
| C18 | 1 | 1.5 nF 50 V C0G (0603) | CCTC TCC0603COG152J500CT | [Robu](https://robu.in/product/tcc0603cog152j500ct-cctc-smt-ceramic-capacitors-0603-cog-152j1-5nf%c2%b15-0-rated-voltage50v-thickness0-80mm-tape/) | 0.46 | 0.46 |
| R1 R2 | 2 | 5.1 k 1% (0603) | Yageo RC0603FR-075K1L | [Robu](https://robu.in/product/rc0603fr-075k1l-yageo-100mw-thick-film-resistors-75v-%c2%b1100ppm-%e2%84%83-%c2%b11-5-1k%cf%89-0603-chip-resistor-surface-mount-rohs/) | 0.2 | 0.40 |
| R9 R19 R20 | 3 | 100 k 1% (0603) | Yageo RC0603FR-07100KL | [Robu](https://robu.in/product/rc0603fr-07100klyageosmd-chip-resistor-100-kohm-%c2%b1-1-0603-1608-metric-thick-film-general-purpose-pack-of-10/) | 0.46 | 1.38 |
| R4 R11 R13 | 3 | 150 k 1% (0603) | Yageo AC0603FR-07150KL | [Robu](https://robu.in/product/ac0603fr-07150kl-yageo-res-thick-film-0603-150k-ohm-1-0-1w1-10w-%c2%b1100ppm-c-pad-smd-t-r-automotive-aec-q200/) | 0.14 | 0.42 |
| R16 R18 | 2 | 56 k 1% (0603) | Yageo RC0603FR-0756KL | [Robu](https://robu.in/product/rc0603fr-0756kl-yageo-res-thick-film-0603-56k-ohm-1-0-1w1-10w-%c2%b1100ppm-c-pad-smd-t-r/) | 0.23 | 0.46 |
| R8 | 1 | 10 k 1% (0603) | Yageo RC0603FR-0710KL | [Robu](https://robu.in/product/rc0603fr-0710kl-yageo-res-thick-film-0603-10k-ohm-1-0-1w1-10w-%c2%b1100ppm-c-pad-smd-t-r/) | 0.24 | 0.24 |
| R10 | 1 | 470 k 1% (0603) | Yageo AC0603FR-07470KL | [Robu](https://robu.in/product/ac0603fr-07470kl-yageo-smd-chip-resistor-470-kohm-%c2%b1-1-100-mw-0603-1608-metric-thick-film-general-purpose/) | 0.28 | 0.28 |
| R12 | 1 | 768 k 1% (design says 770 k) (0603) | Yageo RC0603FR-07768KL | [Robu](https://robu.in/product/rc0603fr-07768kl-yageo-smd-chip-resistor-768-kohm-%c2%b1-1-100-mw-0603-1608-metric-thick-film-general-purpose/) | 0.12 | 0.12 |
| R15 | 1 | 499 k 1% (design says 500 k) (0603) | Yageo AC0603FR-07499KL | [Robu](https://robu.in/product/ac0603fr-07499kl-yageo-res-thick-film-0603-499k-ohm-1-0-1w1-10w-%c2%b1100ppm-c-pad-smd-t-r-automotive-aec-q200/) | 0.15 | 0.15 |
| R17 | 1 | 360 k 1% (0603) | Yageo RC0603FR-07360KL | [Robu](https://robu.in/product/rc0603fr-07360kl-yageo-smd-chip-resistor-360-kohm-%c2%b1-1-100-mw-0603-1608-metric-thick-film-general-purpose/) | 0.09 | 0.09 |
| R14 | 1 | 255 k 1% (0603) | Yageo RC0603FR-07255KL | [Robu](https://robu.in/product/rc0603fr-07255kl-yageo-100mw-thick-film-resistors-75v-%c2%b1100ppm-%e2%84%83-%c2%b11-255k%cf%89-0603-chip-resistor-surface-mount-rohs/) | 0.12 | 0.12 |
| R7 | 1 | 30.1 k 1% (0603) | Yageo RC0603FR-0730K1L | [Robu](https://robu.in/product/rc0603fr-0730k1l-yageo-res-thick-film-0603-30-1k-ohm-1-0-1w1-10w-%c2%b1100ppm-c-pad-smd-t-r/) | 0.25 | 0.25 |
| R6 | 1 | 5.23 k 1% (0603) | Walsin WR06X5231FTL | [Robu](https://robu.in/product/wr06x5231ftl-walsin-100mw-thick-film-resistors-75v-%c2%b1100ppm-%e2%84%83-%c2%b11-5-23k%cf%89-0603-chip-resistor-surface-mount-rohs/) | 0.1 | 0.10 |
| R5 | 1 | 5.76 k 1% (design says 5.7 k) (0603) | Yageo RC0603FR-075K76L | [Robu](https://robu.in/product/rc0603fr-075k76l-yageo-100mw-thick-film-resistors-75v-%c2%b1100ppm-%e2%84%83-%c2%b11-5-76k%cf%89-0603-chip-resistor-surface-mount-rohs/) | 0.12 | 0.12 |
| R3 | 1 | 383 ohm 1% (0603) | Yageo RC0603FR-07383RL | [Robu](https://robu.in/product/rc0603fr-07383rl-yageo-100mw-thick-film-resistors-75v-%c2%b1100ppm-%e2%84%83-%c2%b11-383%cf%89-0603-chip-resistor-surface-mount-rohs/) | 0.08 | 0.08 |
| R22 | 1 | 442 ohm 1% (design says 440) (0603) | Yageo RC0603FR-07442RL | [Robu](https://robu.in/product/rc0603fr-07442rl-yageo-smd-chip-resistor-442-ohm-%c2%b1-1-100-mw-0603-1608-metric-thick-film-general-purpose/) | 0.12 | 0.12 |
| R21 R23 | 2 | 261 ohm 1% (design says 260) (0603) | Yageo RC0603FR-07261RL | [Robu](https://robu.in/product/rc0603fr-07261rl-yageo-100mw-thick-film-resistors-75v-%c2%b1100ppm-%e2%84%83-%c2%b11-261%cf%89-0603-chip-resistor-surface-mount-rohs/) | 0.12 | 0.24 |
| R24 | 1 | 1 k 1% (0603) | Yageo RC0603FR-071KL | [Robu](https://robu.in/product/rc0603fr-071kl-yageo-res-thick-film-0603-1k-ohm-1-0-1w1-10w-%c2%b1100ppm-c-pad-smd-t-r/) | 0.23 | 0.23 |
| R25 | 1 | 100 ohm 1% (0603) | Yageo RC0603FR-07100RL | [Robu](https://robu.in/product/rc0603fr-07100rl-yageo-res-thick-film-0603-100-ohm-1-0-1w1-10w-%c2%b1100ppm-c-pad-smd-t-r/) | 0.24 | 0.24 |
| | | | | | **Total** | **2205.04** |

That total is just parts. Shipping and the PCB are extra.
