---
id: creative-arts.animation.pipeline.cel-body-from-3d-part-labels
name: cel-body-from-3d-part-labels
category: creative-arts
field: animation
product: pipeline
tags: [animation, pipeline, 2d-animation, cel-shading, anime, 3d-layout, part-labels, consistency, costume, compositing, head-swap, python, opencv, blender]
level: advanced
status: draft
description: "Paint a 2D character's body every frame from a 3D part-label pass: flat master colours, one shadow sliver per part, boundary ink, cel head; the costume cannot drift."
sources: ["https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf"]
licence: Apache-2.0
version: 1
updated: 2026-12-15
---

# Cel body from 3D part labels

**Goal:** paint a 2D character's body on every frame straight from a 3D motion layer. The costume is carried by
the 3D body, so it cannot drift between frames, and the result still reads as a flat cel drawing. No image model is
involved. Use it when drawn or generated frames keep changing costume between key drawings. It is the 2D-cel cousin
of how fighting games made 3D read as hand-drawn anime (Guilty Gear Xrd talk in sources).

## When it beats drawing over a guide

- Measured on a six-frame carry walk (15 Dec 2026): the frame-to-frame figure-colour histogram change was 3.8 on
  average (worst 6.2). A walk built from two generated key drawings scored 13.0, jumping to 42.5 where the second key
  took over. Both followed the 3D silhouette equally (IoU 0.85 vs 0.83). A blind reviewer picked the painted body for
  producing many shots: clean, finished flat cel, and any error is the same in every frame, so it is fixed once.
- It only carries the costume the 3D body has. On a generic mannequin it shows the mannequin's garments in the
  character's colours ("stable on the wrong costume"). Model the costume pieces (jacket, tie, shoes) on the 3D body
  before judging the look.
- Take each part's colour from the approved design master, never from a generated drawing. A generated key had
  already drifted (orange slip-ons, no tie), and the painted body inherited that drift in every frame.

## Inputs

- A part-label pass from the 3D layer: one emission colour per body part (the vertex group with the most weight),
  anti-aliasing off, decoded to the nearest palette colour (see `3d-motion-layer-for-2d-drawing-guides`).
- The same frame's 3D guide render (toon render with contour lines), mapped into the drawing frame exactly like the
  labels.
- One flat colour per part, the character's 2D head (a cel head system with expressions), and the shadow multiply the
  head uses (here 0.74, 0.71, 0.78: darker and cooler, light from the upper left).

## Steps

1. **Smooth the labels.** The label pass assigns whole triangles to a part, so part borders zigzag, and nearest-neighbour
   upscaling adds steps. Blur each part's one-hot mask (sigma about 4 px at 832x1216), take the arg-max, and take the
   figure as the blurred union above 0.5.
2. **Fill holes in the figure.** Meshes with no vertex group (eyes, glasses) come out unlabelled and leave holes the
   colour of the paper. Fill them, and give each filled pixel the nearest part.
3. **Fill each part flat** with its colour.
4. **Shadow: one sliver per part on the side away from the light**, not the guide's toon bands; on a generic mesh those
   mottled the trousers into blotches. Sliver = the part minus itself shifted toward the light by about 30 % of the
   part's width (0.6 x the part's largest distance-transform value), then a small opening. Box-like props (paper bags)
   can keep the guide's own two-tone split, because flat faces band cleanly.
5. **Ink.** Silhouette about 8 px, inside the figure edge. Part boundaries, about 7 px, where the two parts are not
   skeletal neighbours (arm over torso, leg over leg, hand on bag) or their colours differ by more than 40 in RGB (cuff,
   hem, shoe). Inside the figure, add the guide's own contour ink (black-hat 9x9 above 50) for occlusion edges between
   parts of the same colour, such as a sleeve over the chest.
6. **Head.** Bridge a solid neck before the head swap: a skin-coloured block from the bottom of the head label to the
   top of the torso, about 40 % of the head label's width. The label neck was about 16 px wide and partly unlabelled,
   so the head swap's narrowest-row neck missed it and the cel head floated free of the body.
7. **Paper colour.** Paint on a paper colour far from every fill and shadow (about 95 or more, summed RGB). The figure
   segmentation used for compositing keeps pixels more than 40 from the paper and keeps only the largest piece. On the
   usual pale paper the cream cardigan fell out of the mask, the head became a separate piece, and the compositor
   dropped the head from four of six frames.
8. **Check every frame:** exactly one figure piece after segmentation, then the histogram change between frames, then
   a blind side-by-side against the master and the method it replaces.

## Gotchas

- Judge the composite, not only the frames. A figure-mask problem looks fine on the paper and only shows when the head
  vanishes on the background.
- Ink that looks right at drawing size disappears at review size. An 8 px silhouette at 832x1216 matched the 8-12 px
  line of generated keys.
- Ragged hems remain where garment labels meet (trouser cuffs) even after smoothing. Give garment edges their own mesh
  edge loops on the 3D body.

## Verify

- Segmentation reports one figure per frame.
- The histogram change between consecutive frames stays under about 7, with no jump at any frame.
- A blind reviewer comparing with the master names no costume change between frames.
