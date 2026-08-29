# Step 001 — Set Up the Reference and Room Scale

## Goal

Start a clean metric scene, load the reference, and establish a repeatable viewing setup.

## Before you start

- Open Blender 5.2 LTS with **File > Defaults > Load Factory Settings**.
- Keep this repository's `output/` folder available for your learner-owned saves.

## What you will do

You will switch to metric units, add a hidden-in-render reference image, and create the `Room_Focus` guide.

## Instructions

1. In **Scene Properties > Units**, choose **Metric** and leave Unit Scale at `1.000`; one Blender unit now represents one meter.
2. Delete the default cube with `X`, but keep the scene empty otherwise.
3. Use **Shift+A > Image > Reference** and open `../../docs/images/reference.png` from this step folder.
4. Name the image object `Reference_Cozy_Corner`, set Opacity to `0.35`, and disable its render visibility in the Outliner.
5. Add **Shift+A > Empty > Plain Axes**, name it `Room_Focus`, and set Location to `X 0`, `Y 0`, `Z 1.35`.
6. Use **File > External Data > Pack Resources** so the reference travels with your project.
7. Save as `output/cozy-corner-room-step-001.blend` from the tutorial root.

## Checkpoint

- [ ] The Outliner contains exactly `Reference_Cozy_Corner` and `Room_Focus`.
- [ ] The scene uses meters and the reference cannot render.
- [ ] `output/cozy-corner-room-step-001.blend` exists.

## If something goes wrong

If the image lies flat, set its Rotation X to `90°`. If it appears pink, use **Image > Replace** to reload `docs/images/reference.png`, pack resources again, and resave.

## Next step

[Block the corner shell](../step-002/README.md).
