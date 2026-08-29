# Step 005 — Add Chair Cushions and Legs

## Goal

Turn the frame into a comfortable, grounded chair.

## Before you start

- Complete [Step 004](../step-004/README.md).
- Open `output/cozy-corner-room-step-004.blend`.

## What you will do

You will add two rounded cushions and duplicate one tapered-looking cylindrical leg.

## Instructions

1. Add `Cushion_Seat` at `(0.45, 0.24, 0.78)` with Dimensions `(1.12, 0.92, 0.22)`.
2. Add `Cushion_Back` at `(0.45, 0.72, 1.30)` with Dimensions `(1.08, 0.22, 0.82)` and Rotation X `-6°`.
3. Apply scale and add Bevel modifiers to both cushions: Width `0.10 m`, Segments `6`.
4. Add a 24-vertex cylinder named `Chair_Leg_FL` at `(-0.08, -0.02, 0.21)` with Dimensions `(0.16, 0.16, 0.42)`.
5. Duplicate it to `Chair_Leg_FR`, `Chair_Leg_BL`, and `Chair_Leg_BR` at X `0.98` and Y `0.80` as appropriate.
6. Parent cushions and legs to `Chair_Root`; keep every leg bottom at floor Z `0`.
7. Use **File > Save As** to save `output/cozy-corner-room-step-005.blend`.

## Checkpoint

- [ ] The chair has two visibly separate cushions and four floor-contacting legs.
- [ ] Moving `Chair_Root` moves the complete chair.
- [ ] `output/cozy-corner-room-step-005.blend` exists.

## If something goes wrong

If a leg floats, set its Z location to half its height (`0.21 m`) and verify the floor top is at Z `0`.

## Next step

[Build the side table and mug](../step-006/README.md).
