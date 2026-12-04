# Flexiv Robotics Rizon4 (Simplified Fusion Model)

**Deprecated on 2026-12-05.** The simplified Fusion archive omits the
`link6_0` visual at the wrist. At the same joint pose, the source wrist had
at most 5.00 mm of clearance and the Fusion archive gap was at least
28.14 mm. The archive remains available for existing references.

[flexiv_rizon4_simplified.f3d](flexiv_rizon4_simplified.f3d) is a simplified Fusion reconstruction derived from the [official Menagerie MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/flexiv_rizon4/flexiv_rizon4.xml) at revision `526cc497b734`. See the [upstream source and attribution](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/flexiv_rizon4/README.md). The bundled [LICENSE](LICENSE) preserves the upstream license and copyright notice.

The Fusion archive uses faceted solids reconstructed from the model geometry. The assembly preserves the validated link tree and the moving joints' axes, anchors, and limits. Some open visual surfaces on `base`, `link1`, `link2`, `link3`, `link4`, `link5`, `link6` were omitted or replaced with solid geometry from the same Menagerie model. Open visual meshes were repaired with measured surface bounds. The Fusion rest pose uses an in-range reference for `joint6`. Some link coordinate frames align with their joint axes. The world geometry and physical joint motion were verified against the source. See [provenance.json](provenance.json) for the affected links and source geometry.

Fusion computes physical properties from the reconstructed solids. Use the official MJCF for the original inertials, contact geometry, materials, actuators, sensors, and simulation tuning.

Verified by reopening the archive in Autodesk Fusion 2707.1.23, exporting with the ACDC4Robot v1.2.0 development candidate, and comparing the resulting model with Menagerie in MuJoCo 3.12.0. The result has 8 links and 7 moving joints. The comparison used 10 configurations and a 200-step MuJoCo smoke test.
