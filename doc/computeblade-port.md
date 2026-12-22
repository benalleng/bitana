# Bitaxe Gamma → Compute Blade form factor (PoE, wired Ethernet)

Goal: rework the Gamma to fit the Uptime Lab Compute Blade v1 mk4 form factor (BladeRunner
chassis), run on PoE+, and use wired Ethernet from the ESP32-S3 instead of Wi-Fi. The barrel
jack goes away.

Work lives in this project (`BitaxeGamma_archive/bitaxeGamma`). The project files were renamed to `bitana.*` (Bitana rev 0.1).

## Board orientation (this project)

* Outline: 250 × 42.5 mm. Edge.Cuts runs x 25.978–275.978, y 23.018–65.518.
* **KiCad F.Cu = blade TOP side** (about 14.3 mm height budget): J5 USB-C, U8 BM1370 + heatsink,
  U4 ESP32, L1, J4.
* **KiCad B.Cu = blade BOTTOM side** (about 3 mm budget): U2 TPS546 + passives.
* The whole board was flipped top↔bottom on 2026-12-17 so that it matches the CB STEP top view.
  All old tracks were removed. Pre-flip copy: `/tmp/opencode/arch/user-preflip.kicad_pcb`.
* Front (RJ45 end) = left. Rear (fan-unit end) = right.
* STEP → KiCad: `x = 25.978 + X_step`, `y = 65.518 − Y_step`.
* USB-C notch: the edge notch exists so the J5 receptacle sits recessed for plug access; it must
  move with J5. (The CB has a notch at STEP X 207.1, bottom edge; not reproduced, not needed for fit.)

## Mechanical reference (CB v1 mk4 STEP, `models/blade/v1.0-mk4/v1.0_mk4_Basic.step`)

| Feature | STEP (X, Y) | KiCad (this board) |
|---|---|---|
| RJ45 (CB J6) | x 0.43–22.03, y 2.57–18.77 | x 26.4–48.0, y 46.7–62.9 |
| Button (CB S2) | x 0.1–6.2, y 27.67–34.97 | x 26.1–32.2, y 30.5–37.8 |
| Edge LED | x 0–1.01, y 22.3–25.5 | x 26.0–27.0, y 40.0–43.2 |
| PoE module zone (CB U8, Ag5405) | x 90.8–148.1, y 0.49–18.25 | x 116.8–174.1, y 47.3–65.0 |
| Rear fan-unit conn (CB J10) | x 229.7–242.3, y 2.7–8.3 | x 255.7–268.3, y 57.2–62.8 |
| Front holes d3.0 | (4.225, 38.536), (13.225, 38.536) | (30.20, 26.98), (39.20, 26.98) |
| RJ45 pegs d3.25 | (11.375, 4.91), (11.375, 16.43) | (37.35, 60.61), (37.35, 49.09) |

Before ordering, check the rail edge keepout against the real chassis. The current guess is 2 mm.
The Ag5405 is a vertical SIL module (57 × 18 × 14 mm). The CB's "−5.9 mm" is only its pin length;
no board cutout is needed.

## Height notes after the flip

* L1 (SLC1175) and J4 were moved to F.Cu (top). L1 now sits over U2 (B.Cu), so SW/VOUT need via
  arrays sized for the full core current. Consider moving the whole power stage to the top later.
* J4 was moved to x 86.2–89.8, y 40–56.4 (between U4 and SW1).
* (Superseded: the power stage later moved to F.Cu; see "Enclosure fit and heatsink" for the
  current bottom-side budget.)
* U2 thermal vias (0.4 mm pad / 0.3 mm drill) are flagged by DRC for 0.05 mm annular ring. This
  geometry is unchanged from the original footprint.

## Power: Silvertel Ag5405 (Ag5400 series), the module validated on the Compute Blade

* "Ag5400" is the series name; the CB STEP model is named `Ag5400 (3)`. The CB docs and
  changelog list the fitted part as **Ag5405**, which is the 5 V output variant. The BOM must
  call out Ag5405.
* IEEE 802.3at Class 4 PD, 5.0 V out (ADJ pin trims it), 5.1 A, 25.5 W, isolated, SIL module.
* Ag5405 +VDC → the existing /5V rail, replacing J1 (barrel jack) and the U1 polarity part.
* 470–1000 µF on the output with ESR ≤ 300 mΩ (polymer). Input: the ARJP11A magjack's internal
  mode A+B bridges deliver V+/V− (pins 9/10), so no external bridges are needed.
* Budget: about 23 W at 5 V. A stock Gamma is fine. Overclocking needs a firmware power cap. On
  an 802.3af PSE (13 W) the board must run at low power.
* Package: 10-pin SIL, 2.54 mm pitch (pins 1–6 | 30.48 mm gap | pins 7–10), 1.1 mm holes. The
  body is 57.3 × 14 mm, and the keep-out area is 62 × 19.5 mm. On the CB it is mounted on the top
  side, +14.35 / −5.9 mm.

## Ethernet: ESP32-S3 + W5500 (SPI)

* The ESP32-S3 has no EMAC, so use a W5500 over SPI. ESP-IDF provides `esp_eth_mac_new_w5500`.
* Needs 3.3 V at about 130 mA, a 25 MHz crystal, SPI (SCLK/MOSI/MISO/CS) + INT + RST.
* Candidate free S3 GPIOs: 4–10, 12, 14–16, 21, 35–38, 45, 46. Avoid strapping pins 45/46.
  Avoid 35–37 on N8R8/octal-PSRAM variants.
* The RJ45 must be PoE-rated with the magnetics centre taps brought out (same idea as CB J6).
* Keep the 1500 V isolation barrier between the PoE input side and the 5 V side.

## Schematic status (2026-12-17)

* Root sheet: J1 (barrel jack) and U1 (polarity graphic) removed. The new sheet `Ethernet_PoE`
  (`ethernet.kicad_sch`) has its 5V output on the old J1 pin-1 wire (feeds Power VIN/5V + TP1), and
  3V3 comes in by label.
