# Low-Cost Robot Arm (Simplified Fusion Model)

**Deprecated on 2026-12-05.** The reconstructed assembly omits source
geometry and leaves visible gaps at the wrist. In the CAD reference pose,
world bounds put the gaps at a minimum of 9.8 mm from the extension to the
wrist and 26.0 mm from the wrist to the gripper. The archive remains available
for existing references.

[low_cost_robot_arm_simplified.f3d](low_cost_robot_arm_simplified.f3d) is a simplified Fusion reconstruction derived from the [official Menagerie MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/low_cost_robot_arm/low_cost_robot_arm.xml) at revision `526cc497b734`. See the [upstream source and attribution](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/low_cost_robot_arm/README.md). The bundled [LICENSE](LICENSE) preserves the upstream license and copyright notice.

The Fusion archive uses faceted solids reconstructed from the model geometry. The assembly preserves the validated link tree and the moving joints' axes, anchors, and limits. Some open visual surfaces on `base_link`, `shoulder_rotation`, `shoulder_to_elbow`, `elbow_to_wrist_extension`, `elbow_to_wrist`, `gripper_static_finger` were omitted or replaced with solid geometry from the same Menagerie model. Open visual meshes were repaired with measured surface bounds. Fusion uses the opposite coordinate direction for `base_rotation`, `elbow`, `gripper`. Their limits were transformed to preserve the physical travel. See [provenance.json](provenance.json) for the affected links and source geometry.

Fusion computes physical properties from the reconstructed solids. Use the official MJCF for the original inertials, contact geometry, materials, actuators, sensors, and simulation tuning.

Verified by reopening the archive in Autodesk Fusion 2707.1.23, exporting with the ACDC4Robot v1.2.0 development candidate, and comparing the resulting model with Menagerie in MuJoCo 3.12.0. The result has 7 links and 6 moving joints. The comparison used 9 configurations and a 200-step MuJoCo smoke test.
