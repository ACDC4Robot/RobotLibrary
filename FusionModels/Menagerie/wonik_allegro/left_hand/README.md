# Allegro Hand V3 (Simplified Fusion Model)

[left_hand_simplified.f3d](left_hand_simplified.f3d) is a simplified Fusion reconstruction derived from the [official Menagerie MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/wonik_allegro/left_hand.xml) at revision `526cc497b734`. See the [upstream source and attribution](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/wonik_allegro/README.md). The bundled [LICENSE](LICENSE) preserves the upstream license and copyright notice.

The Fusion archive uses faceted solids reconstructed from the model geometry. The assembly preserves the validated link tree and the moving joints' axes, anchors, and limits. The Fusion rest pose uses an in-range reference for `thj0`. Some link coordinate frames align with their joint axes. The world geometry and physical joint motion were verified against the source. See [provenance.json](provenance.json) for the affected links and source geometry.

Fusion computes physical properties from the reconstructed solids. Use the official MJCF for the original inertials, contact geometry, materials, actuators, sensors, and simulation tuning.

Verified by reopening the archive in Autodesk Fusion 2707.1.23, exporting with the ACDC4Robot v1.2.0 development candidate, and comparing the resulting model with Menagerie in MuJoCo 3.12.0. The result has 21 links and 16 moving joints. The comparison used 19 configurations and a 200-step MuJoCo smoke test.
