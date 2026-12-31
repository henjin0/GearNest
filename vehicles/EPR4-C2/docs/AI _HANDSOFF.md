# EPR4-C2 — AI handoff notes

Notes for the next AI agent (Claude, ChatGPT, etc.) that works on this car.
Last updated 2026-12-31 (after: independent suspension, backbone chassis, print-in-place ball joints, split pivot screws, plate layouts).
The user is Japanese: **answer in Japanese, keep it short, give a proposal and ask before big or irreversible changes.**

---

## 1. What this is

- ~1/24 4WD RC car. Structural parts **3D printed in PETG** (tyres TPU) on a **Bambu Lab A1 mini (180 × 180 mm bed, 0.4 mm nozzle)**.
- CAD: **SolidCraft 0.77.0**, design `EPR4-C2.sc` (this folder). It also holds the drawing `EPR4-C2_assembly-guide_ja` (source of the PDF guide).
- Git-managed (`GearNest` repo). The user deletes files themselves; the agent has no delete tool and may not be allowed to write files directly (paste text in chat instead).

### Folder layout (keep it)
```
EPR4-C2/
├─ EPR4-C2.sc                 design (+ embedded drawing)
├─ AI_HANDOFF.md              this file
├─ stl/  EPR4-C2_<NN>_<name>.stl      one file per printed part (laid on its print face)
├─ print/ EPR4-C2_plate<N>_<MATERIAL>_<group>.3mf   arranged 180 mm plates (see §5)
├─ ref/step, ref/stl  EPR4-C2_ref_<name>.*   purchased / steel parts
└─ docs/ EPR4-C2_assembly-guide_ja.pdf        10-page A4 guide
```
Part numbers: 01 backbone, 02 top-cover, 03/04 diff-cover F/R, 05 servo-cap, 06 steer-horn, 07 lower-arm ×4, 08 upper-arm ×4, 09 wheel ×4, 10 tire ×4 (TPU), 11 c-hub FL/FR, 12 knuckle FL/FR, 13 upright RL/RR, 14 ball-end ×4 (**ball + socket in one file, print-in-place**), 15 cup-in ×4, 16 cup-out ×4, 17 dogbone ×4, 18 pinion, 19 center-gear, 23 motor-cap, 99 balljoint-gap-test (4 coupons, gaps 0.15/0.20/0.25/0.30, 1–4 notches).

---

## 2. Coordinates and key geometry (mm)

- **X forward, Y left, Z up.** Ground Z=0. Axle height Z=26. Wheelbase 118 (front axle X=+59, rear X=−59).
- Tyre OD ≈ 52; wheel inner face |Y|=49; steel hex hub stubs (3 mm hex) |Y| 38.6–59.
- Tamiya diffs: front X 35.5–75.2, rear mirrored; outputs along Y at |Y|≤11.5, hex 3 mm sockets.
- Center shaft φ3 at (Y0, Z26), X ±39.5. N20 at Y=12, pinion m1 z12 → center gear m1 z12 (center distance 12, 1:1).
- Servo GH-S37D: X 77.3–86.5, spline (81.9, 0, ~45). Servo case in the backbone, ears clamped by IS_ServoCap (M2×8 ×2), cable slots left/right/bottom.
- **Front kingpin**: vertical axis at (59, ±34); dogbone outer ball centre on it (59, ±34, 26).
- **Wishbone hinges (all 4 corners, mirrored)**, axes along X:
  - lower: inner (Y±18, Z13.5) → outer (Y±26.4, Z13.5), length 8.4
  - upper: inner (Y±19, Z39.5) → outer (Y±26.4, Z39.5), length 7.4
  - lugs at |X| 48–51 and 67–70, **all tapped φ1.7**; arm tubes |X| 51.2–66.8 with eyelets.
- Dogbone: inner ball Y±16.8, outer ball Y±34, shaft φ4, ball φ7 with flats, integral pin φ2; cup bore φ7.4, slot 2.6.
- **Steering**: horn = tapered single rear arm; ball-joint posts φ4×1.5 (top Z 47→48.5) at horn (71.9, ±6) and knuckle arm (68, ±36.6); ball centres Z 50.4. Tie rods **SUS φ1.0 × 18.8**.
- **Ball joint (print-in-place)**: ball φ7, flats at −1.9 / +2.2 from centre, **M2 hole φ2.05** (ball is clamped rigidly by M2×8 into the post tap φ1.7). Socket = spherical shell R4.95 trimmed to ±1.9, cavity R3.75 (**gap 0.25**), rod boss φ3.8 with **rod hole φ1.0 (press fit)**. Swivel limit ≈ ±21° with the mounting face (needed ±5.6°). Ball and socket bottoms coplanar → no supports.
- Battery: CR123A holder on a shelf on −Y side, shelf underside flush with box floor (Z11.5). Holder X −19.45..24.45, Y −31.2..−10.7, Z 15..31.5. M3 ×2 at X −10.2 / 15.2, Y −20.95, hex nut pockets underneath.
- Motor wire exits: rear wall slot 10×20 (Y9–19, Z16–36) and top-cover slot 10×20.
- Eyelet (ハトメ) standard: shank OD 2.5, ID 2.0, flange φ~4, length 3.1 → hole φ2.6 + φ4.0 × 0.35 counterbore each end.

