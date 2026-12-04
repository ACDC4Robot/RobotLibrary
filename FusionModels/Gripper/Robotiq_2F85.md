# Robotiq 2F-85 closed-loop gripper

Use this Fusion assembly to export an SDFormat model with a closed linkage in each finger. [Download the tested Fusion archive (.f3d)](https://raw.githubusercontent.com/ACDC4Robot/RobotLibrary/main/FusionModels/Gripper/Robotiq_2F85_Gripper.f3d)

1. Open the archive in Autodesk Fusion.
2. In the **Design** workspace, choose **Utilities → Add-Ins → ACDC4Robot**.
3. Select **SDFormat** and **Gazebo**, then choose an output folder.

## Export verification

On 2026-12-05, ACDC4Robot v1.2.1 in Autodesk Fusion 2707.1.23 on macOS exported SDFormat 1.7. The output retained both independent five-revolute finger loops, with 11 links, 10 revolute joints, two fixed joints, and 11 valid local STL files. The exported joint connections, types, and axes matched the Fusion assembly.

In separate Fusion runs, driving `Revolute 7` and `Revolute 13` by 0.12 rad moved the passive hinges on the corresponding finger and changed fingertip separation by 5.74 mm and 5.59 mm in magnitude, respectively.

The Fusion archive and exported SDFormat describe two independent finger loops. A single motor that synchronizes the fingers and joint travel limits are left to the target simulation model. Use this archive as a linkage example.
