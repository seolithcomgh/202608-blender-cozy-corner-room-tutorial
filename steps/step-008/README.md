# Step 008 — Build the Wall Shelf, Books, and Plant

## Goal

Fill the left wall with a compact reusable prop arrangement.

## Before you start

- Complete [Step 007](../step-007/README.md).
- Open `output/cozy-corner-room-step-007.blend`.

## What you will do

You will make a shelf board, supports, linked book copies, a planter, and simple leaves.

## Instructions

1. Create a `SHELF_PROPS` collection and add `Shelf_Board` at `(-1.25, 2.25, 1.78)` with Dimensions `(2.10, 0.38, 0.12)`.
2. Add two cube supports under the board named `Shelf_Support_L` and `Shelf_Support_R`.
3. Add `Book_A`, a rounded cube, then make linked duplicates with `Alt+D` named `Book_B` and `Book_C`; vary only scale Z and color later.
4. Add a cylinder `Planter` at `(-0.70, 2.02, 2.05)` with Dimensions `(0.34, 0.34, 0.28)`.
5. Create three stretched UV spheres named `Leaf_A` through `Leaf_C`, rotate them outward, and place their bases inside the planter.
6. Parent the arrangement to `Shelf_Root` and keep every prop resting on the board top.
7. Use **File > Save As** to save `output/cozy-corner-room-step-008.blend`.

## Checkpoint

- [ ] The shelf is visibly attached to `Wall_Back` and all five prop silhouettes are readable.
- [ ] Moving `Shelf_Root` moves the complete arrangement.
- [ ] `output/cozy-corner-room-step-008.blend` exists.

## If something goes wrong

If linked books all change position together, confirm you used Object Mode; linked duplicates share mesh data but retain independent transforms.

## Next step

[Add the framed wall art](../step-009/README.md).
