# Step 002 — Block the Corner Shell

## Goal

Create a floor and two walls that meet cleanly at a visible room corner.

## Before you start

- Complete [Step 001](../step-001/README.md).
- Open `output/cozy-corner-room-step-001.blend`.

## What you will do

You will add three measured cubes, apply their scales, and organize them in `ARCHITECTURE`.

## Instructions

1. Add a cube named `Floor`, set Location `(0, 0, -0.05)` and Dimensions `(6.0, 5.0, 0.10)`.
2. Add `Wall_Back` at `(0, 2.45, 1.50)` with Dimensions `(6.0, 0.10, 3.0)`.
3. Add `Wall_Right` at `(2.95, 0, 1.50)` with Dimensions `(0.10, 5.0, 3.0)`.
4. Select each object and use **Object > Apply > Scale** (`Ctrl+A`, then **Scale**).
5. Create a collection named `ARCHITECTURE` and move the three objects into it with `M`.
6. Add a Bevel modifier to each: Width `0.02 m`, Segments `3`, Limit Method **Angle**.
7. Use **File > Save As** to save `output/cozy-corner-room-step-002.blend`.

## Checkpoint

- [ ] Front and right orthographic views show sealed wall-to-floor seams.
- [ ] The Outliner lists three architecture objects with applied scale `(1, 1, 1)`.
- [ ] `output/cozy-corner-room-step-002.blend` exists.

## If something goes wrong

If a wall appears horizontal, reset its rotation to zero and enter the dimensions again rather than rotating the scaled object.

## Next step

[Place the rug and composition guides](../step-003/README.md).
