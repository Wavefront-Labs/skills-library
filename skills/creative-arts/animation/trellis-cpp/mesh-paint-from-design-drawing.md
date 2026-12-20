---
id: creative-arts.animation.trellis-cpp.mesh-paint-from-design-drawing
name: mesh-paint-from-design-drawing
category: creative-arts
field: animation
product: trellis-cpp
tags: [animation, trellis-cpp, image-to-3d, single-image-3d, 3d-character, mesh-painting, vertex-colour, face-labels, texture-projection, front-projection, proportion-fit, silhouette-iou, toon-render, cel-shading, eevee, freestyle, turnaround, character-turnaround, model-sheet, k-means, lab, opencv, numpy, blender, scoring, base-mesh]
level: advanced
status: draft
description: "Colour a generated 3D character mesh from its one design drawing, refit its proportions to the drawing, render a toon turnaround and score it against the drawing. Use after image-to-3D."
sources: ["https://docs.blender.org/manual/en/latest/render/freestyle/index.html", "https://docs.opencv.org/4.x/d1/d5c/tutorial_py_kmeans_opencv.html"]
licence: Apache-2.0
version: 1
updated: 2026-12-20
---

# Paint a generated character mesh from its design drawing, then render a scored turnaround

**Goal:** turn the mesh from `creative-arts.animation.trellis-cpp.character-mesh-from-design-drawing` (whose own
texture can come out black) into a flat-colour toon turnaround that matches the drawing. For painting a 2D body from
part labels per frame see `creative-arts.animation.pipeline.cel-body-from-3d-part-labels`. Measured 15 Dec 2026 on a
141k-triangle mesh, Blender 4.5 EEVEE, numpy/OpenCV/scipy. Per-face labels cannot hold detail (see Limits).

## 0. Cut out and recolour the drawing without losing its lines

For a drawing with dark outlines on a plain background. Skip it if you already have a clean layered original.

- Fit a smooth plate (quadratic in x and y) to the background connected to the border, then take enclosed pockets that match it.
- Outline edge pixels are ink mixed with plate. Solve the mix for alpha and store pure ink, rather than cutting at a threshold:
  an on/off matte is what leaves halos and broken lines.
- Recolour a garment by the same mix: pixel = ink + share x (flat - ink), then swap the flat. Lines keep their anti-aliasing.
  Limit it to the garment's box and to pixels within about 12 levels of that mix. At 30, a white jumper's recolour took
  the hands too, because pale skin sits about 25 levels off white.
- Assert two things: the cut-out laid back on its own plate equals the drawing (mean error 0.8 to 1.2 levels on three
  drawings), and no plate colour is left inside the figure. Then look at it on a saturated background, where leftovers show.
- Result on three drawings: surface and hair passed 18 of 18 blind marks, against 0 of 12 for copies made with thresholds,
  a pasted head and painted shadows.

Repair weak hands on the drawing at this point, before any 3D. Generated figures often leave a scrap of skin under the cuff.

- Draw each hand as line art rather than inpainting it: one closed outline and three to four inner strokes (thumb across the
  fist, index knuckle, finger gaps; or finger gaps and a thumb for a relaxed hand), as smooth curves in a unit box.
- Place it by the two corners of the cuff, which give position and tilt. Use the drawing's own skin flat and ink width, and
  0.8 of that width for the inner strokes.
- Start the fill just below the cuff's own line, and let the strokes run up into that line, so the hand comes out from under
  the sleeve with no gap. Make the new hand big enough to cover the old one.
- Bumps along the bottom edge, one per finger, turn an egg shape into a fist.
- Result on three characters: hands passed 9 of 9 blind marks and all three passed "would this pass on TV" 9 of 9. The same
  drawings with their old hands got 0 of 6 (two characters checked).

## 1. Label the drawing
- Ink = dark pixels that a 7 px morphological opening removes (thin strokes). Everything else inside the matte is fill.
- Fill: k-means++ in Lab, K=14, fixed seed. Merge: a darker copy of another cluster is a shadow, so it joins it;
  near-twins (Lab dE < 16); tiny clusters; near-black clusters become ink.
- A shadow must cover fewer pixels than its base. Without that rule the links chain. On the second character the hoodie
  became the "shadow" of a 2k px rim highlight, and the hair became the skin's shadow (dE 32, under the tolerance of 34).
  The chain hoodie, its shadow, tinted ink lines, navy trousers then merged into one label. The first character's
  labels stayed pixel-identical under the rule.
- Assign shadows per connected piece, not per cluster. One cluster held the ear bowl's skin shadow (185,168,170) and the
  shoes' white shadow (185,179,196), and the whole cluster merged into white. The ear touches the head outline, so the back
  map wrapped white round the side of the head. Give each piece of 30 px or more to the base it touches (5 px, across
  ink) whose shadow colour is nearest its median. Smaller specks have noisy medians and keep the cluster's base. The first
  character's labels stayed pixel-identical.
- Drop a lighting tone painted into the drawing, such as a rim light, as unknown so the fill around it paints those
  faces. Kept as a label, it ran down one arm as a stripe. When the same colour is also a real garment, drop it on
  given rows only: the third character's white leg highlights matched her white shoes.
- A near-black garment (her turtleneck) falls under the near-black-to-ink rule. Keep the blobs of a near-black cluster
  that survive a 15 px opening as a garment; thin strokes and pupils stay ink. Make it opt-in: the second character's
  thick black hem band would qualify and change his finished labels.
- Make the matte binary and solid. A Lanczos-resized alpha rings into faint detached specks. At alpha > 0 every row
  split into runs and the crotch row moved 24 px, 2 % of the height. Threshold at 127 and fill enclosed holes (dropouts
  at head and neck seams) from the nearest figure colour.
- Island merge: an enclosed patch under 1.5 % of the figure within dE 34 of its surroundings joins them (a lit
  forehead matched the shoes; a global merge tied it to the skin). Merge by island, never globally.

