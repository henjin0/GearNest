# EPR4-C2 — AI handoff notes

Notes for the next AI agent (Claude, ChatGPT, etc.) that works on this car.
Written 2026-12-31, after converting EPR4-C1 to independent suspension / backbone chassis.
The user is Japanese: **answer in Japanese, keep it short, give a proposal and ask before big or irreversible changes.**

---

## 1. What this is

- 1/24-ish 4WD RC car, all structural parts **3D printed in PETG** (tyres TPU) on a **Bambu Lab A1 mini (180 mm bed, 0.4 mm nozzle)**.
- CAD: **SolidCraft 0.77.0**, design file `EPR4-C2.sc` (this folder). It also contains the drawing `EPR4-C2_assembly-guide_ja`.
- Git-managed (`GearNest` repo). The user deletes old files themselves; the agent has no delete tool.

### Folder layout (keep it)
```
EPR4-C2/
├─ EPR4-C2.sc                 design (+ embedded drawing)
├─ AI_HANDOFF.md              this file
├─ stl/  EPR4-C2_<NN>_<name>.stl      one file per printed part, laid on its print face
├─ print/ EPR4-C2_plate<N>_<MATERIAL>_<group>.3mf   plate1 chassis / plate2 suspension / plate3 drivetrain(+wheels) / plate4 TPU tires
├─ ref/step, ref/stl  EPR4-C2_ref_<name>.*   purchased / steel parts
└─ docs/ EPR4-C2_assembly-guide_ja.pdf        10-page A4 guide (exported from the drawing)
```
Part numbers: 01 backbone, 02 top-cover, 03/04 diff-cover F/R, 05 servo-cap, 06 steer-horn, 07 lower-arm ×4, 08 upper-arm ×4, 09 wheel ×4, 10 tire ×4 (TPU), 11 c-hub FL/FR, 12 knuckle FL/FR, 13 upright RL/RR, 14 ball-end ×4, 15 cup-in ×4, 16 cup-out ×4, 17 dogbone ×4, 18 pinion, 19 center-gear, 23 motor-cap.

---

## 2. Coordinates and key geometry (mm)

- **X forward, Y left, Z up.** Ground Z=0. Axle height Z=26. Wheelbase 118 (front axle X=+59, rear X=−59).
- Tyre OD ≈ 52; wheel inner face |Y|=49; hex hub stubs (steel, 3 mm hex) |Y| 38.6–59.
- Tamiya diffs: front X 35.5–75.2, rear mirrored; outputs along Y at |Y|≤11.5, hex 3 mm sockets.
- Center shaft φ3 at (Y0, Z26), X ±39.5. N20 motor at Y=12, pinion m1 z12 → center gear m1 z12 (center distance 12, ratio 1:1).
- Servo GH-S37D: X 77.3–86.5, spline at (81.9, 0, ~45). Servo sits in a case in the backbone, ears clamped by IS_ServoCap (M2 ×2), cable slots left/right/bottom.
- **Front kingpin**: vertical axis at (59, ±34); dogbone outer ball centre on it (59, ±34, 26).
- **Wishbone hinges (all 4 corners, mirrored)**, axes along X:
  - lower: inner (Y±18, Z13.5) → outer (Y±26.4, Z13.5), length 8.4
  - upper: inner (Y±19, Z39.5) → outer (Y±26.4, Z39.5), length 7.4
  - chassis lugs at |X| 48–51 (M2 tap φ1.7) and 67–70 (φ2.3 clearance); arm tubes |X| 51.2–66.8.
- Dogbone: inner ball (Y±16.8), outer ball (Y±34), shaft φ4, ball φ7 with flats, integral pin φ2; cup bore φ7.4, slot width 2.6.
- Steering: horn = tapered single rear arm, balls at (71.9, ±5, 50); knuckle balls at (68, ±36.6, 50); SUS φ1.5 rods 24.6 long glued into printed ball-ends (socket φ5.1, snap opening φ4.0).
- Battery: CR123A in holder on a shelf on −Y side (flush with the box floor underside Z11.5). Holder X −19.45..24.45, Y −31.2..−10.7, Z 15..31.5. M3 ×2 at X −10.2 / 15.2, Y −20.95, hex nut pockets underneath.
- Motor wire exits: rear wall slot 10×20 (Y9–19, Z16–36) and top-cover slot 10×20.
- Eyelet (ハトメ) standard: shank OD 2.5, ID 2.0, flange φ~4, total length 3.1 → hole φ2.6 with φ4.0 × 0.35 counterbore each end.

