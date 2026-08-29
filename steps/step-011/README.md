# Step 011 — Light and Frame the Room

## Goal

Create a clear 16:9 composition with warm key light, cool fill, and practical lamp glow.

## Before you start

- Complete [Step 010](../step-010/README.md).
- Open `output/cozy-corner-room-step-010.blend`.

## What you will do

You will add three lights, set an EEVEE camera, and configure the 4K render.

## Instructions

1. Add a camera named `Camera_Room` at `(-6.8, -8.4, 3.25)`, set Lens to `50 mm`, and aim it at `Room_Focus`.
2. Set Output Resolution to `3840 × 2160`, Percentage `100%`, Frame Rate `24 fps`, and File Format **PNG**.
3. Choose render engine **EEVEE**, and set Color Management View Transform to **AgX** with Look **Medium High Contrast**.
4. Add area light `Key_Window` at `(-4.5, -3.5, 5.5)`, Energy `1150 W`, Size `4.0 m`, warm color, aimed at the chair.
5. Add `Fill_Room` at `(4.0, -1.5, 4.0)`, Energy `500 W`, Size `3.0 m`, soft cool color.
6. Add point light `Lamp_Glow` inside the shade, Energy `120 W`, Radius `0.18 m`, warm color.
7. Render a 25% test and check that the chair remains the focal point without clipping either wall.
8. Use **File > Save As** to save the guided scene as `output/cozy-corner-room-guided.blend`.

## Checkpoint

- [ ] Camera view shows both walls and every major prop.
- [ ] Render settings read `3840 × 2160` at 24 fps.
- [ ] `output/cozy-corner-room-guided.blend` exists.

## If something goes wrong

If highlights clip, reduce `Key_Window` energy before changing material colors. If framing is tight, move the camera back rather than widening below `40 mm`.

## Next step

[Render and make a personal variation](../step-012/README.md).