## 2. Fit the front projection
- Uniform scale plus offsets from the bounding boxes of mesh and matte, then refine on silhouette IoU (0.936 reached).
- Rasterise a painter's-algorithm face-ID buffer at 2x. `fillPoly` drops sub-pixel triangles and leaves pinholes: add
  a 1 px polyline per triangle and a 3x3 closing (IoU 0.857 to 0.936).
- Fit both ways round: as built and turned 180 degrees about the vertical axis (negate X and depth: a rotation, so the
  winding holds). Built from a featureless clay silhouette, the third character's mesh faced away. As built it fitted at
  IoU 0.573 and painted her colours mirrored; turned, 0.855. Turn only on a clear win (0.05): a near-symmetric figure
  scores close both ways, and a false turn puts the face geometry on the back. The second character scored 0.905 as
  built and 0.867 turned. Print both scores.

## 3. Vote, then fill the hidden faces
- Vote on the refitted mesh (section 4 runs first). On the unfitted mesh the second character's jaw sat 9 rows below the
  drawing's chin, voted the hoodie collar's colour, and showed as a blue jaw in profile.
- A visible face votes with the drawing label under its pixels only if its normal component toward the camera is
  above 0.35 and it covers at least 3 px (edge-on faces pick up a neighbour's colour). Ink pixels vote with the
  majority fill in a 15 px window.
- Hidden faces take a back map: the label at their own front-projected position. A region touching the outline wraps
  round the body (garments); front-only details (collar, tie, buttons, eye whites) are replaced by the nearest wrapping
  label in the same row.
- **Weld vertices by position before building face adjacency.** glTF splits vertices at UV seams; unwelded, the back
  becomes its own island.
- Failed: nearest painted face over the surface (Dijkstra) spread the collar's white over the back.
- Head: unvoted faces above the hairline row become hair; back-facing ones go down to the nape row. Back-facing only
  left a bald skin dome at the side; stopping at the ear tops left a white cap on a skin stump.
- Clean up on the welded graph: 3 majority passes, then despeckle (same-label patches under 60 faces take their
  border's majority). Buttons and laces go too: fine detail belongs to a later drawing pass.
- Despeckle small fill patches in 2D before the vote as well: each pixel of a patch under 500 px takes the nearest bigger
  patch's label. Despeckled in 3D, the blobs of a thin belt each went whole to one side and left teeth along the waist;
  in 2D the seam splits down the belt's middle.
- Failed: relabelling ribbed knit trim (white with grey stripes) by stripe density in a 21 px window. At 0.3 it was
  blotchy, hit only one V edge, and caught the sleeve hatching; at 0.45 it caught almost nothing. Per-face labels do not
  hold rib knit: leave it to the drawing pass.
- Smooth the colour seams. With per-face labels every colour edge is a staircase one triangle deep, and the
  material-boundary line traces it as a torn hem (the reviewer's top fault on the third character). Move each vertex
  on a two-label seam toward the mean of its two seam neighbours. Use 30 Laplacian passes of 0.5, in the vertex's
  tangent plane, capped at 0.75 of its mean edge length, and undo any move that turns a face over (0 flipped). Leave
  junctions of three labels alone. Subdividing the mesh once (4x faces) only made the teeth smaller.
- A garment whose colour sits between two others splits its pixels between their labels. The first character's tie lies
  between his skin and his shoe tan, so it voted skin and showed as a skin wedge down his shirt. Relabel inside a box (skin to
  tan there). Check small pieces after the 2D despeckle: the tie's knot, a separate 382 px piece under the 500 px
  threshold, went and left the blade floating, until a second box bridged knot and blade.
- Hands drawn in shadow can share a colour with another garment's shadow. Her left hand was the lilac of her white shoes
  in shadow, and it voted black. Mark a box below each cuff as hand colour: every pixel but ink, off the figure too. Past
  the drawing's fingertips, the back map took the nearest label in the row, which was the skirt.

## 4. Refit proportions to the drawing
- Move landmark rows onto the drawing's, piecewise-linear in height: head top, neck, crotch, ground.
  - Neck = the narrowest OUTER width at 8-30 % down. A pixel-count search stops at the mouth, since gaps between arms
    and body count as narrow.
  - Crotch = where the gap between the legs ends at the centre column.
- Scale the head uniformly about the neck to the drawing's head height.
- Width: at 15 heights (13 + two in the shins) scale X and depth about the body axis so the body width matches;
  interpolate in height; 2 passes. Body width on a row is the run that holds the body's centre column (the middle of
  the legs at 75 % of the height). Outer width alone measures arm span on an arms-out figure: one fingertip made a row
  409 px wide over a 223 px torso. A "3+ runs" trigger misses that row, which has only 2 runs. The rule only helps once
  an arm comes free at the armpit. Above that the arm is part of the run, so the upper chest rows still measure shoulder
  plus upper arm.
- Legs: where the centre column falls between the legs in both silhouettes, fit each leg on its own. Use its width from
  the outer edge to the central gap (cuff folds leave 3 px slits that split runs), scale X only about the leg's own
  centre, and ramp up from 1 at the crotch. The outer width there is stance plus two legs. Fitting it thinned the shins
  18 % and made shoes about a third too wide, because the model's feet stood 52 px apart against the drawing's 123.
  Leave depth alone, since a shoe's depth is its length, and leave the stance to the pose.
- Reject a spike row. If a row's width ratio is more than 0.12 off BOTH neighbours, on the same side, use their mean.
  A clay-filled armpit keeps the model's arm joined to its torso down to 0.31 of the height, against the drawing's 0.29
  (one width row lower). That row measured
  torso plus arm root (231 px against 183) and was squeezed 24 % between rows scaled up 7 %. The arms move with the
  scale, so the reviewer saw a shoulder shelf and sleeves kinked at the elbow and blamed the model.
- A clay stand-in is a slab. The first character's clay torso was 0.096 of his height deep at every height, against
  0.17-0.27 on the mesh built from his arms-down design drawing, deepest at the belly (45 % of the height). The clay legs
  were half as deep as wide, and the arms already round. Deepening only the body run (the body width per row of the
  model's own silhouette: torso, legs, head) by a factor, about each row's own depth centre and fading to 1 over 2 % of
  the height past it, keeps arms held out as built. The front projection uses X and height only, so the front and its
  gates do not change. A factor of 2 gave 0.20-0.22 at every height: a deeper box, not a belly. The blind reviewer still
  read the side view as a slab and preferred the sheet from the drawing-built mesh. A constant factor adds thickness,
  not shape.
- Subtract the outline width first. Freestyle centres the line on the edge, so the render is one line-width wider than
  the mesh; without it the shoulders came out 3.3 % wide.
- Gate two shoulder bands (about 24-32 % and 30-36 % of height). One band can be gamed: a run passed at 30-36 % while
  3.5 % narrow at 24-32 %.

## 5. Render in EEVEE
- Emission toon: Diffuse > Shader to RGB > Constant colour ramp (threshold 0.2) > Emission. Shadow colour = base x
  (0.61, 0.49, 0.57) on coloured fills: 35-45 % darker and leaning red-purple, because green drops most. Near-neutral
  fills (white, grey, black) stay lighter, x (0.74, 0.71, 0.78). Standard view transform, transparent film.
- Sample shadows, don't judge them by eye. "About 20 % darker, slightly more saturated", noted by eye from the same TV
  anime frames, lost a blind A/B on shadows for 3 of 3 characters. The multiplier above is a least-squares fit to 7
  fill/shadow pairs sampled on characters (k-means on flat pixels of one garment or limb at a time, never the whole
  frame: backgrounds swamp it). It won 3 of 3.
- Freestyle: silhouette + border + external contour, and an inner set for material boundaries. Crease lines OFF:
  on generated meshes they read as dirty texture.
- Taubin-smoothed custom normals changed only 1-2 % of pixels: harmless, not the cure for blotchy shadows.
- Orthographic camera at zero elevation, views 0/45/90/180, about 2.5 s a view.
- Outline 1.3x the inner lines (4.5 and 3.5 px at 1216 px tall measured 4.57 and 3.38).
- Freestyle draws every line in one colour, but an anime line is a dark tint of the fill it borders. Tint it in 2D:
  render each frame twice, with lines in a marker colour no character wears (255, 0, 255) and without lines. In linear,
  premultiplied colour the pair gives each pixel's ink share; replace the ink with 0.37 x max x (c / max) ^ 2.2 per
  channel, where c is the mean fill in a 9 px box of the line-free frame and max its strongest channel: same hue, far
  more saturated, plain grey on white. Fitted to 19,751 line pixels of TV anime frames. It is a small gain over fill x 0.3
  (held-out error 14.5 against 15.8; a blind test saw it on one character of three).
- Two shortcuts that failed: finding ink by darkness smeared a black skirt (40, 44, 45), and unmixing the marker from a
  single render left 400-700 green fringe pixels a frame. Try every character: the first fault never showed on the one
  with no black clothes.
- Neither change adds flicker: frame-to-frame histogram change on 8-frame walks moved by 0.2 points or less.
- Ragged shadow edges come from broad bumps in the mesh. Average the vertex normals with their neighbours (150 passes on
  the welded mesh) before the constant ramp. More Taubin smoothing does nothing, because it keeps broad shapes by design,
  and turning cast shadows off does nothing either. Edge length over smoothed edge length fell from 1.97 to 1.48, 1.79 to
  1.58 and 1.40 to 1.35. At 800 passes the shadow swallows half the figure.
- Turn cast shadows off (`sun.data.use_shadow = False`). Through a constant ramp their soft edge prints grey smudges:
  3.5-6.6 % of the figure was off-palette, under 0.1 % without them. Form shadows, the chin on the neck included, stay.
- Shade each arm as two tubes: replace the normals of upper arm and forearm with the direction away from the posed bone
  axis, blended over the elbow and into the body at the shoulder. Each half then gets one even shadow band that changes
  only at the elbow, as in the reference (band 0.20-0.28 of the sleeve width). With cast shadows off, this won 18 of 18
  blind votes and cut walk flicker by about a fifth.
- Not worth it: turning the light for the arms alone until the band matched the measured reference share. The numbers
  matched, the blind test did not notice (6 new, 5 old, 7 no difference). Nor did limiting torso shadow in bent poses (from
  49-81 % down to 36-52 %: 7 new, 9 old, 2 no difference). How much shadow there is hardly registers; clean edges and the
  right marks do. Spend the effort on shape next.
- "Wobbly lines" can be the lines inside the figure. Measure before smoothing the outline: RMS distance of the contour from
  itself blurred was 0.31-0.51 px against 0.43 on the reference, so the silhouette was fine. The fixes that won 13 of 18
  blind votes: drop ink pieces under 170 px (1216 px canvas) that do not touch the outline, before adding the elbow
  strokes; and smooth the label seams (cuffs, hems) along themselves, 30 passes, on each posed frame.
- Scoring a body region: project the mesh into the render and check the silhouettes overlap (IoU above 0.95) first. A padded
  canvas shifted one such region and gave plausible, wrong numbers on two characters of three.
- Elbow strokes: a bent sleeve takes two short strokes from the crook into the cloth. Measured on three TV anime elbows:
  length 0.19 of the sleeve width at a 35 degree bend and 0.43 at 75, spread like a V in a slight bend and nearly parallel
  in a tight one. Use the bend as seen on screen, fade in from 20 to 35 degrees so nothing pops, and start where the
  straight edges of upper arm and forearm meet, not at the joint. Draw them into the ink share, so they take the line
  tint, and mask them with a triangle-id raster so a hidden elbow gets none. Keep one width, the inner-line weight: a
  taper to a hairline read as scratches. Won 15 of 18 blind votes; very tight bends can still look too long and parallel.
- Blind A/B with an AI reviewer: show every pair in both orders. On small differences the reviewers picked the right-hand
  image 13 of 15 times, so one random order can fake a win. Count a pick only if it holds in both orders.
  Reviewers also differ: two of them once split 6-0 and 0-6 on the same six pairs. Use three, and fix the pass mark first.

## 6. Score and sweep (front only has a target)
Render 18-27 settings (30-45 s) and score each against the drawing:
- Outline width = outline ink area / contour length (drawing: 4.2 px).
- Inner line width = 4 x mean distance-to-edge of interior ink pixels (drawing: 5.8 px). Not ink density, which
  rewards fattening the few lines a render has.
- Precision = share of render ink within 3 px of the drawing's ink.
- Mottle = shadow specks under 40 px per 10k body pixels, excluding a 2 px fringe round lines (else anti-aliasing wins).
- Detect ink by the line colour itself; a luminance cut counted shaded trousers and toe caps.
- Picked: silhouette 4.5, inner 4.5, crease off. The best value must be interior to the sweep: if it sits on an
  edge, extend the range.

## 7. Drawing pass over the render (adds the detail labels cannot hold)
Run the image model once per view with the render as both init and line guide (ControlNet lineart from its edges) and the
design drawing as the identity reference (IP-Adapter). Measured on SDXL (Animagine) with ControlNet union and IP-Adapter, about
80 s a drawing:
- Denoise 0.75, ControlNet 1.0, plain costume prompt: near copies of the render, nothing added.
- Denoise 0.85, ControlNet 0.8, IP 0.6, the prompt naming each costume piece (v-neck, buttons, ribbed hem and cuffs,
  shoelaces): V-neck, buttons, rib trim and laces came back, and the colours held on front, 3/4 and back.
- Full denoise: the detail came back too, but the colours drifted (the trousers went tan) and the palette gate failed.
- A colour word in the prompt sets the garment's colour over the init and the reference: "orange sneakers" drew pure orange
  (250,130,10) in all 8 drawings, against the design's ochre (195,133,50). Name each colour from the label's measured colour
  and probe 2-3 wordings on one view first ("light brown" landed at Lab dE 7; "ochre" and no colour word at 13-14, one seed
  each, and "light brown" ranged dE 4-17 across seeds, so treat the ranking as rough). Colour
  words also bleed into nearby regions (the profile's skin went brighter orange), so leave out pieces a view cannot show
  (the tie in profile).
- Check each garment's colour, not only the whole-palette gate. Label the render's lit pixels by nearest palette entry
  (Lab dE < 12, eroded 3 px against line drift), take the drawing's median colour there, and fail a garment above dE 25
  (provisional: a dark-brown shoe at 23.5 passes it). Every orange-shoe drawing passed the palette gate and failed this
  check, and it caught black toe caps drawn light (dE 48-51) although the prompt named them. Before excluding a label as
  "not a garment", count its connected components in the design and the render: a small dark label at the feet was the toe
  caps (one blob per toe), not a ground shadow.
- Give a failing view one fix round. Here the side still failed after it (30.7, limit 30): its arm is fused to the body in
  the mesh, and more seeds do not fix geometry.
- Gate each drawing against a BLACK SILHOUETTE of the render, not the coloured render. A guide test that counts pixels darker
  than ~200 as the figure reads a cream garment as outside it, and fails every drawing.
- Put the production head on from the drawing's head box (top and chin rows, centre). An automatic head finder that relies on
  a plain background placed it above the canvas on these drawings. Take the head from the whole composed rest pose above its
  own chin row, found with the rule used on the drawing. The head layer alone lacks hair a rig draws in the body layer (11k px).
- Review the drawn sheet against the undrawn one, blind. On the second character the drawing pass lost:
  - The front passed after a colour-word probe ("dusty blue" 25.9 against "light blue" 31.6).
  - The other views still drew the hoodie lighter (30.8-43), while the undrawn views score 4.9-5.8, so the drift is the
    model's, not the view's.
  - The model's own profile face came out malformed.
  - The reviewer chose the undrawn sheet as the base.

## Gates (checklist)
- Judge whole characters, not crops, with a blind checklist (face, hands, feet, surface, hair, would it pass on TV) and both
  controls in the set: frames from a real show, which must pass, and a known bad render, which must fail. In one audit the
  show frames got 12 of 12 and the renders 0 of 6.
- Judge the drawing you paint from as well, beside the original. Recolouring, a swapped head and a cut-out took three clean
  drawings from 9 of 9 on surface and hair to 0 of 6 on the two copies checked, and the mesh paint inherited all of it.
- [ ] Silhouette IoU >= 0.93 after the fit
- [ ] Height, head, shoulder line (both bands), chest, hips each within 2 % of the drawing. On an arms-out cut-out drawing
      the shoulder band's maximum lands on the hood bulge at the arm pivot. It failed at 2.5 % while the rows on either
      side matched within 0.5 %, so read the band's row profile before tuning the warp to it. On a clay stand-in the
      arm stays joined to the torso about 2 % of the height lower, and the band's maximum lands there (4.4 % wide). That
      is geometry: report it, and don't tune the warp to it.
- [ ] Welded graph has one island per colour region, none on the back only
- [ ] Palette gate passes on all 4 views
- [ ] Outline and inner widths near the drawing's; mottle low
- [ ] Drawn views: garment colour per label within dE 25 of the design (the palette gate alone misses a garment swap)
- [ ] Reviewer notes on proportion measured before acting (a 768 px preview made shoulders look sloped and the hem
      high; measurement showed neither)

## Results and limits
Front within 2 % on height, head, shoulders, chest, hips (worst 1.1 %); palette gate passed on 4 views. Blind
reviewer: first draft NO; after the fix round YES WITH FIXES as a base to redraw over, NO as a finished reference.
- Per-face labels cannot hold rib knit, buttons, laces or fold lines: a drawing pass over the render adds them. With
  measured colour words, the shoe body and tie hold within dE 7-17 on front, 3/4 and side; only the 3/4 holds every
  garment (worst 14). The front and side draw the black toe caps light (dE 48-51); from behind, the shoes draw dark brown
  (dE 28).
- Arms touching the body in the source come out fused and the side reads as a slab: generate from an arms-out drawing.
- A side or back head with no drawn profile stays a placeholder.
- Second character, from an arms-out source (16 Dec): steps 1-6 needed only the fixes above, and the line settings were
  reused without a sweep. Fit IoU was 0.905, under this checklist's 0.93. On the final front the misses split into the
  pasted head against the drawing's hair (35 %: the rig draws some hair in the body layer, which a head-part paste misses),
  arms (30 %: on the warped front render the arms hang 21.5 degrees from vertical against the drawing's 25, and the
  sleeves are 7 % wider; take a rig's rest pose from the bound mesh's own vertices), legs (30 %: stance) and
  torso (4 %). The warp's second pass was within 0.7 % at all
  13 heights. The front was within 1.2 %, except the shoulders at 2.5 % (see Gates). Blind reviewer: YES WITH FIXES as
  a base. Its slim legs and wide shoes were the stance fit above; after the per-leg fit, every leg height is within the
  outline width. Still missing: shoe laces and soles, and the rib hem. The master's thick black hem band is ink and
  votes both ways, so the hem comes out ragged. The profile's white mask and blue jaw went with the per-piece shadow rule
  and the vote on the refitted mesh (white above the chin 6538 to 2 px, hoodie colour 1538 to 0). The composed-pose head
  took the head height to 0.0 % and the front IoU from 0.885 to 0.918.
- Third character (16 Dec), meshed from a clay stand-in of her outline because her drawing built flat (see the mesh
  skill). The first render was turned down: torn waist and hem, black hands, a shoulder shelf, kinked sleeves. All of
  it came from this skill's steps (the turn check, spike row, seam smoothing, 2D despeckle and hand box above), not the
  clay. After the fixes: height, head, chest and hips within 0.3 %, shoulders 4.4 % (armpit fill), front-render IoU
  0.898. The fit IoU was 0.855, under this checklist's 0.93. Blind
  reviewer: YES WITH FIXES as the drawing-pass base and as the rig base. What the clay cannot give remains: bulging knees,
  mitten hands, loose sleeve tubes without cuffs, no belt. Every new rule was opt-in or a no-op on the second character:
  his face labels and vertices stayed identical.

- Wrapping the drawing itself on the mesh as a front-projected texture (18 Dec), instead of one colour per face, brings the
  face, hair lines and laces across: on a blind checklist the front view got 3 of 3 on face, hair and shoes, where the
  per-face paint got 2, 0 and 0. It still got 0 of 3 on "would pass on TV", for stray marks at the waistband. Views at 30 and
  45 degrees got 0 of 9: the front texture stretches into streaks on the side of the head, and the back has nothing to show.
  One front drawing cannot supply those; see the later rounds below for drawn heads and body lines per angle.
  - Bend the texture lookup to the mesh outline (nearest outline point facing the same way, spread inward and fading with
    depth) rather than warping the mesh: outline miss went from 6.2 to 1.1 px, and the warp had torn the hood.
  - Remove the drawing's outer contour ink from the texture first, and draw each view's contour from jumps in the depth pass.
    Freestyle silhouettes also inked small bumps, one of them across the iris; a minimum stroke length broke real contours.
  - Depth-pass contours add a second line wherever the mesh's edge and the drawn edge disagree, such as a hem. Skip a contour
    within a couple of line widths of drawn ink, and on the source view draw the silhouette only.
  - Choose drawing or flat colour per pixel, not per face: the source camera saw the point (depth map), and the current view
    stretches the drawing less than about 4.5 times (view-facing over source-facing). A per-face choice left torn teeth.
- Second round on the same character (19 Dec): the front passed "would pass on TV" with 2 of 3 (show frames 6 of 6, old render
  0 of 3). Two changes did it.
  - Arms: the reviewers failed the arms on the flat arms-out drawing as well as on the render, so the fault was upstream. With
    the arms down the torso hides half of each sleeve; swinging out only the visible strip gives a thin, kinked arm. Draw the
    whole sleeve. Put the flat input in the blind set next to the render to find which step made a fault.
  - Heads: render the head in flat part colours with its contour at 45, 90 and 180 degrees, redraw each with an image model
    (image-to-image at 0.75 denoise, line guidance from the same render, the design's head as reference), and project each back
    from its own angle, nearest angle on top. At 45 degrees face got 2 of 3 and hair 3 of 3. The side view still failed.
  - Match the redrawn colours by the part they cover in the flat render, then output the palette colour. Nearest palette colour
    turned pale hair into skin.
  - Between two drawn angles the drawings clash, so snap the head to a drawn angle rather than blending.
  - Still failing when turned: waist, shoes and hands, which had only the front drawing. The third round fixes these.
- Third round (19 Dec): the body below the neck drawn at 45, 90 and 180 degrees. "Would pass on TV": 2, 3 and 2 of 3 (the second
  round's 45 and 90 degree views 0 of 3 each in the same set, show frames 6 of 6).
  - Define each seam, fold and lace once, as a level line of a field over the model surface: the hem band is "height = h", a cuff
    is "distance down the arm = d", a lace is "distance along the foot = a", each limited to a range of other fields. Get the surface
    point per pixel from the depth pass, divide the field's distance from its level by its screen gradient, and ink an even width.
    Every view then draws the same garment without a second drawing.
  - Cut part colours along the same planes (hem, cuff, trouser bottom) so the colour edge and its line agree.
  - Skip a line where the surface is nearly edge-on or next to a depth jump; there it only thickens the contour.
  - An image model redrawing the body (one try, 0.75 denoise) kept the base's blank hands and shoes. It adds style, not missing parts.
  - Fix a small muddled spot, such as a side eye behind a fringe, with a few hand-placed fills and strokes in that view's frame.
  - Reviewers judging single pictures cannot see that views disagree: the front had laced sneakers and the turned views plain
    boots, and no one could report it. Show all views together in a separate check. Not tested in motion.
- Fourth round (19 Dec): the views made to match. A sheet of all four views got "same person, same clothes, usable as one
  reference" from 2 of 2 valid reviewers; the third round's sheet got 0 of 3 for its shoes. The side view alone then got 0 of 3 on
  "would pass on TV" (a mitten-like hand, scratchy hair lines), so the round did not meet its full rule.
  - Draw a detailed part such as a sneaker as strokes in a 2D chart of the surface (distance along the foot, height). For each
    stroke point take the visible pixel with the nearest chart value, drop points with none, and ink the runs on screen at an even width.
  - Thin closely spaced strokes (laces) as the foot turns toward the camera, or they clog.
  - Put controls in the sheet test: a real show pair in the same clothes, one in other clothes, and your own sheet with one planted
    change. Ask for named differences, not only yes or no.
  - Three reviewers drift: a head with 0.01 % of its pixels changed went from 3 of 3 to 1 of 3 on hair. Repeat one unchanged picture
    in each round to see the drift, and use more reviewers for a view near the bar.
- Fifth round (19 Dec), six reviewers and a bar of 5 of 6: fists 35 % bigger on both the drawing and the mesh, turned heads traced
  as clean strokes, one hair tone. Each view got 3 of 6, so the round missed its bar; the sheet matched (3 of 3), show frames 12 of 12.
  - A byte-identical picture went from 3 of 3 (shown with worse versions) to 0 of 6 (shown with a better one). Treat "would pass on
    TV" as relative to the set: keep real show frames and one repeat in every set, and do not compare scores between sets.
  - Trace an image model's head instead of filtering it: use its drawing as the guide, clear its ink with flat fills, and lay tapered
    strokes over them. Filtering left nibs, dashes and pale slivers that reviewers called scratchy.
  - Set each flat colour to the median of the drawing's own pixels. The k-means centre came out greyer, so turned views did not match.
  - In a view taken from a drawing's own angle, use that drawing everywhere. The stretch test rejects flipped faces and leaves specks.
  - Reviewers called the arms-out render stiff, like a model sheet. The pose was not the cause: the flat drawing in the same pose
    later got 6 of 6 (last round below).
- Sixth round (19 Dec), same six-reviewer bar: the model rigged, posed (standing, talking, walking) and placed on a painted street
  with one flat shadow tone. The drawn lines held in every pose, but the shots got 2, 1 and 0 of 6. The unchanged repeat got 3 of 6
  again, show frames 12 of 12.
  - To pose without smearing, store the rest position per vertex and the rest normal per face, then use those two in place of the
    live position and normal for the projection, the depth check and the stretch check. Shoot the source depth maps at rest.
  - Clean the crumbs left where two drawings meet with a small-component filter, but only below the chin and never by spreading
    ink: on the face it removed pupils and the mouth, and between laces it filled the gaps.
  - Keep a shadow tone off the eye white. Under a fringe it turned the eye grey and reviewers called the face muddy.
  - A flat figure with bold outlines on a painterly plate reads as pasted on (3 of 6 reviewers said so). Not yet tried: an inked, flat plate.
  - Pose, shadow and plate were changed together, so the cost of each is unknown. Compare variants side by side in one set.
- Seventh to tenth rounds (19 Dec), six reviewers each, on a plain background. The same standing pose with mesh fists got 3 of 6,
  with drawn open hands 2 of 6, though fists had been the complaint named most. Test the named fault cheaply in 2D before building it into every frame.
  - Calibrate the bar: a real show character cut out of a frame and placed, standing still, on the same background got 6 of 6, so still
    pictures are judged fairly. All six reviewers recognised the show, which may have helped it.
  - Six reviewers repeat well: one picture got 3 and 3, another 3, 3, 3 and 4 over four sets. Three reviewers did not.
  - When the parts pass and the whole does not, put the source drawing itself (same view, same pose) in the same blind set before you
    touch the design. Measured: the flat drawing 5 and 6 of 6, with its arms out 6 of 6; the 3D render of that same front view 2 and
    4 of 6 arms out, 3 of 6 arms down. The 3D step was the loss, not the design or the pose.
  - A line count misled us. The character has about 80 inner lines and the show character 14, yet a redraw with 31 got 3 of 6, below
    the busier original. One quick redraw only: it shows the count is not a cause to act on, not that simpler never helps.
  - What the 3D step cost on the front view, seen by eye: hair tips blunted to the mesh silhouette, an even-width contour in place of the
    tapered pen line, boxy flat-soled shoes with thin broken laces, thin fist lines, small colour smudges.
  - Render the test picture again with the current code first: an older pose file here predated a contour fix and had no arm lines.
  - Draw a contour where the rest position jumps between neighbouring pixels. A depth threshold loses an arm that lies against the body.
  - To swap in drawn hands, fold the mesh hand into the cuff's opening and render: the cloth behind it comes out whole, and the opening's
    screen position says where the drawn hand goes. Draw it finger by finger, each covering its neighbour's line.
- Eleventh round (20 Dec), six reviewers: the 3D front passed standing (6 of 6) and in a walking frame (6 of 6), level with the flat
  drawing (6 of 6). Turned 45 degrees it got 2 of 6. The same front without cards got 5 of 6 in this set and 3 of 6 in the one before,
  so the votes show that it passes, not that the cards caused it. Reviewers marked no part faulty on the new front and four on the old.
  - Find the stage before fixing the part. Lay each stage's output over the drawing with the exact camera maths (both are orthographic,
    so no image matching) and count ink lost and added per body part. Here the 2D texture step lost no inner line. The mesh outline did the
    damage: 11 px off at the hair, 8 to 11 at the fists, 7 at the shoes.
  - Give each drawing its own outline: a card. Build a grid over the drawing (4 px cells), cut by the drawing's alpha, with depth from
    the mesh's depth map at that angle, and show it in place of the mesh within 25 degrees of the drawn angle.
  - Move the card with the rig without weights: each grid point follows the weighted rigid fit (Kabsch) of its 40 nearest mesh points.
  - Limit the card's slope to about 45 degrees. Hair tips sit where the mesh falls away, and a steep card folds over itself on a small turn.
  - Show the card or the mesh for a body part, never both: switch when the part has turned 75 degrees from the drawn direction, with
    5 degrees of overlap (40 was too early, see the next round). With both visible the mesh showed behind the hair as black lumps.
  - At the drawn angle and rest pose the card is the drawing, so a score there proves nothing. Judge posed or turned frames.
- Twelfth round (20 Dec), the walk in motion, front view. Six reviewers compared each body part across sheets of eight consecutive frames:
  every part steady 6 of 6 (shoes 5 of 6 on one half), would pass on TV 6 of 6. With the switch at 40 degrees, shoes and fists changed for
  6 of 6 and TV was 0 of 6. A show character in motion and the flat drawing rocked 3 degrees were steady 6 of 6.
  - One still from a clip proves nothing. The walking still that passed the round before was one of 2 good frames in 16. Measure the whole
    cycle: for each body part and frame, the share of its pixels that come from the drawing, and the card's projected area against the rest
    pose. A share going 100, 40, 0, 100 pops; an area near 0 is a drawing turned edge-on, which leaves a hole.
  - Read that table before choosing a cure. One clean handover per step means hysteresis has nothing to damp, and a crossfade only
    blends in the bad mesh part.
  - Move fists and shoes as one stiff piece on the wrist or ankle, as a cut-out rig does: take the part's rigid fit, keep its turn in the
    picture plane, and hold its tilt away from the drawn direction to 35 degrees. A walking foot rolls past 90.
  - Keep the legs apart when picking neighbours (a fourth coordinate, left or right, that grows below the crotch). Inseam points that
    followed both legs tore the trouser line.
  - Fill small closed blank pockets in the cut-out with the colour beside them: the model had left background showing inside a collar.
  - Ask reviewers what the character is doing. Five of six read half of this walk as standing or swaying: the tilt limit took 35 to 42 per
    cent of the visible foot lift. Open: a toe-down shoe drawing for the lifted foot.
  - Open: forearms raised towards the camera are half card, half mesh in every frame, and need a bent-arm drawing.
- Thirteenth round (20 Dec), 45 degrees as cut-out pieces. Standing: 5 of 6 would pass on TV; the view it replaced, shown again unchanged,
  got 2 of 6 in both rounds. The walk at 45 was called walking by 6 of 6 on both halves (front view, second half: 2 of 6), but was not
  steady: trousers 4 of 6 on each half, shoes 5 and 3 of 6, TV 4 and 3 of 6.
  - Stray flecks on a posed sleeve were creases drawn in the arms-out rest view, cut off where the body hid the sleeve. Lines that exist in
    one view only to where something hid them break as soon as the pose changes. Draw the hidden part too.
  - The rest view of a turned figure is clean, so use it as the drawing. Cut it into pieces that overlap where they join (far arm, shoes, far
    leg, body with head, near leg, near arm), continue each fill under its neighbour, and give each piece its complete outline.
  - Let each piece take its depth from, and follow, only its own part of the mesh. One card over both legs spans the gap like a web.
  - Add no computed contour over such pieces: every edge already has its line, and a depth-jump contour draws a dashed seam at the shoulder.
  - Continue the colour past the cut edge of each texture. Otherwise cubic lookup blends in the empty colour and leaves a hairline at joins.
  - Do not redraw a shoe per angle first: a foot pointing straight ahead, seen from 45 degrees, looks like the front view's foot that is
    splayed outward. The front drawing's shoe, narrowed 4 per cent on the near foot, replaced shoes built as strokes over the model.
  - The share-of-drawn-pixels table read 100 per cent in all 16 frames, yet reviewers named a knee folded into a lump with no bottom line, and
    two shoes stacked into a doubled outline as the feet pass. The table catches a part that switches source, not a bad fold or a tangle.
- Fourteenth round (20 Dec), the knee and the crossing feet at 45 degrees. No pass to report: the motion set broke its own validity rule
  (two of six saw the hair change on a rocked flat drawing, where nothing is redrawn). As directions only: trousers steady 6 and 5 of 6 (4 and
  4 before), shoes 5 and 4 (5 and 3), TV 5 and 4 (4 and 3). Standing at 45 got 4 of 6, and so did the byte-identical picture that got 5 of 6
  in the thirteenth round. Read a single 5 of 6 as "at the bar", and repeat the passing picture in the next set.
  - A bent knee folds a flat leg over itself, and the fold has no line. Cutting the leg at the knee was not needed: ink only those stretches
    of the leg's edge that have no dark line within 3 px, set 3 px inside the edge, where the drawn lines sit. Limit it to the trouser legs.
  - Two feet wearing one drawing stack into a doubled outline as they pass. First measure where each foot points: on this model the far foot
    was 82 degrees from the camera axis (side-on) and the near one 8 (toe-on). The far foot needed a side-view shoe, drawn as about 20 strokes in
    the front shoe's design. A toe-down shoe chosen by foot pitch would not have shown in the stacked frames, where the pitch was under 25.
  - If a drawn shoe points another way than the model's foot, turn the foot's rotation by the same angle before applying it (R' = Y R Y^T).
    Otherwise the heel lift happens along the view direction and the drawing does not show it.
  - Make the top of a shoe's cuff an arc. A square corner pokes out behind the trouser hem when the foot tilts.
  - Crossing shoes still tangled where their laces meet. Hiding the far shoe makes the figure one-legged. See the next round.
- Fifteenth round (20 Dec), the 45 degree pieces drawn as richly as the front. The walk passed for the first time, in a valid set: TV 5 and 6
  of 6, shoes steady 5 and 6, trousers 5 and 5, all other parts 6, walking 6 of 6 on both halves. Standing got 4, then 5 of 6.
  - The turned view had lost what the design has: the hood's edge and roll, garment folds, hair strands, hair tips. Draw them on the pieces as
    strokes, over the rest render. Hair strands need a tapered stroke, thin at the crown and full width where they meet the fringe's edge.
  - Redraw a tangled shoe as clean strokes that keep its size and toe direction, and shade the far one slightly. Factors of about .87 on white
    read as shadow; .80 with a blue cast read as a lilac shoe. A tone on the far trouser leg leaves a seam where the leg meets the body piece.
  - To draw a shape for a posed picture, draw on that picture and move the points back to the rest drawing with the card's own grid points
    (their rest and posed positions): a straight fit plus the mean residual of the 60 nearest. It lands within a few pixels.
  - Reviewers called the arms stiff tubes. Fuller sleeves, about a quarter wider at the forearm, were then called swollen and scored 4 against 5
    for the version before, shown in the same set. They were taken out. A complaint names the place, not the size of the fix.
  - The yes/no TV vote is too rough for small changes: one byte-identical picture got 5, 4 and 6 of 6 in three rounds. On motion sheets it also
    scores how much the figure moves (a rocked flat drawing, known good, got 4 of 6). Rest a motion pass on the steady count of each part.
  - Two of six reviewers answered after one sheet of six. Check every reply for all its lines, and ask the same reviewer to go on.
- Sixteenth round (20 Dec), hems of cut-out legs and a ruler for small changes.
  - A leg cut from the rest render carried a white sliver of the shoe along its lower edge and no hem line. At rest it looked finished; no reviewer
    named it in three rounds. Give each leg its own closed outline, fill and hem stroke, and assert that no light pixel is left near the cut.
  - Add the small depth offset that stacks the pieces after the pose is applied, in camera space. Added before it, the offset turns with the limb:
    on a shin tilted away it pushed the sock about 50 px up, out of the trouser leg.
  - Turn a cut-out shoe about the middle of its cuff, not the ankle joint (.03 in front of it here), and let the sock above the ankle follow the trouser.
    Trouser pieces must not follow foot points, or the hem tears when the foot pitches.
  - A hem seen on a leg that tips away is squashed to a hairline. Ink it again where trouser colour and a light part lie within 3 px of each other.
  - Side by side beats yes or no. Two pictures in one image, LEFT, RIGHT or SAME plus the difference named, mirrored for half of six reviewers. On known
    pairs it gave 6:0 (old model against new), 6:0 (clean against lines shaken by 2 px) and 6 of 6 SAME (one picture twice). A redraw of hood,
    folds and hair won 6:0 where the yes/no vote had said 4 and 4. Keep those three control pairs in every set, and ask again when letter and reason disagree.
  - Its limit: a fix of a few pixels at the feet got 13 SAME of 18 on a 1000 px figure (5 for the new one, none for the old). Show such a change as a crop.
- Seventeenth round (20 Dec), a side view as a cut-out puppet.
  - In a side view the rest pose hides the far arm and far leg, and the near arm lies on the torso. Draw every piece below the chin as strokes and
    put the same drawing on the far limb's points: at rest it sits exactly behind the near one.
  - One drawing of a straight arm creases where the elbow bends: the card folds on the inside and the outline is lost. Split the arm into upper arm,
    forearm and fist. The upper arm ends in an outlined round end past the elbow; the forearm starts with a round cap of fill only and lies in front.
  - Let each piece follow only the mesh points of its own bone, 3 cm clear of the joint, or its round end wobbles with the skinned elbow. Take its
    depth from the whole limb all the same: with depth from its own points the two pieces sat 30 px apart at the elbow once the arm turned.
  - Keep the fist as its own stiff piece behind the cuff and never let it tilt out of the picture plane: a fist is a ball, its drawing must not go
    edge-on. Do not let the forearm swing with the hand, or the cuff tears.
  - Run the legs up under the top garment with a round end and put an outlined hips shape between them. Legs laid over the body left a square corner
    at the hip whenever the body leaned.
  - A card that lies on the surface is as deep at its silhouette edge as the middle of the body, so two near layers cross there (a leg top showed
    over the hem band). In a side view spread the pieces in depth until none can cross. This is right only from the drawn angle itself.
  - Result: six reviewers preferred the pieces to a drawn head on the 3D body 6:0 in four pairs (standing, two walk frames, arms out), with the
    three control pairs right. A check that names parts by position must use the piece's place on the body, not the depth its layer was pushed to.
- Eighteenth round (20 Dec), the same pieces as a flat 2D puppet, with the 3D clip used only for joint positions.
  - Once a view is all drawn pieces, the mesh is no longer needed to show them. Fit a rigid motion to each bone's own mesh points per clip frame (points
    well clear of the joints), take a joint as the mean of what the bones meeting there say, project the joints to the picture, and move each piece in
    2D: turn about its root joint, stretch along the bone so it still ends at the next joint. Fists, shoes and heads are never stretched.
  - Cost here: 2.5 s a frame in numpy and OpenCV against minutes per clip through Blender, and no dependence on the exact camera angle.
  - Bending one drawing smoothly between two bones (a blend of the two motions) folds over itself at a sharp joint: a knee at 90 degrees came out
    speckled and torn. Cut the piece straight across at the joint instead; give the upper half a round, outlined end as wide as the piece there and
    let the lower half turn about that disc's centre, in front. Keep the smooth bend for small angles only, and even a neck tore the hood's far edge.
  - A leg cut at a hem shows its square top as soon as it swings. Round the top about the hip, hide the leg past a line that rides on the torso bone
    along the hem, and ink any trouser edge the swing can uncover.
  - Report every piece whose bone gets much shorter in the picture than at rest (below .6 here): a flat drawing cannot turn towards the camera, that
    pose needs a drawing of its own.
  - Tested blind against the pieces on the mesh, same poses, six reviewers: raised arms at 45 degrees 6:0 for the puppet (a fist torn on the mesh was
    whole), two walk frames undecided, two pairs lost 0:6. Named faults: a cord hidden by an arm drawn over the body, a doubled line where an inked
    clip edge ran beside the hem outline, a round knee end as wide as a baggy thigh. Write the switch rule before the vote; here the puppet had to
    lose no pair, so it was not adopted that day.
  - Retest after four fixes, same pairs, new reviewers. What worked: the head as its own stiff piece over the body, the body running on 30 px under
    it (no smooth neck bend at all); the cord as a last piece over the arms; the knee pivot half way towards the front edge with a round end shrunk
    to fit, so the knee folds at the back; the clip edge inked only where nothing is drawn under it yet. The side talking pose went from 0:6 to 5:1.
  - What did not: both walk frames at 45 degrees still lost 1:5, at the waist beside the hem and at the far shoulder. Those pieces had been cut tight
    out of a render for the mesh; the side view's pieces had been drawn to overlap (legs up under the top, a hips shape, round arm ends). A flat
    puppet needs pieces drawn to overlap. Clip lines and automatic round ends do not make up for pieces cut edge to edge.

## Verify
Overlay the front render on the drawing matte (IoU, band widths), view all four angles at full size, and run the score
table on a fresh sweep: the chosen setting must beat its neighbours.
