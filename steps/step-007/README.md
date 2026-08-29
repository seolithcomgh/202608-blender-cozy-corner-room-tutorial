# Step 007 — Build the Floor Lamp

## Goal

Create a tall navy lamp with a readable bent-neck silhouette.

## Before you start

- Complete [Step 006](../step-006/README.md).
- Open `output/cozy-corner-room-step-006.blend`.

## What you will do

You will combine cylinders, a curve, and a cone-shaped shade.

## Instructions

1. Create a `LAMP` collection and add `Lamp_Base`, a cylinder at `(1.75, 0.65, 0.08)` with Dimensions `(0.62, 0.62, 0.16)`.
2. Add `Lamp_Stem`, a cylinder at `(1.75, 0.65, 1.25)` with Dimensions `(0.07, 0.07, 2.35)`.
3. Add a Bezier curve `Lamp_Neck` from the stem top toward `(1.30, 0.30, 2.28)` and set Bevel Depth to `0.035 m`.
4. Add a cone named `Lamp_Shade` at `(1.22, 0.22, 2.18)`, with top radius `0.18`, bottom radius `0.36`, depth `0.42`, and rotate it to aim down toward the chair.
5. Add a UV sphere `Lamp_Bulb` inside the shade, scaled to `0.10 m`.
6. Parent all pieces to `Lamp_Root` and verify the base remains on the rug or floor.
7. Use **File > Save As** to save `output/cozy-corner-room-step-007.blend`.

## Checkpoint

- [ ] The lamp is taller than the chair and the shade points toward the seat.
- [ ] The bulb is visible only from beneath the shade.
- [ ] `output/cozy-corner-room-step-007.blend` exists.

## If something goes wrong

If the shade points sideways, compare it with `docs/images/final-render.png` and rotate in small `5°` increments around local X or Y.

## Next step

[Build the shelf, books, and plant](../step-008/README.md).