---

## 3. Body naming in the design

| Prefix | Meaning |
|---|---|
| `IS_*` | new parts of this redesign (print these) |
| `REF_*` | purchased / steel references (don't print) |
| `P9_*`, `P10_*`, `P18_*`, `P19_*`, `P23_*` | parts kept from EPR4-C1 (wheels, tyres, gears, motor cap) |
| `PL1_*`, `PL2_*`, `PL3_*` | old print-layout copies far away at X 300–900. **Hide them in views/screenshots**; not used for export |
| `REF_TamiyaDiff`, `REF_TamiyaDiff (2)` | **placed components**, occurrence paths `[625]` (front) and `[628]` (rear). Hide with `hide: [[625]]`, not `hide_bodies` |

---

## 4. Timeline traps (important)

- `IS_MirrorSuspension` (plane XZ) created the right-hand (FR/RR) bodies from the left ones **at that point in the timeline**. Features added to an `_FL` body **after** it do not reach `_FR`. Everything added later (band hook pins, ball studs, C-hub tab rounding) was applied to **both sides explicitly**. Keep doing that.
- `IS_MirrorRearCorners` (plane YZ) made the rear arms and uprights from the front FL/FR parts. Same rule: later front edits do not propagate to the rear.
- Rear uprights = mirrored C-hub + mirrored knuckle with steering arm cut off, fused, kingpin region filled solid.
- **Suppressed (not deleted) features** — restore with `timeline.suppress {suppressed:false}`:
  - front band tower + upper-arm levers (`IS_BandTower_F`, `t_tw*`, `IS_UA_F*_BandLever`, `t_lv*`)
  - old semi-trailing rear lugs (`IS_BB_RearLugs`, `t_rl*`, `t_mv_rl*`)
  - old battery tray (`t_batF/L/E1/E2`), rear crossmember `t_xmR`, wire clamps `t_wcR_*`, front wire bar `t_xbF`
- Removed bodies (via `solid.remove` features): semi-trailing arms `IS_RArm_*`, SUS wire springs, old tie rods, old flat battery, all EPR4-C1 frame/axle/knuckle/UJ bodies.
- **Print faces are not saved in the .sc** (save reports `print_faces_left_out`). Before exporting STL/3MF with `lay_on_print_faces`, set them again with `body.print_face`. Points used:
  - arms: end face at |X|=66.8, (Y ±22.2, Z13) lower / (Y ±22.7, Z39.5) upper
  - C-hub FL/FR (70, ±30.5, 15.5); uprights (−70, ±30.5, 15.5); knuckles (54, ±39.5, 15.2)
  - cups: mouth faces (±59, ±20.5, 30.4) in / (±59, ±31, 30.4) out
  - ball-ends: bottom annulus z 47.6, 3 mm from the ball centre, away from the rod boss
  - top cover (5,15,38), diff covers (±55,0,40.5), servo cap top (87.7,5,36), horn (81.9,2.6,43), motor cap (2.871,12.169,36)
  - gears: x=12.1 faces; wheels/tyres: outer faces at |Y|=65
  - **backbone**: no print face (hook-pin flanges stick out below every flat face) → exported as modelled, needs supports
  - **dogbones**: `body.print_face` refuses (ambiguous faces); exported as modelled, already flat-down.

---

## 5. Intended overlaps (declare them in interference checks)

`REF_N20_shaft × P18_Pinion`, `REF_CenterShaft_d3 × P19_CenterGear`, `REF_CenterShaft_d3 × REF_TamiyaDiff (both)`, `REF_GH_S37D × REF_GH_S37D_ears`, `IS_CupIn_* × REF_TamiyaDiff*` (printed hex in the diff socket; the REF diff is solid).
Everything else had **0 interference** at the last full check.

---

## 6. Verified results

- Front & rear bump ±3 mm: no interference (arms, uprights, dogbones, band paths). Camber change ≈ 0.2°, track change −0.5 mm, dogbone plunge −0.35 mm, bone angle ~10°.
- Front steer ±25° and ±25° × bump ±3: no interference; knuckle↔C-hub gap 0.20 (constant, designed) after rounding the C-hub top tab to r3.7 around the kingpin.
- Steering linkage (horn → wheels, inner/outer): ±10° → 10.6/9.4°, ±20° → 22.1/16.9°, ±26° → 29.4/20.2°. **Limit servo to ±22°** (dogbone limit 25–28°).
- Rubber band X (per corner, hook pins on the lug faces |X|=48, grooves at |X| 44.6 and 46.6): band ① chassis-lower → C-hub-upper +2.4 mm in bump / −3.1 rebound; band ② chassis-upper → C-hub-lower −2.8 / +2.6.
- Mass estimate ≈ 204 g, CG (5.7, −0.7, 26.5) — assumes PETG effective density 0.76 g/cm³, N20 10 g, servo 8 g, CR123A 17 g, holder 5 g.
- Backbone ≈ 50 cm³ (heaviest part). Lowest point Z 9.5 (hook-pin flanges).

How the 4-bar was simulated (if you redo it): inner pivots IL=(18,13.5), IU=(19,39.5) in (Y,Z), arm lengths 8.4/7.4, coupler 26 (C-hub pivots at Y26.4, Z13.5/39.5). Solve the coupler, move the C-hub group by rotation about X around (Y26.4, Z13.5) plus translation, rotate arms about their inner pivots, aim the dogbone from its inner ball. Use `dry_run: true` scripts so nothing is kept. For steering, solve horn angle ↔ knuckle angle keeping the rod length.

---

## 7. Open issues / next candidates

1. Backbone lightening (pockets in diff boxes / motor box walls).
2. Outer cup hex engagement only 2.9 mm → glue, or redesign cup/stub.
3. Motor cap P23 has no fixing.
4. No mechanical steering stop (servo EPA only).
5. Cable slot edges not rounded; ball-end sockets have no snap slits (tune after a test print).
6. Rear has no toe adjustment.
7. Ride height must be tuned with band count/size on the real car (target wheel rate ~0.3–0.4 N/mm, band preload ≥ 6 mm).
8. Drawing/PDF layout was only checked numerically, not visually.
9. Old `ref/` files from EPR4-C1 not used any more: battery_32x22x6, shaft_rear_d3x118, hex-shaft_front_17.5, sus-rod, drag-link, tie-rod, stop-screw, screw-heads.

---

## 8. SolidCraft API lessons

- Build with one `run_script` per stage; helpers `solid.box({corner,length,width,height})`, `solid.cylinder({base,axis,radius,height})`, `solid.combine({target,tools,operation})`.
- `timeline.edit` field names: Box `corner/length/width/height`, Cylinder `base/radius/height`, Sphere `center`, Extrude `extent: {distance}`, Sketch offset `plane: {distance}`.
- A cut tool that splits into several pieces leaves extra bodies — make one tool per piece.
- `solid.combine ... touching: "one_body"` to fuse parts that only touch.
- `inspect.measure({items:[{type:"body",name:A},{type:"body",name:B}]})` → `min`, `from`, `to` (closest points).
- `inspect.holes({body})` (singular), `inspect.measure({bodies:[...], summary:true})` (plural).
- Drawings: `drawing.create` first; a note's `at` is the **middle of its left edge**; Japanese text does **not** wrap (no spaces) — break lines manually. Export with `drawing.export {format:"pdf"}`.
- File writes (save/export) need the user's approval in chat; many exports = many approvals.

---

## 9. User preferences

- Everything 3D printable where possible ("挑戦"); M2 screws + eyelets for pivots; SUS φ1.5 rods for links; rubber bands for springs.
- Prefers simple, robust shapes (thick where it can break), flush faces, no leftover features.
- Wants a plan with options and a recommendation, decides, then "一気に" (do it all).
- Answer in Japanese.