# Kinova Gen3 (Simplified Fusion Model)

[gen3_simplified.f3d](gen3_simplified.f3d) is a simplified Fusion reconstruction derived from the [official Menagerie MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/kinova_gen3/gen3.xml) at revision `526cc497b734`. See the [upstream source and attribution](https://github.com/google-deepmind/mujoco_menagerie/blob/526cc497b73413ecd990200b926be9357c6e6b26/kinova_gen3/README.md). The bundled [LICENSE](LICENSE) preserves the upstream license and copyright notice.

The Fusion archive uses faceted solids reconstructed from the model geometry. The assembly preserves the validated link tree and the moving joints' axes, anchors, and limits. Some open visual surfaces on `base_link`, `bracelet_link` were omitted or replaced with solid geometry from the same Menagerie model. Facet counts were reduced on 5 source meshes. Open visual meshes were repaired with measured surface bounds. See [provenance.json](provenance.json) for the affected links and source geometry.

Fusion computes physical properties from the reconstructed solids. Use the official MJCF for the original inertials, contact geometry, materials, actuators, sensors, and simulation tuning.

Verified by reopening the archive in Autodesk Fusion 2707.1.23, exporting with the ACDC4Robot v1.2.0 development candidate, and comparing the resulting model with Menagerie in MuJoCo 3.12.0. The result has 8 links and 7 moving joints. The comparison used 10 configurations and a 200-step MuJoCo smoke test.
