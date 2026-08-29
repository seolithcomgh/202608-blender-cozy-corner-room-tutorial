# Troubleshooting

## The room looks flat

Confirm the floor, `Wall_Back`, and `Wall_Right` meet at the origin corner, and keep the camera at a three-quarter angle so both walls remain visible.

## Bevels distort an object

Apply scale with **Object > Apply > Scale** before adding or adjusting the Bevel modifier. Reduce the bevel width if it exceeds the thinnest dimension.

## Props disappear into the wall or floor

Open the Item sidebar with `N` and compare the object's location with the checkpoint. Move it a few centimeters away from the surface; do not scale the entire room to compensate.

## The render is noisy or too dark

Use the documented EEVEE engine, verify that `Key_Window`, `Fill_Room`, and `Lamp_Glow` are enabled, and check that the render view transform is AgX.

## The reference appears pink

Use **Image > Replace** to reload `docs/images/reference.png`, then choose **File > External Data > Pack Resources** and resave your learner file.

## Safe recovery

Close without saving, reopen your previous `output/cozy-corner-room-step-NNN.blend`, and repeat only the current lesson. Each step uses **Save As**, so an earlier learner-owned recovery file remains unchanged.
