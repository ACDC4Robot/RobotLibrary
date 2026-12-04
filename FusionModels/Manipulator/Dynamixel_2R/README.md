# Dynamixel 2R (Simplified Fusion Model)

**Deprecated on 2026-12-05.** The simplified geometry shows visible gaps
between connected links when opened in Autodesk Fusion. The archive remains
available for existing references.

[Dynamixel_2R_Simplified.f3d](Dynamixel_2R_Simplified.f3d) is a simplified Autodesk Fusion assembly derived from the [MuJoCo Menagerie Dynamixel 2R model](https://github.com/google-deepmind/mujoco_menagerie/tree/526cc497b73413ecd990200b926be9357c6e6b26/dynamixel_2r) by Marc Duclusaud and Grégoire Passault. The adjacent [MIT license](LICENSE) reproduces the upstream notice.

The assembly uses one faceted solid per link, converted from `base_mx106.stl`, `first_segment_mix.stl`, and `sw_mx64_segment.stl`. It preserves the two hinges, their origins and axes, and their travel limits. It omits the remaining visual geometry, the original inertials, collision shapes, and actuator tuning. The [official Menagerie MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/dynamixel_2r/dynamixel_2r.xml) includes the simulation configuration and uses the assets from its model directory.

Verified in Autodesk Fusion 2707.1.23 for macOS with the ACDC4Robot v1.2.0 development candidate. The saved Fusion archive reopened with three solid links and two revolute joints. The exported MJCF compiled in MuJoCo 3.12.0, and both hinges matched the official model at three joint configurations.
