# Leap Hand (Simplified Fusion Model)

[left_hand_simplified.f3d](left_hand_simplified.f3d) is a simplified Fusion reconstruction derived from the [official Menagerie MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/leap_hand/left_hand.xml) at revision `526cc497b734`. See the [upstream source and attribution](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/leap_hand/README.md). The bundled [LICENSE](LICENSE) preserves the upstream license and copyright notice.

The Fusion archive uses faceted solids reconstructed from the model geometry. The assembly preserves the validated link tree and the moving joints' axes, anchors, and limits. Some open visual surfaces on `palm`, `if_bs`, `if_px`, `if_md`, `if_ds`, `mf_bs`, `mf_px`, `mf_md`, `mf_ds`, `rf_bs`, `rf_px`, `rf_md`, `rf_ds`, `th_mp`, `th_px`, `th_ds` were omitted or replaced with solid geometry from the same Menagerie model. Fusion uses the opposite coordinate direction for `if_mcp`, `if_rot`, `if_pip`, `if_dip`, `mf_mcp`, `mf_rot`, `mf_pip`, `mf_dip`, `rf_mcp`, `rf_rot`, `rf_pip`, `rf_dip`, `th_axl`, `th_mcp`, `th_ipl`. Their limits were transformed to preserve the physical travel. See [provenance.json](provenance.json) for the affected links and source geometry.

Fusion computes physical properties from the reconstructed solids. Use the official MJCF for the original inertials, contact geometry, materials, actuators, sensors, and simulation tuning.

Verified by reopening the archive in Autodesk Fusion 2707.1.23, exporting with the ACDC4Robot v1.2.0 development candidate, and comparing the resulting model with Menagerie in MuJoCo 3.12.0. The result has 17 links and 16 moving joints.
