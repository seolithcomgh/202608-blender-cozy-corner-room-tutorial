# Step 004 — Build the Chair Frame

## Goal

Construct the armchair silhouette from five rounded boxes.

## Before you start

- Complete [Step 003](../step-003/README.md).
- Open `output/cozy-corner-room-step-003.blend`.

## What you will do

You will model the chair base, back, and two arms around the composition guide.

## Instructions

1. Create a `CHAIR` collection and add an Empty named `Chair_Root` at `(0.45, 0.40, 0)`.
2. Add `Chair_Base` at `(0.45, 0.40, 0.48)` with Dimensions `(1.55, 1.35, 0.48)`.
3. Add `Chair_Back` at `(0.45, 0.94, 1.25)` with Dimensions `(1.55, 0.28, 1.45)` and Rotation X `-6°`.
4. Add `Chair_Arm_L` and `Chair_Arm_R` at X `-0.25` and `1.15`, Y `0.35`, Z `0.92`, each with Dimensions `(0.28, 1.25, 0.75)`.
5. Apply scale and add Bevel modifiers: Width `0.10 m`, Segments `5`.
6. Parent all four parts to `Chair_Root` while preserving their transforms.
7. Use **File > Save As** to save `output/cozy-corner-room-step-004.blend`.

## Checkpoint

- [ ] The chair reads clearly in silhouette.
- [ ] All four parts are parented to `Chair_Root`.
- [ ] No arm intersects the back outside the rounded bevel.

## If something goes wrong

If parenting moves a part, undo, select the part then `Chair_Root`, use `Ctrl+P > Object (Keep Transform)`, and try again.

## Next step

[Add chair cushions and legs](../step-005/README.md).