* `ethernet.kicad_sch`:
  * U13 W5500, Y1 25 MHz.
  * J8 Abracon ARJP11A-MASA-B-A-EMU2 PoE magjack. Its internal bridges output V+ (pin 9) and V− (pin 10).
  * D3 SMAJ58CA TVS (SMA, 400 W; top side at U14 pins 4–6), C71 10 nF 100 V, C70 1 nF 2 kV (Bob-Smith/CGND to GND).
  * U14 Ag5405 + C72 470 µF polymer.
  * U15 LTV-357T opto for AT-DET.
  * Part references used: R26–R37, C54–C68, C70–C74, FB1–FB3, D3, J8, Y1, U13–U15 (no C69, D1 or D2).
* New library items: `bitana:Ag5405` symbol, `bitana:Silvertel_Ag5400_SIL-10` footprint.
* ESP32 (U4) GPIO assignment (global labels; the no-connect flags were removed):

| Signal | GPIO | Module pin |
|---|---|---|
| ETH_SCLK | GPIO4 | 4 |
| ETH_MOSI | GPIO5 | 5 |
| ETH_MISO | GPIO6 | 6 |
| ETH_CS | GPIO7 | 7 |
| ETH_INT | GPIO15 | 8 |
| ETH_RST | GPIO16 | 9 |
| POE_AT (low = 802.3at) | GPIO8 | 12 |

* ERC: no new violations compared with the original project (the existing warnings remain).
* Verified against the ARJP11A datasheet: 1 TD+, 2 TD−, 3 RD+, 4 TCT, 5 RCT, 6 RD−, 7 Bob-Smith,
  9 V+, 10 V−, LEDs 13→14 green (link), 11→12 yellow (activity).

## Front-end layout (applied 2026-12-17)

F.Cu (blade top), front = left. Backup before this step: `/tmp/opencode/arch/pre-sync.kicad_pcb`.

* J8: **Abracon ARJP11A-MASA-B-A-EMU2**. It replaced the Pulse JK00177NL. It is 10/100 with
  internal PoE bridges (so D1/D2 were removed) and is the same size as the CB jack. Its pegs are
  at the CB position (x 37.35, y 49.1/60.6), with the face at the left edge.
* U14 Ag5405: pin 1 at (48.5, 31.5), behind the front holes H7/H8. Pins 1–3 (PoE in) face the
  jack, pins 7–10 (5V) face the TPS546. C72 sits below the output pins.
* U13 W5500 at x 54.5–64.9 (bottom band). TX/RX termination (R30–R34, C65–C68) sits in the channel
  between J8 and U13; decoupling caps are at their supply pins; Y1 + load caps by XI/XO (pins 30/31)
  in the space the WROOM-1U freed. LED resistors R35/R36 on B.Cu by the J8 LED pins.
* U4 ESP32-S3-WROOM-1U-N16R8 (no PCB antenna; the U.FL is left empty and Wi-Fi must stay off). It is rotated 90° (x 69–90, bottom band).
* J5 USB-C, SW1/SW2, J4, J3, J2 moved to x 90–120. H1 moved to (31, 37.5). Top fiducials: FID5 (38.5, 41.5), FID6 (150, 26), FID7/FID8 at the rear.
  The logo is on B.Cu at x 239, y 24.
* C71, R37 are on B.Cu under the Ag5405 input pins (D3 now on F.Cu, see "D3 back to SMAJ58CA"). U15 is on F.Cu at (38.35, 33.2) rot 180,
  between H1 and the Ag5405. It straddles the isolation boundary: pins 1/2 (primary) face the
  Ag5405 inputs, and pins 3/4 (secondary) face H1 (GND). The B-side test points and ESP32
  passives (TP5–TP11, C22, C24, C25, R16) were moved under the module body.
* Planes: In1 = 5V, In2 = GND, both full-board (the fills clip to the outline). Rule area
  "PoE primary - no planes" (all 4 Cu layers, no zone fills, tracks and vias allowed) covers:
  * U14 pins 1–6, D3, C71 and the U15 LED side;
  * a POE_VIN± routing corridor at x 38.7–41.9, west of J8's MDI pins;
  * J8 pins 7/9/10.

  No secondary plane lies under primary copper. Route POE_VIN± from J8 pins 9/10 inside that corridor.
* 5V feed: U14 pin 8 → In1 plane → TPS546 input caps C2–C4 (~32 mm). U14 pins 7/8/10 are set
  to solid (no thermal relief) plane connections for the ~5 A load. The 5V fill is one island.
* Stackup: JLCPCB JLC04161H-7628, 1.6 mm, the same nominal thickness as the CB board (1.546 mm in the CB STEP).
  * Layers: 1 oz outer, 0.2104 mm 7628 prepreg (εr 4.4), 0.5 oz inner, 1.065 mm core (εr 4.6).
  * Inner copper stays 0.5 oz, as in JLC's impedance-controlled build. The 5V feed loss on In1 is
    ≈1.1 mΩ, about 6 mV at 5 A.
* Net classes:
  * ETH_MDI (TXP/N, RXP/N, RDP/N): 0.22 mm diff pairs, 0.18 mm gap. The IPC-2141 estimate is ≈100 Ω
    with solder mask. Confirm with the JLC impedance calculator if ordering controlled impedance.
  * POE_PWR (POE_VIN±): 0.5 mm tracks.
* USB-C notch (R9.43, original Gamma geometry) on the top edge at x 101.8–118.0, J5 recessed in it at
  (109.875, 29.3) rot 180 — same J5-to-notch relation as the original board.
* PoE isolation: `bitana.kicad_dru`, rule "PoE isolation barrier".
  * The primary nets (POE_*, CGND, U14 pins 4–6) must keep ≥ 2 mm from every other net, on all
    copper layers. The rule applies to zone fills, tracks, vias and pads.
  * J8, U15 and C70 are excluded internally because they are rated barrier parts.
  * R37 moved to (61.6, 39.0) to meet the rule.
