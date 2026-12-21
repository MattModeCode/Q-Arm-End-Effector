# Gripper46-v9 specifications

Two-jaw rack-and-pinion gripper for the Quanser Q-Arm, from McMaster ENG1P13 Project 1 (team Fri-46).

Each value has a source tag:

- **Measured**: taken from the CAD model in Inventor (geometry, constraints or iProperties).
- **Derived**: calculated from measured values. The working is shown.
- **Documented**: stated in the team's milestone worksheets.
- **Unknown**: there is no reliable source.

## Source files

This release contains the STEP export, drawing, rendered views and documentation. Inventor filenames here and in the parts list identify the source models. The native files are not included.

The STEP product name is `Gripper46 v9`. Its description still reads `Gripper46 v2 main assembly`. The exported assembly has 62 component instances, matching the v9 inventory.

| Item | Value | Source |
|---|---|---|
| Original project | ENG1P13 Project 1, `CAD/gripper46 v9` | Measured |
| Top-level assembly | `Gripper46 v9.iam` (project file `Gripper46 v9.ipj`) | Measured |
| Inventor version | Created in Inventor 2027.1, last saved in 2027.2 | Measured (file properties) |
| Units | Millimetres | Measured (document units) |
| Representations | View: [Primary], Default, View1. Positional: [Primary]. Model state: [Primary] | Measured |
| Exports | `exports/Gripper46-v9.step` (STEP AP214, with assembly structure and colours), `exports/drawing.pdf` | This package |

## Components

| Item | Value | Source |
|---|---|---|
| Component instances | 62: 10 sub-assembly instances and 52 part instances | Measured |
| Top-level components | 14 | Measured |
| Unique parts | 34, plus `End Effector Platform Body.ipt`, which only feeds derived parts and is not placed in the assembly | Measured |
| Unique sub-assemblies | 10 | Measured |
| Full list | `documentation/parts-list.csv`. Items 1–18 are called out in `assets/exploded-labelled.png`. See the notes for items 19–21 | Measured |

Gripper parts designed by the team (the Origin column in the parts list says "Gripper design"):

| Part | Qty | Notes from the part file |
|---|---|---|
| Frame | 1 | Frame base, end walls and inner ribs |
| Guide rod | 2 | Square guide rod |
| Jaw left / Jaw right | 1 each | Jaw carriage, arm and hand with grip surface |
| Rack left / Rack right | 1 each | Rack with a glue tenon, fixed to its jaw |
| Compound gear (Gear 48 + Gear 10) | 1 | 48-tooth and 10-tooth gears on one axis |
| Motor gear | 1 | 10T, module 0.8, D-bore |
| Bridge + gear sleeve | 1 | Bridge assembly |
| Gear pin | 1 | Pin with a square head |
| Gear spacer | 1 | Spacer under the compound gear |
| Band knob | 4 | Rubber-band knob: 2 on the frame, 1 on each jaw |

The remaining parts are not the team's design:

- **Supplied models:** the end-effector platform (base, plate, lid, motor cover, electronics board, and the XC-430 servo dummy sub-assembly).
- **Purchased-part models:** the N20 gear motor, 4 × M3 × 16 pan-head screws and 4 × M3 hex nuts.

## Materials

| Parts | Material assigned in CAD | Source |
|---|---|---|
| All team-designed gripper parts | ABS plastic | Measured |
| Platform base, plate, lid and motor cover | PET plastic | Measured |
| Screws and nuts | Steel | Measured |
| Servo dummy, N20 motor, electronics board | Generic (a placeholder, not a real material) | Measured |

The ABS assignment is a CAD material. The printing material and process used for the build are **unknown**.

## Dimensions

| Item | Value | Source |
|---|---|---|
| Overall envelope, X × Y × Z, including the platform | 99.40 × 174.73 × 75.70 mm | Measured (bounding box, confirmed by drawing dimensions) |
| Jaw opening, as modelled | 20.38 mm between the inner grip faces | Measured (drawing dimension) |
| Jaw opening, minimum | 0 mm (jaws touching) | Measured: the "Jaw half gap" constraint has a 6 mm lower limit, and opening = 2 × half gap − 12 mm |
| Jaw opening, maximum | 48.0 mm | Measured: the same constraint has a 30 mm upper limit |
| Stroke per jaw | 24.0 mm | Derived: (30 − 6) mm |

## Mounting interface

