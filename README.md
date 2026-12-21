# Q-Arm End Effector

Team Fri-46 designed Gripper46-v9 for McMaster’s ENG1P13 Project 1. The Q-Arm needed to pick up parcels with a gripper weighing less than 100 g, including fasteners. In CAD, the jaws open from **0 to 48 mm** and the mechanism weighs an estimated **69.99 g**.

[STEP model](exports/Gripper46-v9.step) · [Dimensioned drawing (PDF)](exports/drawing.pdf) · [Parts list](documentation/parts-list.csv) · [Specifications](documentation/specifications.md)

[![Gripper46-v9 mounted on the Q-Arm platform, alongside an exploded view showing the gear train and opposed jaws.](assets/cover.svg)](assets/assembly.png)

## How the jaws stay centred

The team started with a three-arm claw. Two parallel jaws offered a wider range of motion and room for soft tips to protect parcels.

An N20 motor turns a 10-tooth gear that drives a 48-tooth gear, giving a 4.8:1 reduction. A second 10-tooth gear on the same shaft engages two racks on opposite sides. Each rack moves one jaw along two square guide rods. The jaws travel equal distances in opposite directions, keeping the grip centred as the opening changes.

[![Numbered exploded view of the frame, guide rods, gear train, racks and jaw assemblies. Numbers correspond to the parts list.](assets/exploded-labelled.png)](documentation/parts-list.csv)

[Assembly](assets/assembly.png) · [Reverse angle](assets/assembly-alternate.png) · [Exploded view](assets/exploded.png) · [Orthographic views](assets/orthographic.png)

## CAD checks

| Design check | Version 9 result |
| --- | --- |
| Mass budget | 63.99 g of gripper parts plus 6.00 g of fasteners, leaving 30.01 g below the limit |
| Travel | 24 mm per jaw, with a 20.38 mm opening in the saved position |
| Mounting | Four M3 × 16 screws on a 70 × 28 mm pattern |
| Overall size including the platform | 99.40 × 174.73 × 75.70 mm |

The CAD range check found that both racks stayed engaged at the travel limits and the jaws cleared the frame, platform and fasteners. The static model shows some overlap between the pinion and rack teeth. Physical mass, grip force and payload measurements are unavailable.

## Open the model

Download [Gripper46-v9.step](https://raw.githubusercontent.com/MattModeCode/Q-Arm-End-Effector/main/exports/Gripper46-v9.step) and open it in a STEP viewer or import it into CAD software. The AP214 export contains the assembly geometry and colours. Use the [drawing](exports/drawing.pdf) for dimensions in millimetres. The native Inventor files are excluded from this release.

Team Fri-46 designed the gripper mechanism. The [parts list](documentation/parts-list.csv) identifies the supplied Quanser platform models and purchased components separately.
