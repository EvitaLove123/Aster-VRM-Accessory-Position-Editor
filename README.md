# Aster-VRM-Accessory-Position-Editor

Android-first browser tool for direct accessory/hair positioning on VRM 0.x models.

## Current prototype
- VRM loading (three.js + three-vrm)
- Scene node list and name filtering
- Direct Move / Rotate / Scale gizmo
- Bone reparenting
- Undo/redo scaffolding and camera reset

## Not yet implemented
- VRM 0.x export and reliable metadata/extensions preservation
- Full mesh/submesh selection where an accessory is merged into a mesh
- Robust history for reparenting and transform changes

The exporter is deliberately not wired to generic GLTF export because that could strip VRM 0.x metadata and extensions.