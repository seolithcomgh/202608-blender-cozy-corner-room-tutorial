# Step 010 — Create the Material Palette

## Goal

Unify every prop with a small, reusable set of Principled materials.

## Before you start

- Complete [Step 009](../step-009/README.md).
- Open `output/cozy-corner-room-step-009.blend`.

## What you will do

You will create cream, terracotta, sage, pale oak, navy, woven tan, and emissive lamp materials.

## Instructions

1. In the Shader Editor, create `MAT_Wall_Cream` with Roughness `0.82` and assign it to both walls.
2. Create `MAT_Terracotta_Fabric` with Roughness `0.72` for the chair frame and seat.
3. Create `MAT_Sage_Fabric` for `Cushion_Back`, and `MAT_Navy_Metal` with Metallic `0.45`, Roughness `0.30` for the lamp and mug.
4. Create `MAT_Pale_Oak` with Roughness `0.48` for the floor, table, shelf, frame, and chair legs.
5. Create `MAT_Rug_Tan` with Roughness `0.90`, plus a subtle Noise-to-Bump connection with Strength `0.10`.
6. Create `MAT_Lamp_Emission`, set Emission Color warm cream and Emission Strength `4.0`, and assign it only to `Lamp_Bulb`.
7. Color books and art with the same terracotta, sage, navy, and cream materials instead of adding unnecessary shaders.
8. Use **File > Save As** to save `output/cozy-corner-room-step-010.blend`.

## Checkpoint

- [ ] The Material list contains the seven named core materials.
- [ ] The scene reads as one palette and no object shows the magenta missing-texture color.
- [ ] `output/cozy-corner-room-step-010.blend` exists.

## If something goes wrong

If a material appears on the wrong object, select that object and use the material slot dropdown; do not rename duplicate `.001` materials as a workaround.

## Next step

[Light and frame the room](../step-011/README.md).
