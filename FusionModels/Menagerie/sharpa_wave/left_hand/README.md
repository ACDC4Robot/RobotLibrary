# Sharpa Wave (Simplified Fusion Model)

[left_hand_simplified.f3d](left_hand_simplified.f3d) is a simplified Fusion reconstruction derived from the [official Menagerie MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/sharpa_wave/left_hand.xml) at revision `526cc497b734`. See the [upstream source and attribution](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/sharpa_wave/README.md). The bundled [LICENSE](LICENSE) preserves the upstream license and copyright notice.

The Fusion archive uses faceted solids reconstructed from the model geometry. The assembly preserves the validated link tree and the moving joints' axes, anchors, and limits. Some open visual surfaces on `left_hand_C_MC`, `left_thumb_MC`, `left_thumb_PP`, `left_index_PP`, `left_index_MP`, `left_middle_PP`, `left_middle_MP`, `left_ring_PP`, `left_ring_MP`, `left_pinky_PP`, `left_pinky_MP` were omitted or replaced with solid geometry from the same Menagerie model. See [provenance.json](provenance.json) for the affected links and source geometry.

Fusion computes physical properties from the reconstructed solids. Use the official MJCF for the original inertials, contact geometry, materials, actuators, sensors, and simulation tuning.

Verified by reopening the archive in Autodesk Fusion 2707.1.23, exporting with the ACDC4Robot v1.2.0 development candidate, and comparing the resulting model with Menagerie in MuJoCo 3.12.0. The result has 23 links and 22 moving joints. The comparison used 25 configurations and a 200-step MuJoCo smoke test.