* Power stage (Power sheet: U2, L1, C1–C20, R1–R15, T1, TP3/TP4) was moved to F.Cu as one block,
  mirrored about its centre, so the original arrangement is kept. Backup: `/tmp/opencode/arch/pre-pwr.kicad_pcb`.

## 3D fit check (2026-12-17, STEP export + datasheet heights)

Top side (F.Cu, budget ≈ 14.3 mm):

| Part | Height |
|---|---|
| U14 Ag5405 | 14.35 (datasheet; same as CB) |
| J8 ARJP11A | 13.84 (datasheet) |
| C72 | 10.6 |
| L1 | 7.1 |
| J6 | 5.2 |
| J3 + OLED | 5.1 |
| J5 USB-C | 3.4 |
| U4 WROOM-1U | 3.2 |

## Enclosure fit and heatsink (2026-12-18)

Measured from the BladeRunner 19" Mark IV STLs (`~/Documents/Coding/BladeRunner`):

* Each fan-unit bay is 42.5 mm wide inside, with solid full-depth walls between bays. It holds
  two blade slots (rail grooves 1.8 mm wide, 22.0 mm pitch) and has no divider.
* Floor and ceiling are at about 2.1 / 43.4 mm. In the front 150 mm, a 1.7 mm rail lip sits
  next to each groove.
* Plan: **one blade per bay**, in the slot whose top side faces the empty slot.
  * Top side: 38.7 mm to the bay wall.
  * Bottom side: **2.0 mm to the wall in the front half, 2.4 mm in the rear half**.