| Item | Value | Source |
|---|---|---|
| Method | The gripper frame is mated to the perforated End Effector Platform plate | Measured (constraints Mate:1, Mate:15, Mate:16) |
| Fasteners | 4 × M3 × 16 pan-head screws with M3 hex nuts | Measured |
| Hole pattern | 70.00 × 28.00 mm rectangle (screw centres) | Measured (drawing dimensions) |
| Motor | N20 gear motor housed under the Gripper Motor Cover. The motor gear sits on its shaft | Measured (Mate:14, Flush:15) |

## Mechanism and operation

| Item | Value | Source |
|---|---|---|
| Type | Parallel two-jaw gripper. One pinion drives two opposed racks | Measured |
| Drive train | N20 motor → 10T motor gear → 48T gear of the compound gear → 10T gear of the compound gear → left and right racks | Measured |
| Gear ratio | 4.8 : 1, motor gear to compound gear | Measured (Rotation:1 constraint) |
| Rack travel per compound-gear turn | 31.416 mm (π × 10 mm pitch diameter) | Measured (Rotation/Translation:1 and :2 constraints) |
| Jaw travel per motor-gear turn | 6.545 mm per jaw | Derived: 31.416 / 4.8 |
| Degrees of freedom | 1. Both jaws are coupled through the shared pinion and move symmetrically | Measured (constraint set) |
| Jaw guidance | Jaw carriages slide on 2 square guide rods in the frame | Measured |
| Grip surface | Each jaw ends in a hand with a curved grip face. Band knobs anchor rubber bands | Measured (geometry and part descriptions) |

**Operation:**

- Turning the N20 motor one way drives both racks apart, which opens the jaws.
- Reversing the motor closes them.
- The jaws stay centred on the frame through the full stroke.

**Range check:** The Inventor check covered the full 0–48 mm range.

- Neither jaw collided with the frame, the platform or the fasteners.
- Both racks stayed engaged with the 10T gear at both limits.
- The only overlap found was between the rack teeth and the 10T gear teeth, about 1.5–11.6 mm³. The pinion remained stationary during the static check, so this result does not establish physical interference.

## Mass

| Item | Value | Source |
|---|---|---|
| Team-designed gripper parts (ABS) | 63.99 g | Measured (CAD mass, ABS density) |
| Mounting fasteners (steel) | 6.00 g | Measured (CAD mass) |
| Gripper mechanism including fasteners | 69.99 g | Derived |
| Complete assembly including the platform | Not reported | The servo, motor and board use Generic material, so the CAD total of 289.6 g is not meaningful |

The fabrication-approval checklist set a mass limit for the mechanism: under 100 g including fasteners (**documented**). The CAD estimate above meets it. No measured mass is available for the printed part.

## Constraints and model health

All 90 assembly constraints are healthy, and none are suppressed (**measured**).

| Item | Value |
|---|---|
| Constraint types | Mate, Flush and Insert, plus motion constraints: 1 rotation and 2 rotation/translation |
| Grounded component | End Effector Platform:1 |
| Joints | None |
| Drive constraints | "Jaw half gap" and "Jaw half gap left" are limited flush constraints, 6–30 mm, modelled at 16.19 mm |
| Missing references | None reported in the original Inventor workspace |

**Issues:**

- The assembly is flagged as modified when it opens: Inventor recalculates it on load. The original was not saved.
- Rack and gear teeth overlap slightly in the static model (see the range check above).

## Design iterations

- **Saved versions:** the original project holds folders `gripper46 v1` to `gripper46 v10`. `v10` includes the team's final-deliverable CAD. This release documents `v9` only.
- **Concept stage (documented):** the low-fidelity prototype was a three-arm claw, like the claw in a claw machine. The team moved to a two-jaw design because it gave a wider range of motion and had rubber or sponge tips to protect parcels.
- **TA check-in (documented):**
  - Feedback: reinforce the hollow arms while keeping mass in mind, and watch for interference between the rack and the platform.
  - Planned actions: add truss-style reinforcement to the arms, and test how the rack and platform interact.
- **Design review (documented):**
  - Feedback:
    - Risk of the rack slipping off the gear.
    - The rack sliding under gravity when the arm points down.
    - Backlash between the rack and the pinion.
  - Planned actions:
    - Add a second gear to increase range of motion.
    - Add an end bar or stop to the rack.
  - **What the v9 model contains (measured):** a compound 48T/10T gear and limited travel constraints that keep the racks engaged. This is consistent with those planned actions. The records do not show when each change was made.

## Testing

**Unknown.** The milestone worksheets record plans to test claw shapes and the rack–platform interaction. The records contain no measurements for the following items.

- grip force or payload
- cycle count
- success rate
