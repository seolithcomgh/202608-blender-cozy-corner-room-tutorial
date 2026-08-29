# Step 009 — Add the Framed Wall Art

## Goal

Balance the shelf with a simple original graphic on the right wall.

## Before you start

- Complete [Step 008](../step-008/README.md).
- Open `output/cozy-corner-room-step-008.blend`.

## What you will do

You will layer beveled boxes into a frame, mat, and abstract landscape.

## Instructions

1. Create an `ART` collection and add `Art_Frame` at `(2.88, 0.75, 1.72)` with Dimensions `(0.10, 1.05, 1.35)`.
2. Add `Art_Mat` slightly inward at X `2.82` with Dimensions `(0.035, 0.88, 1.18)`.
3. Add `Art_Field` at X `2.79` with Dimensions `(0.025, 0.66, 0.86)`.
4. Add two flattened spheres named `Art_Hill_Back` and `Art_Hill_Front`, keeping them inside the field bounds.
5. Add a small cylinder `Art_Sun`, rotate it 90° so its circular face points into the room.
6. Parent all pieces to `Art_Root` and add bevel widths between `0.01` and `0.03 m`.
7. Use **File > Save As** to save `output/cozy-corner-room-step-009.blend`.

## Checkpoint

- [ ] The artwork sits flush on `Wall_Right` and uses only original primitive geometry.
- [ ] It stays clear of the lamp silhouette in camera view.
- [ ] `output/cozy-corner-room-step-009.blend` exists.

## If something goes wrong

If layers flicker, separate adjacent X locations by at least `0.02 m` instead of increasing their overall thickness.

## Next step

[Create the material palette](../step-010/README.md).