### Fasteners
- Hinges (16): **M2×6 pan head outside + M2×6 set screw (headless) inside** (inner faces |X|=48 are next to the rubber bands). Screw tips enter the eyelets and act as pivots.
- Front kingpins: **M2×6 from top and from bottom** (both tapped).
- Ball joints: M2×8 ×4. Covers: M2×8 (top 3, diff 8, servo cap 2). PCB M2×5 ×4. CR123A holder M3 countersunk ×2 + nuts.

---

## 3. Body naming in the design

| Prefix | Meaning |
|---|---|
| `IS_*` | parts of this redesign (print these) |
| `IS_BJ_Ball_*`, `IS_BJ_Socket_*` | ball joints (K = knuckle, H = horn; L/R) |
| `REF_*` | purchased / steel references (don't print) |
| `P9_*`, `P10_*`, `P18_*`, `P19_*`, `P23_*` | parts kept from EPR4-C1 |
| `PLC2_plateN_*` | **plate layout copies** at X 300–1000 (see §5). Hide them in views/screenshots |
| `TEST_BJ_*` | ball-joint gap coupons at Y=150. Hide them in views |
| `REF_TamiyaDiff`, `REF_TamiyaDiff (2)` | **placed components**, occurrence paths `[625]` / `[628]`. Hide with `hide: [[625]]`, not `hide_bodies` |

Old C1 layout copies `PL1_/PL2_/PL3_*` were removed.

---

## 4. Timeline traps (important)

- `IS_MirrorSuspension` (XZ) made the right-hand bodies from the left ones at that point in the timeline. **Features added to `_FL` after it do not reach `_FR`** → apply later changes to both sides explicitly (done for band pins, C-hub tab rounding, ball-joint posts…). Edits to features *before* the mirror do propagate.
- `IS_MirrorRearCorners` (YZ) made rear arms/uprights from the front parts. Same rule.
- **Feature names are not unique** (rebuilds created duplicates, e.g. `REF_TieRod_L`, `h_bhg015`). `timeline.edit` then fails with "ambiguous feature … features a, b, c" → use the highest numeric id (newest).
- Suppressed (restorable) features: front band tower + levers (`IS_BandTower_F`, `t_tw*`, `IS_UA_F*_BandLever`, `t_lv*`); old rear semi-trailing lugs (`IS_BB_RearLugs`, `t_rl*`); old battery tray (`t_bat*`), crossmember `t_xmR`, wire clamps `t_wcR_*`, front wire bar `t_xbF`; old snap-fit ball studs (`t_kBall*/t_kNeck*/t_kPlug*`, `t_hBall*/…`, `IS_*_BallStud*`) and horn plate v1 (`IS_SteerHorn_Taper`, `t_hnTaper`, `t_hnEnd±1`).
- Removed bodies: semi-trailing arms, SUS wire springs, snap ball-ends, old tie rods, flat battery, all EPR4-C1 frame/axle/knuckle/UJ bodies.
- **Print faces are not saved in the .sc** (save reports `print_faces_left_out`). Re-set with `body.print_face` before `lay_on_print_faces` exports:
  - arms: |X|=66.8 end faces, (Y ±22.2, Z13) lower / (Y ±22.7, Z39.5) upper (rear arms at X −66.8)
  - C-hubs (70, ±30.5, 15.5); uprights (−70, ±30.5, 15.5); knuckles (54, ±39.5, 15.2)
  - cups: (±59, ±20.5, 30.4) in / (±59, ±31, 30.4) out
  - top cover (5,15,38), diff covers (±55,0,40.5), servo cap (87.7,5,36), horn (81.9,2.6,43), motor cap (2.871,12.169,36), gears x=12.1 faces, wheels/tyres |Y|=65 faces
  - backbone: none (hook-pin flanges below every face) → exported as modelled, needs supports
  - dogbones, ball joints: exported as modelled (already print-oriented).

---

## 5. Plate layouts (`print/`)

- Built like C1: each printed part copied (`solid.move copy`), rotated so its print face is down, shelf-packed on a 180 mm square (margin 5, gap 4), plates at X = 300 / 500 / 700 / 900, Y −90..90, Z=0. Copies follow edits of the source parts automatically → after a change just re-export the 3MF from `PLC2_plateN_*` bodies (no `lay_on_print_faces`).
- plate1 PETG chassis (7 parts, 171×133), plate2 PETG suspension (22 incl. 4 ball-joint pairs, 156×64), plate3 PETG drivetrain (18, 166×109), plate4 TPU tires (4, 169×113).
- In the slicer: move to plate centre keeping layout; add supports for the backbone.

---

## 6. Intended overlaps (declare them in interference checks)

`REF_N20_shaft × P18_Pinion`, `REF_CenterShaft_d3 × P19_CenterGear`, `REF_CenterShaft_d3 × REF_TamiyaDiff (both)`, `REF_GH_S37D × REF_GH_S37D_ears`, `IS_CupIn_* × REF_TamiyaDiff*` (printed hex in the diff socket). Tie rods touch the socket holes (press fit, 0 gap). Everything else: **0 interference** at the last full check.

---

## 7. Verified results

- Bump ±3 mm front & rear: no interference (arms, uprights, dogbones, band paths). Camber change ≈ 0.2°, track −0.5 mm, dogbone plunge −0.35 mm, bone angle ~10°.
- Front steer ±25°, and ±25° × bump ±3: no interference; knuckle↔C-hub gap 0.20 (constant) after rounding the C-hub top tab to r3.7.
- Steering linkage with ball joints (horn → inner/outer wheel): ±10° → 10.6/9.0°, ±22° → 24.8/16.8°, ±26° → 29.8/18.6°. **Servo limited to ±22°** (dogbone limit 25–28°). Ball-socket gap stays ≥ 0.24 over the sweep.
- Pan-head stand-ins (φ3.8×1.3) on all outer hinge faces and both kingpin ends: no interference, also with the knuckle at ±25°; top kingpin head ↔ steering arm 0.7 mm.
- Rubber band X per corner (hook pins on the lug faces |X|=48, grooves |X| 44.6 / 46.6): band ① chassis-lower → C-hub-upper +2.4 mm bump / −3.1 rebound; band ② chassis-upper → C-hub-lower −2.8 / +2.6.
- Mass ≈ 204 g, CG ≈ (5.7, −0.7, 26.5) — assumes PETG effective 0.76 g/cm³, N20 10 g, servo 8 g, CR123A 17 g, holder 5 g. Backbone ≈ 50 cm³. Lowest point Z 9.5 (hook-pin flanges).

4-bar used for checks: inner pivots IL=(18,13.5), IU=(19,39.5) in (Y,Z), arms 8.4/7.4, coupler 26 (C-hub pivots Y26.4, Z13.5/39.5). Run kinematic checks as `dry_run: true` scripts. For steering, solve horn angle ↔ knuckle angle keeping the rod length, and move each link (socket–rod–socket) as one rigid group.

---

## 8. Open issues / next candidates

1. Ball-joint gap 0.25 is provisional → confirm with `99_balljoint-gap-test` / one `14_ball-end` test print.
2. Backbone lightening (pockets in diff boxes / motor box walls).
3. Outer cup hex engagement only 2.9 mm → glue, or redesign cup/stub.
4. Motor cap P23 has no fixing.
5. No mechanical steering stop (servo EPA only).
6. Cable slot edges not rounded. Rear has no toe adjustment.
7. Ride height tuning on the real car via band count/size (target wheel rate ~0.3–0.4 N/mm, preload ≥ 6 mm).
8. Hinge pivots run on screw threads inside the eyelets → consider shoulder screws if wear shows.
9. Guide PDF checked only numerically (layout inside paper), not visually.

---

## 9. SolidCraft API lessons

- Build per stage in one `run_script`; helpers `solid.box({corner,length,width,height})`, `solid.cylinder({base,axis,radius,height})`, `solid.sphere({center,radius})`, `solid.combine({target,tools,operation})`.
- `timeline.edit` fields: Box `corner/length/width/height`, Cylinder `base/radius/height`, Sphere `center`, Extrude `extent: {distance}`, Sketch offset `plane: {distance}`. Duplicate names → numeric id.
- A cut tool that splits into pieces leaves extra bodies → one tool per piece. `touching: "one_body"` fuses parts that only touch.
- `inspect.measure({items:[{type:"body",name:A},{type:"body",name:B}]})` → `min`, `from`, `to`. `inspect.holes({body})` singular; `inspect.measure({bodies:[…], summary:true})` plural.
- Drawings: `drawing.create` first; note `at` = middle of its left edge; Japanese text doesn't wrap → break lines manually. **View hide lists are static**: after adding bodies, re-set `hide_bodies` (+ `hide` for the diff occurrences) on every view, or the overview grows past the 262 144-triangle render cap and `drawing.export` fails.
- File writes (save/export) need user approval; many exports = many approvals.

---

## 10. User preferences

- Everything 3D printable where possible ("挑戦"); M2 screws + eyelets for pivots; SUS φ1.0 rods for links; rubber bands for springs; print-in-place ball joints.
- Prefers simple, robust shapes, thick where it can break, flush faces, no leftovers, short screws (split long screw stacks).
- Wants options + recommendation, decides, then "一気に". Answer in Japanese.