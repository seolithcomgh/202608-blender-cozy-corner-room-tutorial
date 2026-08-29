# Step 012 — Render and Make a Personal Variation

## Goal

Save the guided project, create the 4K presentation image, and prove you can make an intentional variation.

## Before you start

- Complete [Step 011](../step-011/README.md).
- Open `output/cozy-corner-room-guided.blend`.

## What you will do

You will render the guided scene, duplicate the project, and alter one controlled palette decision.

## Instructions

1. Confirm the guided project is saved as `output/cozy-corner-room-guided.blend`.
2. Choose **Render > Render Image** (`F12`). Allow several minutes on slower hardware, then use **Image > Save As** to save `output/cozy-corner-room-final-render.png`.
3. Inspect the image at 100%: check wall seams, floor contact, bevel highlights, material assignments, and prop separation.
4. Use **File > Save As** to create `output/cozy-corner-room-variation.blend` before changing anything.
5. Duplicate `MAT_Terracotta_Fabric`, rename it `MAT_Deep_Sage_Variation`, choose a deep sage color, and assign it only to the chair frame and seat.
6. Save, then render a preview for comparison. Keep geometry, camera, and lighting unchanged so the color choice is the only variable.

## Checkpoint

- [ ] `output/cozy-corner-room-final-render.png` is exactly 3840×2160.
- [ ] Both learner-owned `.blend` files open in Blender 5.2 LTS.
- [ ] The variation is visibly distinct without removing any learning result.

## If something goes wrong

If you changed the guided file accidentally, close without saving and reopen `output/cozy-corner-room-guided.blend`. Render again only if the learner PNG is missing or has the wrong dimensions.

## Next step

Return to the [tutorial overview](../../README.md), compare your learner render with [`../../docs/images/final-render.png`](../../docs/images/final-render.png), and revisit any checkpoint whose visible result differs unexpectedly.