* Heatsink envelope (custom part, drawn on User.Drawings):
  * Base and fins at x 156–238, y 26.0–62.5 (36.5 mm, clearing the empty slot's rail lips).
  * Height ≤ 37.5 mm above the PCB, including TIM. Fins run front to rear.
  * Mount on H3–H6 (48 × 25 mm): Würth WA-SMSI SMT studs, **9774005151R** (M2.5 internal thread, Ø5.1 mm,
    0.5 mm above the PCB, 1.4 mm peg into a Ø3.7 mm NPTH, Ø6.0 mm solder ring on F.Cu). This is the same
    stud family the Compute Blade uses for its CM4 (CB: 3 mm, 9774030151R). Nothing protrudes on the bottom.
  * Heatsink stack: the die (U8) is 0.73 mm above the PCB. With thermal paste or a pad, a **flat-bottomed** heatsink sits about
    0.8–1.0 mm up and floats 0.3–0.5 mm above the stud tops, so no pedestal is needed. Clamp with M2.5 screws plus springs (or
    shoulder screws plus springs) from the top. The springs set die pressure, and the studs never bottom out.
  * Stud thread is through (0.5 + 1.4 mm ≈ 4 threads, max 0.35 N·m). Size the screws so the tip ends inside the
    stud. A screw passing through can protrude ≤ 1.8 mm below the board.
  * Fallback if 9774005151R is hard to get: 9774015151R (1.5 mm, DigiKey 732-7068-1-ND, ~97k stock) with a
    ~0.9 mm pedestal on the heatsink.
  * The /3V3 and /TX F.Cu tracks under H5 were doglegged to y 61.0 / 61.55 to clear the solder ring.

Bottom side (B.Cu), budget 1.8 mm:

* For the 2.0 mm wall gap:
  * D3 → SMA6F58CA (1.0 mm). It can't go on top: its spot is under the Ag5405 keep-out. (Superseded: D3 is back on top as SMAJ58CA.)
  * U15 → moved to F.Cu.
  * C51 (47 µF 1210, CL32A476KOJNNNE, fan 5V bulk) → moved to F.Cu at (250.3, 61.0), next to
    J6, outside the heatsink envelope. It has vias to the In1 (5V) and In2 (GND) planes.
* Tallest remaining parts: C43 (1206, rear half, 2.4 mm room), C70 (1206 2 kV, front; check the
  part's height ≤ 1.8 mm), 0805s ≤ 1.45 mm.
* THT pin tails (J8, U14, J6, H*) must be cut flush (≤ 1.5 mm including the fillet).
* J3 OLED: the 0.91" display model reaches −4.8 mm, and the display is not visible inside the
  chassis anyway. Consider fitting J3 without the display (DNP), or as a debug-only part.

Note: KiCad 10 ships no 3D models for RJ45_Abracon_ARJP11A or ESP32-S3-WROOM-1U, and there is no
model for the Ag5405, so their heights above come from the datasheets.

## Routing status (2026-12-17)

* Restored the original Gamma routing (git `f04c421`) for parts that moved as rigid blocks:
  * Blocks: power stage (41 parts), BM1370 + decoupling (47), fan (13), U3 3V3 LDO (5).
  * Each block's transform (rotation, translation, mirror with F↔B / In1↔In2 swap) was fitted from
    its pad positions. Script: `/tmp/opencode/scripts/restore_routes.py`.
  * Track clusters touching only one block were kept. Clusters touching moved parts (ESP32, USB,
    headers, front end) were dropped.
  * About 560 track/via items and 5 pours (VDD ×2, SW, GND ×2) were restored.
* VDD bridge, needed because L1 and the BM1370 are now both on F:
  * "VDD bridge" pours on F.Cu (x 152–188) and on B.Cu (x 155–182, under the ASIC decoupling).
  * 18 extra vias at the L1 end; the ASIC end reuses the original via array.
  * Estimated ≈1 mΩ, ≈15 mV at 15 A; the TPS546 remote sense compensates.
* Critical nets were script-routed (`/tmp/opencode/scripts/gridroute.py`). It is a rule-aware grid A*
  router with 2 mm primary isolation, class clearances, hole/edge clearance and 45° output.
  * PoE primary (CGND, POE_VIN±, POE_ATDET) is on B.Cu. VIN± leave J8 pins 9/10 to the right and run
    up x 49.45/50.25 under the termination channel to D3/C71/U14. The left corridor is blocked by the
    J8 shield tab (0.57 mm gap to the peg).
  * CGND: J8 pin 7 → SH (F.Cu, x 40.55, between the pegs and the MDI pins) → C70 via the top-left.
  * Rule area "PoE primary tracks - no planes" (In1+In2, 2.2 mm around the primary tracks/vias). The
    5V and GND fills each remain one piece.
  * MDI: both pairs cross over because of the pin order (U13 N-above-P, J8 P-above-N). The W5500 has
    no auto-MDIX and no stated polarity correction, so they are not swapped. 5 vias in total. The MDI
    nets are 0.22 mm, TCT/RCT 0.25 mm.
* Still unrouted: 208 connections (after the critical nets).
  * GND fan-out: 78.
  * Front end (Ethernet/PoE, ESP32, SPI): ~75.
  * Root-sheet nets (3V3/5V/I2C/UART etc.): ~60.
  * Fan: ~10.
* Bulk routing (2026-12-18), with `/tmp/opencode/scripts/route_all.py`, since Freerouting 2.2.3 failed:
  * Freerouting overflowed its stack in PolylineTrace.combine on the restored power-stage wires.
    A folded-back SW-node segment pair was found and fixed, plus 5 contained duplicate segments,
    but it still crashed.
  * route_all.py is the same rule-aware grid router. It does plane fan-out (GND→In2, 5V→In1, vias
    only on plane copper, never in the PoE no-plane areas), then joins net clusters with A*.
    Power pours (VDD/SW/GND/AGND) are hard obstacles; 3V3 pours are soft.
  * Order used: W5500 signals → fan-out → the remaining signals.
  * Result: 208 → 30 unrouted, DRC clean (only the known T1 / footprint-type items).
  * New net class PWR (0.4 mm, clearance 0.1016) for /3V3 and 3V3A.
* Left for hand routing (30). These need push-and-shove or small part nudges:
  * W5500 corner: 3V3A ×6, W_EXRES, ETH_CS/MISO/INT, LED_ACT/LINK (to R35/R36 under J8), GND on
    U13.3/9/23, C56, R26.
  * Long runs into the power/ASIC area: TX, RST, P_RX, SCL, PMB_ALRT, TEMP_N, 3V3 ×5, 5V ×1.
* Dropped J3 (OLED header) and J4 (ESP32 JTAG header). JTAG is still reachable over USB-C (built-in
  USB-Serial/JTAG), and J2 (TC2030) stays. GPIO39-42 are no-connect. U4 moved to x 81-102, C72 to
  x 103-112, W5500 support passives spread out. Re-routed: 23 unrouted, DRC same as before otherwise.
  * Left for hand routing: W5500 corner (W_EXRES, 3V3A x2, LED_ACT/LINK, GND U13.3/9/29), long runs
    (TX, P_TX, RST, SCL, PMB_ALRT, TEMP_N, 3V3 x7).
  * Some W5500 decoupling caps sit 5-7 mm from their pins; tighten them while hand routing.
* Routing complete (2026-12-18): 0 unrouted. DRC (with schematic parity) matches the pre-routing
  baseline: only the known T1 clearance/shorting item, footprint-type mismatch, field mismatches and
  silk warnings. No PoE isolation violations.
  * U4 rotated 180° (courtyard x 81.4-101.0); pins 1-14 now face right, so the SPI bus runs under the
    module on B.Cu.
  * U13 (W5500) shifted +4 mm right; W5500 passives re-placed around it.
  * C72 moved to (120, 35), rot 90, nearer the TPS546 5 V input (superseded: now at the U14 output pins, see "C72 at U14").
  * R33/R34/C65 (RX termination + RXBIAS cap) moved below the RX pair (x 54-56, y 51-52.5).
  * R26 (W_EXRES 12.4k) moved to B.Cu under U13, on the pin-9 GND via.
  * New In1 "3V3A island" zone (rect 52-72 × 43.3-60.5, priority 5 over the 5 V plane); the 3V3A pins
    via down to it.
  * MDI pairs are confined to y > 43, near J8; TXP uses one F→B crossover under U13.
  * Caveats: some W5500 decoupling caps are still 5-7 mm from their pins. LED_ACT/LINK take long
    detours (up toward y 26-33). SCL cuts through the B.Cu GND pour under U2. Four junction vias are
    flagged `via_dangling` (harmless).
* Note: refill zones with KiCad (`kicad-cli pcb drc --refill-zones --save-board`) or the GUI, not with
  the bare pcbnew ZONE_FILLER, which ignores the custom .kicad_dru isolation rule.

## BOM selection, PoE/Ethernet parts (2026-12-18)

Fields `PARTNO` (MPN) and `DK` (DigiKey) are set in the schematic and on the footprints. Selection rule: prefer the commonly stocked part (DigiKey + LCSC) over the niche best-spec part.

| Ref | Part (PARTNO) | DigiKey | Notes |
|---|---|---|---|
| U14 | Silvertel AG5405 | 5061-AG5405-ND | ~$16; 16-week factory lead time, in stock at DigiKey |
| J8 | Abracon ARJP11A-MASA-B-A-EMU2 | ARJP11A-MASA-B-A-EMU2-ND | ~$9; LCSC C6125670 |
| D3 | Littelfuse SMAJ58CA | SMAJ58CALFCT-ND | Bidirectional 58 V, 400 W, SMA/DO-214AC, 2.1 mm, top side. Direct alternates: Diodes SMAJ58CA-13-F, Vishay SMAJ58CA-E3/61 |
| U15 | Lite-On LTV-357T-B | 160-LTV-357T-BCT-ND | CTR bin B (130–260 %) for margin; needs about 0.33 mA into R37 (10k / 3.3 V) |
| U13 | WIZnet W5500 | 1278-W5500CT-ND | DigiKey US stock was empty (restock expected Mar 2027); LCSC/Mouser carry it |
| Y1 | Abracon ABM8G-25.000MHZ-18-D2Y-T | 535-10275-1-ND | 25 MHz, 18 pF, ±20 ppm tol / ±30 ppm stab, −40…85 °C, 3225, ESR 60 Ω; LCSC C2939753. Replaced ABM8-25.000MHZ-B2-T (±50 ppm, −20…70 °C) on 2026-12-21 so tolerance + stability stays inside Ethernet's ±50 ppm without relying on matched load caps. ABM8-25.000MHZ-D1G-T (±10/±15 ppm) is tighter but not stocked at DigiKey |
| C63, C64 | Murata GRM1555C1H270JA01D | 490-5869-1-ND | 27 pF C0G 0402 (was 18 pF): 27/2 + ~4.5 pF stray ≈ 18 pF CL |
| C70 | Yageo CC1206KKX7RDBB102 | 311-1487-1-ND | 1 nF 2 kV X7R 1206, 1.25 ± 0.2 mm (fits 1.8 mm bottom budget); LCSC C23631 |
| C72 | Chemi-Con APXJ100ARA471MH70G | 565-APXJ100ARA471MH70GCT-ND | 470 µF 10 V polymer, 8 mm dia, 7 mm tall, 15 mΩ, fits the CP_Elec_8x10.5 land. LCSC alternative: Honor Elec HV1A477M0810PZ (C5246517) |
| FB2, FB3 | Yageo RC0805JR-070RL (fitted) | 311-0.0ARCT-ND | PoE input EMC positions in series with V+/V− from J8 (Silvertel Ag5400 Fig. 13), 0805 on F.Cu. Fit 0 Ω by default; for EMC fit TDK MPZ2012S102ATD25 (1 kΩ @ 100 MHz, 1.5 A, 0805) |
| C73, C74 | KEMET C1812C472KGRACTU (DNP) | not set | 4.7 nF 2 kV X7R 1812 Y-cap positions across the isolation barrier (Fig. 13 C2/C3): C73 V+ → 5V, C74 V− → GND. DNP by default; 2.7 mm pad gap keeps the 2 mm isolation rule. DigiKey number still to confirm |

Passives on the Ethernet sheet reuse the project's existing parts where the value already exists: CL05A104KO5NNNC 0.1 µF, CL21A106KOQNNNE 10 µF,
GRM155R61A475MEAAD 4.7 µF, Yageo RC0402 resistors. New ones: CL05B103KB5NNNC 10 nF, CL05B682KB5NNNC 6.8 nF, CL05B223KB5NNNC 22 nF,
CL21B103KCANNNC 10 nF 100 V (C71), BLM18PG121SN1D (FB1), RC0402FR-0712K4L 12.4k 1 % (R26, W5500 EXRES1), RC0402FR-071ML (R29), RC0402FR-07330RL (R35/R36).

## Electrical review (2026-12-18)

* 5V path: U14 pins 7/8/10 are solid-connected to In1 (5V) and In2 (GND). Between U14 and the TPS546 both planes
  stay 33–41 mm wide. At 0.5 oz that is about 1.5 mΩ, or ~8 mV / 40 mW at 5 A. OK.
* C72 (Ag5405 output cap): now right at the module output pins (see "C72 at U14"), + pad 4.5 mm from pin 8, with
  4 vias each into In1 (5V) and 3 into In2 (GND). Before that it sat ~26 mm away; through the plane pair that was already
  only a few nH, so the move is a modest improvement, not a fix. The TPS546 keeps its own 47 µF input caps (C3/C4).
* W5500 decoupling: the 0.1 µF caps are 2.2–2.6 mm from AVDD pins 4/8/11/15/17. Pin 21 and VDD (pin 28) are ~4 mm away;
  TOCAP C61 is 5.1 mm and 1V2O C62 is 5.8 mm. Acceptable.
* Ethernet pairs (W5500 ↔ J8, 6–25 mm): known compromise, left as is.
  * 40–100 % of each pair has no In1/In2 reference. The POE_VIN± keep-out ("PoE primary tracks") runs under the
    termination channel, and parts of the pairs cross the 5V/3V3A pour boundary.
  * Pairs are mostly loosely coupled (17–34 % within 0.6 mm), so the impedance is uncontrolled. TX intra-pair skew is 7.8 mm (~50 ps).
  * For 100BASE-TX at these lengths the signal integrity impact is negligible (the runs are far below the critical length
    for 3–5 ns edges). The cost is somewhat higher EMI and coupling from the PoE input. Fixing it means re-routing
    POE_VIN± out from under the channel. Revisit only if EMC testing shows a problem.
* 3D model for U14: `3d/Silvertel_Ag5405.stpZ`, extracted from the CB v1.0 mk4 STEP (`Ag5400 (3)`, CC BY-SA 4.0;
  attribution in `3d/Silvertel_Ag5405.stpZ.README.txt`). It is aligned to the footprint within 0.12 mm.
  The body is 57.3 × 17.8 mm and 14.35 mm above the board top; the pins reach 5.9 mm below the top (cut flush).
  Every tall part now has a 3D model, so a full STEP export can be used for heatsink design.
* Mechanical check (2026-12-18, full STEP export, all models):
  * J8 and U4 use placeholder boxes (`3d/Placeholder_*.stpZ`; the KiCad library has no models for these footprints).
  * Top side: the tallest parts are U14 14.35, J8 13.84, C72 10.5 (STEP model; the specified APXJ part is 7.0), L1 7.0 and
    J6 5.08 mm, against 38.7 mm of room.
  * Bottom side: the deepest parts are C70/C43 at 1.69 mm (generic 1206 models; the real C70 is ≤ 1.45 mm). Check C43,
    CL31A107MQHNNNE, against its datasheet. Then U5/U6 at 1.64 mm (SOT-23-5) and C71/C24 at 1.33 mm, against 1.8 mm.
  * Heatsink envelope (x 156–238, y 26–62.5): the only top-side part is the ASIC U8, 0.73 mm above the PCB
    (BM1368xx model). Give the heatsink a pedestal onto the die so the base clears the board by ≥ 1 mm
    (tented vias and the copper pour sit under it), and use TIM sized for the pedestal.
  * U8's 3D model is hidden on the board, as it is upstream. Unhide it before a STEP export for heatsink design.
  * The exported board body is 1.52 mm thick (the sum of the stackup layers), not 1.6 mm.
* Silkscreen cleanup (2026-12-18): DRC silk items went from 48 to 0.
  * Deleted orphan texts from the old layout: "5VDC" (barrel jack), the 1 mm GND/5V/TAC/PWM labels (old fan header, now over U4) and "BAP".
  * "601" moved off C72 to (127.8, 33.0).
  * J5/J6 text layer and mirroring fixed; J6 silk clipped at the board-edge notch.
  * SW1 "RESET" label moved below the switch.
  * Reference designators re-placed around their parts (script `silk_fix.py`). Seven refs in the dense W5500/termination
    cluster had no free spot and are hidden on silk (still shown on F.Fab): C56, C65, R27, R29, R31, R32, R34.
* Fab outputs (2026-12-18): `Manufacturing Files/` regenerated for this board: Gerbers, drill (metric), grouped BOM,
  placement plus JLC CPL, iBOM and a README with order and assembly notes (stackup JLC04161H-7628, ENIG, bottom ≤ 1.8 mm,
  flush-cut THT tails). J6 = Würth 613004243121 (the CB fan-unit mate).
* Rename to **Bitana** rev 0.1 (2026-12-18): project files `bitaxeGamma.*` → `bitana.*`, plus all sheet instance paths.
  Title blocks now read Bitana / 0.1, with an attribution comment. Top silk "601" → "v0.1". The Bitaxe logo (bottom
  silk + copper) is removed, pending a Bitana logo; bottom silk carries "Bitana rev 0.1" and "based on Bitaxe Gamma -
  CERN-OHL-S-2.0" in its place. Removing the copper logo also cleared the inherited B.Cu copper_sliver DRC item.
  ERC, DRC and parity are otherwise identical.
* Bitana logo (2026-12-18): `bitana.pretty/Bitana_logo` (board-only, filled silk polygons, 26 × 4.55 mm) converted from
  `doc/logo/Bitana_text.svg`. It is on the **top** silk at (243.0, 39.0), rot 90, outside the heatsink envelope next to H2, with
  "rev 0.1" beside it at x 247.2. The old top "v0.1" (x 127.8) was removed so there is only one revision mark. The attribution
  line ("based on Bitaxe Gamma - CERN-OHL-S-2.0") stays on the bottom silk. No BOM or placement entry.
* C72 at U14 (2026-12-18): the Ag5405 stands upright, so at board level it only occupies the pin row and its own PCB
  (~4 mm). On the transformer side nothing comes down to the board at either pin end (checked against the 3D model; the
  Compute Blade puts its TVS and bulk can in the pin-1 end gap). U14's fab/silk/courtyard (library + board) are now the
  real outline: full box on the board-edge side, +y side notched out for x < 19.4 and x > 47.5 (footprint coords).
  * C72 → (102.4, 39.4), rot 0, in the pin 7–10 notch; + pad toward pin 8. SW1/SW2 → (117.4, 33) / (121.4, 33), rot −90,
    in C72's old spot beside J5, with RESET/BOOT labels above them.
  * Rerouted: EN along y 34.8 (J5 / C72 gap); USB D+ above the C72 pads, then down the 3 mm channel between them; IO0 on
    B.Cu along y 42.1 under C72, via between D+ and D− at (103.1, 42.1), then F.Cu along y 44.3 to J2. Button links are short
    B.Cu stubs into the EN and IO0 nets.
  * D3 initially stayed on B.Cu (superseded the same day, see "D3 back to SMAJ58CA").
* Project libraries renamed (2026-12-18): `bitaxe.pretty` / `bitaxe.kicad_sym` / `bitaxe.kicad_wks` → `bitana.*`, library
  nickname `bitaxe` → `bitana` in all footprint/symbol references, both lib tables and the project file.
* D3 back to SMAJ58CA (2026-12-18): with U14's real outline, the transformer side under pins 4–6 is open, so D3 is a
  standard SMA SMAJ58CA again (400 W; the SOD-123FL SMF58CA was only for the 1.8 mm bottom limit). F.Cu at (58.5, 37.3), rot 90:
  VIN+ top pad, VIN− bottom pad.
  * VIN+: via on pin 1's B.Cu node (49.75, 34.1), then F.Cu 0.5 mm along y 34.1 (0.5 mm below POE_ATDET, 2.04 mm above LED_LINK).
  * VIN−: via (56.6, 37.4) + B.Cu into the C71 VIN− run at x 53.2. Old bottom D3 stubs removed.
  * ≥ 2 mm from LED_LINK and the 3V3 via (61.89, 39.64); the isolation DRC rule passes. C71 stays on B.Cu.
* Remaining DRC items: none are real problems.
  * Inherited from upstream `f04c421`: the T1 short/clearance (no-net copper rectangle across AGND/GND, a net tie),
    and the J5 footprint type mismatch. (The B.Cu copper sliver went away with the logo.)
  * J8 net_conflict: symbol pin 8 is NC and the footprint has no pad 8. Harmless.
  * Schematic parity field mismatches: 0 (fields synced).

## Order of work

1. Schematic: remove J1 and U1. Add the Ag5405 + bridges + bulk cap to `power.kicad_sch`. Add a
   new `ethernet.kicad_sch` with the W5500, 25 MHz crystal, PoE RJ45 and terminations. Assign
   S3 GPIOs.
2. PCB: RJ45 at the front (x 26–48). W5500 near U4. Ag5405 on F.Cu (top), ideally in the CB
   PoE zone. Redraw the inner-plane zones to the new outline (0.5 mm edge clearance). Route.
3. Heatsink selection (≤ 14.3 mm).
4. Firmware: W5500 netif in ESP-Miner, plus a PoE power cap.

## Review fixes (2026-12-21)

* TPS546 power-stage top pours restored (upstream Gamma had them; the block-route restore dropped them):
  * Zone "PWR GND top" (F.Cu, prio 0, solid pad connections) joins U2 PGND pins 13–20, the input-cap grounds
    (C2–C4, C6/C7/C9) and output-cap grounds (C14–C20) directly on top copper. The 11 previously
    orphaned GND stitching vias (row at y≈31.1, around U2) now land in it.
  * Zone "PWR 5V top" (F.Cu, prio 2) joins C2–C4/C6/C7/C9 5V pads to U2 PVIN pins 21–25.
  * SDA moved off F.Cu where it crossed between U2 and C14–C16 and ran beside the SW node at x 150: via at
    (135.0, 41.92) → B.Cu y 36.3 → x 153.5 → via at (153.5, 52.05) onto the existing F.Cu run.
* Zone "ASIC GND bottom" (B.Cu, x 182.9–211, y 33–55) under U8: ties the pad-32 vias and the bottom decoupling
  grounds together. C37–C40/C43 sit inside the B.Cu VDD bridge with 0.4 mm pad gaps and keep their single
  GND via each; moving them would be needed to bring them into the pour.
* Board Setup copper-to-edge clearance 0 → 0.3 mm (it was hiding In1/In2 plane copper at the USB-C notch edge and the
  B.Cu GND zone at the top edge). Removed the GND via at (133.87, 23.58), 0.065 mm from the edge. Zones refilled
  with kicad-cli.
* DRC after: only the known T1 net-tie, J5 footprint type, J8 pin-8 parity, the 3V3 stub at (65.79, 39.54) and
  7 single-layer vias (3V3 ×3, W_XI, W_XO, LED_LINK, IO0). 0 unconnected; PoE isolation rule passes.
* Still open from the review: USB-C CC 5.1k, stud grounding. (Crystal routing, EMC footprints, VDD sense and the
  inner-layer swap: see below.)

### W5500 crystal re-layout (2026-12-21)

* Y1 rotated 90° and moved to (71.2, 50.24) so its pads face U13 pins 30/31. XO (pin 31) runs straight into pad 3;
  XI (pin 30) runs between the two pad rows into pad 1 and on to R29. All XI/XO copper is on F.Cu, about 2.5 mm long, no vias
  (the old route used 4 vias and B.Cu). C64 (XO) sits directly above pad 3; C63 (XI) is right of pad 1; R29 (1 MΩ,
  kept per W5500 datasheet Fig. 3) bridges XI/XO at (74.0, 49.55).
* Grounds: Y1 pad 4 ties to U13 pin 29 (GND) with a short F.Cu track between XI and the pin-28 3V3 run (acts as a guard),
  plus one In2 via. Y1 pad 2, C63 and C64 each have their own GND via. Vias are placed clear of the ETH_CS/MISO/MOSI/SCLK
  B.Cu runs under the crystal.
* Y1 part changed to ABM8G-25.000MHZ-18-D2Y-T (see BOM). C63/C64 stay at 27 pF.

### PoE EMC provisions (2026-12-21)

Follows Silvertel Ag5400 datasheet Fig. 13. The J8 side of the PoE input is now nets `POE_VIN_J+`/`POE_VIN_J-`
(J8 pins 9/10); the module side keeps `POE_VIN+`/`POE_VIN-`.

* FB2/FB3 (0805, F.Cu, right of the J8 body at (51.0, 61.0)/(51.0, 63.2)): J8 pin 9 reaches FB2 over the existing F.Cu hop;
  pin 10 now reaches FB3 on F.Cu. The ferrite outputs return to the B.Cu primary corridor through vias at
  (52.4, 59.9) and (53.0, 63.2). These are ≥2 mm from C68/ETH_RCT and the other secondary copper; the corridor itself is unchanged.
  Fitted with 0 Ω; swap to MPZ2012S102ATD25 if EMC testing needs it.
* C74 (V− → GND, 1812, DNP) is next to FB3 at (56.65, 63.2). Its GND pad goes to an In2 GND via at (60.3, 63.2), outside the primary area.
* C73 (V+ → 5V, 1812, DNP) is under U15 at (39.8, 37.35). It taps the V+ F.Cu run at x 43.23, and its 5V pad goes to a via at
  (37.75, 39.75). To make room, the 3V3 F.Cu track at x 36.9 moved to x 36.6 (its via is now at (36.6, 42.49)).
* Deviation from Fig. 13: D3 (TVS) and C71 stay on the module side of the ferrites, not the bridge side. With 0 Ω fitted
  this is the same circuit. With real ferrites, the TVS still clamps right at the module input.
* Corridor vias were tried first and rejected: on F.Cu the corridor is full of secondary ETH traces, so any primary via there breaks
  the 2 mm rule.
* PWR_FLAGs added on POE_VIN+/− (module side) because the ferrites now sit between J8's power pins and U14.

DRC after items 6 and 7 (refill + schematic parity): the known T1 net-tie, J5 footprint type, J8 pin-8 parity and the
3V3 stub at (65.79, 39.54) remain, plus 5 dangling vias (the W_XI/W_XO ones are gone). 0 unconnected; PoE isolation rule
and the per-layer 2 mm checker pass. ERC is unchanged from baseline (113, none new). Manufacturing Files are stale.

### Inner-layer roles swapped and VDD Kelvin sense (2026-12-21)

* **In1 = GND, In2 = 5V** (was In1 = 5V, In2 = GND). Stackup is F.Cu / 0.21 mm / In1 / 1.065 mm / In2 / 0.21 mm / B.Cu, so
  F.Cu (almost every part and signal) now sits 0.21 mm over solid GND, as on the upstream Gamma. This adds a second
  close return layer for the 15–20 A core loop and puts USB, Ethernet and the W5500 crystal over GND. The "3V3A island" moved
  from In1 to In2 (inside the 5V plane), so In1 is unbroken GND under the W5500. The PoE no-plane rule areas already
  cover In1 and In2 and are unchanged. B.Cu signals now reference the 5V plane; they are slow (SPI, I²C, LED), with one short
  ETH_TXP jog.
* **VDD remote sense moved from the regulator to the ASIC.** VOSNS (via R14) and GOSNS (via R13) now run as a 0.2/0.25 mm
  pair on In2, about 54 mm, from the R14/R13 vias at (139.11, 58.54)/(140.79, 57.91) to U8. The pair splits around one SCL via at
  (143.56, 54.4), enclosing about 1 mm². The old B.Cu run to the regulator-side tap (143.95, 43.3) and its via were removed.
* **Sense nets and net-ties.** The sense nodes are separate nets, so the planes and pours cannot merge into them anywhere:
  `VDD_SENSE` (R14 pin 1, R38, T2, ESP32 U4 pin 38) and `/Power/GND_SENSE` (R13 pin 2, R39, T3). They join VDD/GND only at the ASIC,
  through net-ties (NetTie-2_SMD_Pad0.5mm):
  * T2 (187.19, 47.0): its VDD pad sits on U8 pad 31's left edge; its sense pad drops through a via at (185.9, 47.0) onto the In2 trace.
  * T3 (195.0, 44.62): its GND pad sits on U8 pad 32's right edge; its sense via is at (196.3, 44.62).
  The ESP32 sheet's `VDD` hierarchical pin and label are renamed `VDD_SENSE` (global label), so the IO2 ADC reads VDD at the ASIC.
* **Open-sense fallback.** R38 and R39 are 100 Ω (RC0402FR-07100RL, 311-100LRCT-ND). They tie the sense nets to local VDD/GND at the regulator.
  Normally the low-resistance Kelvin path dominates (about 0.3 Ω against 100 Ω, so roughly 0.1 mV of error). If a sense trace or
  via opens, U2 keeps regulating at the local point (about 35 mV low at the ASIC) instead of running VDD toward 5V.
  Upstream did not need these: it sensed a few mm from the regulator, so there was no long sense line to fail.
  * R38 (B.Cu, 145.2, 42.9): VDD_SENSE comes back on the old B.Cu path from the R14 node. Its VDD side goes through a via at
    (146.5, 42.9) into the F.Cu output-cap/L1 VDD pour. It is on the bottom because there is no top-side room between C14–C16, L1 and the SW pour.
  * R39 (B.Cu, 142.75, 60.72): fed from an In2 branch of GND_SENSE via (142.75, 59.55); GND via at (142.75, 61.9) into In1.
* The earlier In1 keepout around the R13 via was removed; GND_SENSE being its own net makes it unnecessary.
* The sense pair cuts a long thin slot in the In2 5V plane (x 139–190). The plane stays one piece and carries only
  the small U5/U6/fan load east of U2.
* DRC after: unchanged set (T1 net-tie, J5 type, J8 pin-8 parity, 3V3 stub, 5 dangling vias). 0 unconnected; PoE isolation
  checks pass. ERC 116: the 113 baseline plus T2/T3 repeating T1's two known warnings (`bitana:net-tie` not in the library,
  bidirectional pin on the GND PWR_FLAG net).

### J6 fan-unit connector pin order and 3D model (2026-12-22)

* J6's pad rows had been mirrored by hand (pads 3/4 at local y −2.54 instead of the library's +2.54) since the initial
  commit. This put the generic 3D model 2.54 mm off its holes, and it mirrored the pinout relative to the Compute Blade.
