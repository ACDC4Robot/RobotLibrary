# ACDC4Robot RobotLibrary

Download Autodesk Fusion robot assemblies (`.f3d`) for design, teaching, and simulation workflows. Open an assembly in Fusion to inspect or modify it, then use ACDC4Robot to export a robot description.

## Find a model

- Find archives and source links by robot name or type. [Fusion360 robot catalog](https://github.com/ACDC4Robot/Fusion360/blob/main/RobotLibrary.md)
- Find simplified assemblies with model-specific validation, upstream MJCF links, and license information. [MuJoCo Menagerie conversions](FusionModels/Menagerie/README.md)
- Browse the repository by category. [Grippers](FusionModels/Gripper) · [Humanoids](FusionModels/Humanoid) · [Manipulators](FusionModels/Manipulator) · [Quadrupeds](FusionModels/Quadruped) · [Wheeled robots](FusionModels/Wheeled)

### Models to try

Each example below has a documented MJCF export check.

| Model | Type | Fusion archive |
| --- | --- | --- |
| [Dynamixel 2R](FusionModels/Manipulator/Dynamixel_2R/README.md) | Three-link arm for a first export | [`.f3d`](FusionModels/Manipulator/Dynamixel_2R/Dynamixel_2R_Simplified.f3d) |
| [Kinova Gen3](FusionModels/Menagerie/kinova_gen3/gen3/README.md) | Seven-joint arm | [`.f3d`](FusionModels/Menagerie/kinova_gen3/gen3/gen3_simplified.f3d) |
| [Allegro Hand V3](FusionModels/Menagerie/wonik_allegro/left_hand/README.md) | Left robot hand | [`.f3d`](FusionModels/Menagerie/wonik_allegro/left_hand/left_hand_simplified.f3d) |
| [Google Robot](FusionModels/Menagerie/google_robot/robot/README.md) | Mobile manipulator | [`.f3d`](FusionModels/Menagerie/google_robot/robot/robot_simplified.f3d) |

## Open and export in Fusion

1. Open the model’s `.f3d` file page on GitHub and select **Download raw file**. Read the model’s README if one is provided.
2. In Autodesk Fusion, choose **File → Open → Open from my computer** and select the downloaded archive. [Autodesk Fusion help](https://help.autodesk.com/cloudhelp/ENU/Fusion-Designs/files/ASM-OPEN-FUSION-DESIGN.htm)
3. Install the ACDC4Robot Add-In and restart Fusion. [Latest GitHub release](https://github.com/ACDC4Robot/Fusion360/releases/latest) · [Installation instructions](https://github.com/ACDC4Robot/Fusion360#installation)
4. In the **Design** workspace, choose **Utilities → Add-Ins → ACDC4Robot**. If the command is missing, open **Scripts and Add-Ins** (`Shift+S`), select ACDC4Robot, and click **Run**. [First-run instructions](https://github.com/ACDC4Robot/Fusion360#first-run)
5. Select the export format and target simulator, then choose an output folder. To export for MuJoCo, select **MJCF** and **MuJoCo**. [Export instructions](https://github.com/ACDC4Robot/Fusion360#export-the-active-design)
6. Keep the generated MJCF, STL meshes, and `acdc4robot-export-report.json` together. Open the MJCF in MuJoCo and check the geometry, joint axes, and travel before using it in simulation.

## Validation and simulation

Check the model’s README for the formats tested, assembly changes, and any simplifications. The verified Menagerie entries document reopening the Fusion archive, exporting MJCF with ACDC4Robot, and loading it in MuJoCo. See each entry for the kinematic and simulation checks performed. [Menagerie conversion index](FusionModels/Menagerie/README.md)

An ACDC4Robot MJCF export describes the CAD assembly’s geometry and joints. Use the official MJCF and companion assets linked in each Menagerie entry when you need the upstream actuator, sensor, contact, or dynamics configuration. [ACDC4Robot MJCF export guide](https://github.com/ACDC4Robot/Fusion360/blob/main/docs/MJCF_EXPORT.md) · [Official MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)

## Licenses and attribution

Check the source and model folder before redistributing an archive. Where provided, follow the model’s `LICENSE` and preserve its attribution, notices, and modification statements. Individual models can carry terms in addition to or separate from the repository’s [MIT license](LICENSE).

## Contribute

- Include a Fusion archive and a README with the robot name, upstream source link, source revision when available, and any changes to the geometry or joints.
- Confirm that the source assets permit redistribution and include the applicable licenses, notices, and attribution.
- Reopen the archive in Fusion and document the ACDC4Robot format, target simulator, and checks you ran. Add the model to the appropriate index and open a pull request.
