# WALL-E robot CAD package

## Files

- `Assembled_Model/Robot_Final.f3d` — editable Fusion 360 assembly.
- `Individual_Parts/` — 449 binary STL exports, millimetres, high mesh refinement. `Export_Manifest.csv` maps each file to its assembly component and records its native size and mesh details.
- `Robot_Final_preview.png` — assembled model preview.

The assembly includes the revised symmetrical arms and mechanical shoulders, black eyes with white iris and highlight details, four tires, and 108 chain links. The eye accents are 0.8 mm thick. The six shoulder, elbow, and grip joints are saved in a symmetric 17° / 7° / 24° pose.

## Mesh and assembly checks

- All 449 STLs exported successfully: 1,838,862 triangles total.
- All meshes are closed and manifold; 0 nonmanifold edges.
- Maximum STL-to-CAD dimension difference: 0.015945 mm. Maximum mesh-to-solid volume difference: 0.1399%.
- Reopened the Fusion archive and confirmed 449 visible bodies, six valid arm joints, four tires, and 108 chain links.
- Compared against the original robot: 283 shared bodies and 16 component placements matched with no differences.

The check reports are saved beside this README: `Fusion_Assembly_Check.json`, `STL_Check.json`, `Original_Geometry_Check.json`, `Final_Pose_Check.json`, and `Eye_Optics_Check.json`.

## Print and hardware notes

STLs are dimensioned and mesh-checked for slicing. Review print orientation, material, clearances, and fastener choices for your printer before fabrication. Files named with `servo_envelope`, `board_envelope`, or `horn_reference` are fit-check representations of purchased hardware; do not print them as functional servos, boards, or horns. Confirm the physical servo and horn dimensions before printing their mounts. The assembly's full-can lifting performance and physical fit have not been tested.
