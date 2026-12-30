<div align="center">
  <h1>Q-Arm End Effector</h1>
  <p>A self-centring, parallel-jaw gripper for the Quanser Q-Arm.</p>
  <p>
    <a href="https://raw.githubusercontent.com/MattModeCode/Q-Arm-End-Effector/main/exports/Gripper46-v9.step">Download STEP</a> ·
    <a href="exports/drawing.pdf">Drawing (PDF)</a> ·
    <a href="documentation/parts-list.csv">Parts list</a> ·
    <a href="documentation/specifications.md">Specifications</a>
  </p>
</div>

[![Gripper46-v9 mounted on the Q-Arm platform, alongside an exploded view showing the gear train and opposed jaws.](assets/cover.svg)](assets/assembly.png)

## Gripper46-v9

Team Fri-46 designed this gripper for parcel handling in McMaster’s ENG1P13 Project 1. The design had to stay under 100 g including fasteners. The CAD assembly comes in at **69.99 g**, with a **0–48 mm** jaw opening.

| Design parameter | CAD value |
| :--- | :--- |
| Mass | 63.99 g of parts and 6.00 g of fasteners |
| Travel | 24 mm per jaw, 20.38 mm opening in the saved position |
| Reduction | 4.8:1 |
| Mount | Four M3 × 16 screws on a 70 × 28 mm pattern |
| Envelope including platform | 99.40 × 174.73 × 75.70 mm |

## Open the assembly

Import [Gripper46-v9.step](exports/Gripper46-v9.step) into a STEP viewer or CAD application. The AP214 export preserves assembly structure and colours. The [drawing](exports/drawing.pdf) gives dimensions in millimetres. This release covers v9. The team’s final v10 assembly and native Inventor files are excluded.

## How the jaws stay centred

The first concept used three arms. Two parallel jaws gave the team more travel and room for soft tips to protect parcels.

An N20 motor drives a 48-tooth gear through a 10-tooth pinion. A second 10-tooth pinion on the output shaft engages two opposing racks. As it turns, the jaws slide equal distances in opposite directions along square guide rods. The grip stays centred on the frame.

[![Numbered exploded view of the frame, guide rods, gear train, racks and jaw assemblies. Numbers correspond to the parts list.](assets/exploded-labelled.png)](documentation/parts-list.csv)

[Assembly](assets/assembly.png) · [Reverse angle](assets/assembly-alternate.png) · [Exploded view](assets/exploded.png) · [Orthographic views](assets/orthographic.png)

## CAD checks

The CAD range check showed both racks engaged at the travel limits. The jaws cleared the frame, platform and fasteners. The static model shows some overlap between pinion and rack teeth. The pinion was stationary during the check, so the overlap alone cannot establish physical interference.

> [!NOTE]
> Mass and travel are CAD estimates. Physical mass, grip force and payload have yet to be measured.

Team Fri-46 designed the gripper mechanism. The [parts list](documentation/parts-list.csv) identifies the supplied Quanser platform models and purchased components separately.