* Fixed: pads 1↔3 and 2↔4 swapped back, so the hole positions now match the library pattern. The model offset is y +2.54 so its pins sit in the holes.
  Top view (rear edge to the right), clockwise from top-left: GND, FAN_TACH (CB GPIO13), FAN_PWM (CB GPIO12), 5V, which
  matches a real Compute Blade's fan-unit port. Looking into the socket from the rear gives the same order.
* FAN_PWM now reaches pad 2 (258.29, 61.15) around the body side of the TACH pad (x 259.7). FAN_TACH runs into pad 4 (258.29, 58.61)
  between the rows. The board silk labels are swapped to match (GND/TAC above, 5V/PWM below).
* The socket body overhangs the rounded rear corner slightly in the 3D view (same position as the CB J10 mapping).

### DRC cleanup (2026-12-22)

* T1 (AGND–GND net-tie, `bitana:NetTie-0.25mm`): the footprint had no `net_tie_pad_groups`, so DRC flagged its copper
  bridge as a short and a clearance error. The bridge also overlapped each pad by only about 5 µm. Fixed on the board and in
  `bitana.pretty`: net-tie group "1, 2" declared, and the bridge widened to run pad centre to pad centre.
* 3V3 stub at (65.79, 39.54) joined to the adjacent 3V3 track end (it stopped 0.4 mm short).
* Five single-layer vias that only bridged B.Cu track ends (3V3 at 230.84/43.48, 174.22/61.94, 221.2/43.49; LED_LINK at
  31.02/60.56; IO0 at 77.3/34.85) replaced with short B.Cu segments or removed.
* Remaining DRC items, to be excluded in the DRC dialog: J5 footprint type (USB4105 is a hybrid SMD + THT-shell part; kept SMD
  so it stays in the placement file), and the J8 pin-8 parity warning (pin 8 is NC on the symbol; the footprint has no pad 8).
