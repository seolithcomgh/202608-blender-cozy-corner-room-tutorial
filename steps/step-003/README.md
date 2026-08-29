# Step 003 — Place the Rug and Composition Guides

## Goal

Define the visual footprint before modeling detailed furniture.

## Before you start

- Complete [Step 002](../step-002/README.md).
- Open `output/cozy-corner-room-step-002.blend`.

## What you will do

You will add a beveled rug and empties marking the chair, table, and lamp zones.

## Instructions

1. Add a cube named `Rug` at `(0.15, 0.15, 0.015)` with Dimensions `(3.9, 2.9, 0.03)`.
2. Apply scale and add a Bevel modifier with Width `0.04 m` and Segments `4`.
3. Create a `COMPOSITION_GUIDES` collection.
4. Add Plain Axes empties named `Guide_Chair`, `Guide_Table`, and `Guide_Lamp` at `(0.45, 0.40, 0)`, `(-1.35, 0.15, 0)`, and `(1.75, 0.65, 0)`.
5. Set each guide Display Size to `0.20 m` and move `Rug` into `ARCHITECTURE`.
6. Orbit to confirm that the zones leave a clear path between the chair and table.
7. Use **File > Save As** to save `output/cozy-corner-room-step-003.blend`.

## Checkpoint

- [ ] The rug rests just above the floor without flicker.
- [ ] Three named guides form a balanced triangle in top view.
- [ ] `output/cozy-corner-room-step-003.blend` exists.

## If something goes wrong

If the rug flashes against the floor, raise its Z location to `0.02 m`; do not make it much thicker.

## Next step

[Build the chair frame](../step-004/README.md).
