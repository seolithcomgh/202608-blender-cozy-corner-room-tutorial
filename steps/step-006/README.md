# Step 006 — Build the Side Table and Mug

## Goal

Add a secondary prop group that supports the reading-nook story.

## Before you start

- Complete [Step 005](../step-005/README.md).
- Open `output/cozy-corner-room-step-005.blend`.

## What you will do

You will model a round table, three legs, a mug body, and a curve handle.

## Instructions

1. Create a `TABLE` collection and add `Table_Top`, a 48-vertex cylinder at `(-1.35, 0.15, 0.66)` with Dimensions `(0.95, 0.95, 0.12)`.
2. Add `Table_Leg_A`, a cylinder at `(-1.35, 0.15, 0.33)` with Dimensions `(0.14, 0.14, 0.66)`; duplicate it twice around the top.
3. Add a cylinder named `Mug_Body` at `(-1.35, 0.15, 0.88)` with Dimensions `(0.28, 0.28, 0.32)`.
4. Add a Bezier curve named `Mug_Handle`, shape it into a C beside the body, set Bevel Depth to `0.035 m`, and convert it to mesh only after the silhouette is correct.
5. Apply scale and add small bevels to the table and mug body.
6. Parent the mug pieces to `Mug_Root` and table pieces to `Table_Root`.
7. Use **File > Save As** to save `output/cozy-corner-room-step-006.blend`.

## Checkpoint

- [ ] The table top sits at Z `0.72 m` and its legs touch the floor.
- [ ] The mug and handle read as one object group without intersecting the chair.
- [ ] `output/cozy-corner-room-step-006.blend` exists.

## If something goes wrong

If the curve handle twists, set Curve Twist Method to **Z-Up** and keep all control points in one vertical plane.

## Next step

[Build the floor lamp](../step-007/README.md).
