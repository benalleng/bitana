# Manufacturing files: Bitana rev 0.1 (Compute Blade form factor, PoE + Ethernet)

These files are for Bitana, a Compute Blade form-factor derivative of the Bitaxe Gamma (branch
`computeblade-poe`). They do not build a stock Gamma. See `doc/computeblade-port.md` for the design notes.

## Files

| File | Contents |
|---|---|
| `gerbers/bitana-*.gbr` | Gerber X2: F/In1/In2/B copper, mask, paste, silkscreen, Edge.Cuts |
| `gerbers/bitana-job.gbrjob` | Gerber job file (stackup and layer order) |
| `gerbers/bitana-PTH.drl`, `-NPTH.drl` | Excellon drill, metric, absolute origin, plated and non-plated holes in separate files |
| `gerbers/*-drl_map.pdf` | Drill maps |
| `bitana-BOM.csv` | Grouped BOM: Qty, Reference, Value, PARTNO (MPN), DK (DigiKey), LCSC |
| `bitana-pos.csv` | KiCad placement file (mm, both sides) |
| `bitana-CPL-JLC.csv` | The same placements with JLCPCB CPL column names |
| `bitana_ibom.html` | Interactive BOM (InteractiveHtmlBom) |

## PCB order

* 4 layers, 1.6 mm, **JLCPCB stackup JLC04161H-7628**: 1 oz outer, 0.5 oz inner, 0.2104 mm 7628 prepreg.
  In1 = 5V plane, In2 = GND plane.
* Size 250.0 × 42.5 mm (Compute Blade outline, with edge notches). Board outline is on `Edge_Cuts`.
* Impedance control is **not required**. The Ethernet pairs (W5500 ↔ magjack) are 6–25 mm long and are not
  impedance-controlled by design (see "Electrical review" in the doc). Still select JLC04161H-7628, because
  the planes and isolation were designed around it.
* Surface finish: ENIG is recommended (flatness for the BM1370 LGA and the fine-pitch parts).
* Minimum drill is 0.3 mm. The inherited TPS546 (U2) thermal vias have a 0.05 mm annular ring, the same as upstream.
* PoE isolation: keep the 2 mm primary/secondary gap. No plane is poured under the "PoE primary" rule areas.

## Assembly notes

* Parts are on both sides. **The bottom side has a 1.8 mm height limit** (blade wall). The bottom parts are ≤ 1.8 mm max; C43
  (CL31A107MQHNNNE, 1.6 ± 0.2 mm) sits in the rear half, which has 2.4 mm. Do not substitute taller parts.
* THT parts: U14 (Ag5405), J8 (ARJP11A magjack), J6 (fan socket). **Cut pin tails flush (≤ 1.5 mm including
  fillet) on the bottom side.**
* H3–H6 are SMT steel studs (Würth 9774005151R, M2.5, 0.5 mm). They are reflowed on the top side and supplied
  with a polyimide pick-up tape; remove the tape after reflow. They mount the custom heatsink.
* U8 (BM1370) has no part number in the BOM; it is sourced separately, as for the stock Bitaxe.
* No PARTNO/DK yet: L1 and U7 have an MPN but no DigiKey number (as upstream). H3–H6 have no DigiKey number
  (DigiKey stock unconfirmed; fallback 9774015151R, DK 732-7068-1-ND).
* J6: Würth 613004243121 (the Compute Blade fan-unit mate). DigiKey stock is thin (~550); any 2×2 2.54 mm
  right-angle female header with the same footprint works.
* The LCSC column is mostly empty. For JLC assembly, map parts by MPN, or fill in LCSC numbers first.
  Check the CPL rotations in JLC's preview; some library footprints need a rotation offset.
