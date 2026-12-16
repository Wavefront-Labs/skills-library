---
id: creative-arts.animation.comfyui.on-model-drawing-from-3d-guides
name: on-model-drawing-from-3d-guides
category: creative-arts
field: animation
product: comfyui
tags: [comfyui, animatediff, controlnet, controlnet-union, ip-adapter, sdxl, animagine, consistency, character-consistency, 3d-guide, frame-by-frame, head-swap, quality-gate, amd, directml, keys-on-rig, part-labels, in-betweens, props, inpainting, masked-img2img]
level: advanced
status: draft
description: "Draw a 2D character from 3D motion on SDXL: lineart ControlNet guide, IP-Adapter identity, cel head swap, a drift gate, and in-betweens that move a gated key's parts with the 3D bones."
sources: [https://huggingface.co/xinsir/controlnet-union-sdxl-1.0, https://github.com/cubiq/ComfyUI_IPAdapter_plus, https://github.com/Kosinkadink/ComfyUI-AnimateDiff-Evolved, https://huggingface.co/guoyww/animatediff]
licence: Apache-2.0
version: 12
updated: 2026-12-17
aliases: []
---

# On-model drawing from 3D guides

**Goal:** frame-by-frame anime drawings whose motion comes from a 3D pass (correct walk, contact and hands)
and whose look stays on the character's model sheet. Generation on its own draws a different character
every frame. This skill is the set of constraints and the gate that make it usable.

## Stack (local, AMD on Windows via DirectML)

- Animagine XL 4.0 checkpoint.
- `xinsir/controlnet-union-sdxl-1.0` promax: one file covering openpose, depth and lineart modes, selected
  with the `SetUnionControlNetType` node.
- IP-Adapter plus SDXL with the ViT-H image encoder, via `ComfyUI_IPAdapter_plus`. Restart ComfyUI after
  installing the node.
- About 75 to 100 s per 832×1216 drawing on an RX 6900 XT.

## Guide from the 3D pass

Render the rigged character with a transparent film, a toon shader and outlines. Crop **all frames of a shot
with one union box**: a per-frame crop makes the figure jump. Then turn it into Canny edges, white on black,
for the union model's lineart mode.

## Settings that held (and the ones that didn't)

| Setting | Defaults | Held |
|---|---|---|
| ControlNet strength / end | 0.8 / 0.8 | **1.0 / 1.0** |
| IP-Adapter weight / type | 0.8 linear | **0.6, "style transfer precise"** |
| Prompt | character tags | + **"solo"**, "bold black outlines, thick lineart, flat colors" |
| Seed | — | fixed per shot |

With the defaults, the pose followed the guide, but the hair and face changed every frame, and the reference
image put **extra heads** in empty parts of the frame. The settings above produced one clean figure with a
steady outfit, but a generic face.

## Faces: don't generate them

Keep the generated body and replace the head with the character's existing cel head (the system that already
holds the face, expressions, mouths and blinks). Size it by the **design's head-to-figure ratio** measured on
the master. Find the neck as the narrowest row in the 8 to 22 % band of the figure, put the chin there and let
the head grow upward. Paint out the generated head first, so no stray hair pokes out. The face then came out
identical across frames.

## Body build drift

The 3D base body was slimmer than the stocky design, and the drawings followed the guide. Widening the guide
horizontally by 1.25× before drawing, with "stocky, heavyset" in the prompt, moved the build ratio from 0.65
to between 0.79 and 0.87 of the master's.

## Consistency gate (run on every drawing)

Score against the master:

- **palette:** the drawing's 8 dominant figure colours against the master's, matched both ways and weighted by
  share. Pass at 30 or below. Find the 8 colours with k-means++ and 5 restarts on about 20k sampled figure pixels
  (OpenCV `cv2.kmeans`, fixed RNG seed). A single random-init k-means swung by up to 2.4 (standard deviation) on the
  same drawing with 0.1 % of its pixels dropped, so drawings near the cap passed or failed on noise, and
  frame-to-frame drift between identical colour sets read 14 to 19. With the steadier estimator the spread fell to
  0.5 or less. Re-measured: on-model drawings 19 to 29, drifted ones 32 to 54, so the cap of 30 held. When you change
  the estimator, re-run the gate on every set it judged before and check that no known-bad drawing now passes.
- **outside_guide:** the share of the drawing's figure outside the dilated 3D guide silhouette. Frames with
  extra heads scored 0.34 to 0.37; clean frames 0 to 0.13. Pass at 0.08 or below. Measure it on the body
  **before** the head swap, because the design head is bigger than the 3D head.
- **stocky:** figure area divided by height squared, relative to the master. Pass between 0.7 and 1.3.
- **figures:** exactly one large blob. Attached extra heads don't count as separate blobs, which is why the
  guide-silhouette check is needed.

Regenerate failed drawings with a new seed, or fix the guide.

A held prop in colours the master doesn't have lifts the whole-figure palette. A kraft paper bag with celery took the
same body from 25.8 to 32.5. Masking the prop out doesn't give the old scale back: removing about a third of the figure
re-clusters the rest and lifts every score (the same old key went from 25.8 to 32.9 with its box masked). Masked scores
need their own cap. Measured on every walk set: on-model bodies scored 21 to 37, drifted ones 45.9 and 53.2, and the
noise was about 0.4 (standard deviation) under 1 % pixel dropout. A cap of 40 is **provisional** and **coarse only**. A
drift test recoloured one garment of a gated key at a time (grey, navy or olive trousers, a blue shirt, lighter skin, black
shoes, a teal panel on the bag): every change except navy trousers passed, at 23.8 to 38.0, and olive trousers scored
below the untouched key. A gate that compares overall colours with the master cannot catch a garment swap at any cap.
Compare keys with each other instead (see "Second key per step").

## Full scene test: five beats, 15 drawings (verified 10 Nov 2026)

Every beat of a 2-character grocery-drop scene was drawn from its 3D guide and put through the gate, then reviewed
independently against the scene rubric. What held and what did not:

- **Per-frame generation flickers even with the head swapped in.** The face and pose hold across a 6-frame walk; the
  costume details (badge, tie, cuffs, shoes), the held bag's colour and the trouser shading redraw every frame, so it
  reads as six drawings of one man. IP-Adapter at 0.6 plus a prompt is not a character lock. Next thing to test: fixed
  seed per shot, img2img from the previous drawing at low denoise, and compositing onto the real background plate
  instead of the generated backdrop (the reviewer's single biggest lever; not yet verified).
- **A pair reference blends the two people.** Drawing a two-shot from one reference image holding both masters put the
  old man's cardigan on the woman and her hair turned white. Draw each character on their own guide and reference, then
  composite; never a shared reference.
- **Cropped frames (legs and falling props only) draw well** and follow the guide; the gate had to change for them, see
  below. Hands were illegible in every set at 1344x768: hands need their own pass or a close-up guide.
- **A painted plate from the 3D layout works for a prop beat:** lineart ControlNet at 1.0 from the layout render, no
  character reference (IP weight 0), scenery prompt; the 3D prop frames (orange, rendered with the grate as holdout) are
  alpha-composited over it. Occlusion by the bars needs a motion strip to judge; stills do not show it.
- **One job at a time, foreground:** 6 drawings took 19 m 43 s with up to three gate retries each (about 2 min per
  drawing); 1 drawing 3 m 52 s; 2 cropped drawings 10 m 37 s; a 3-frame two-shot 15 m 53 s. Free system RAM stayed
  between 2.5 and 6.4 GB with ComfyUI on `--highvram --cache-lru 2`, and nothing was killed.

## Two-shots: one character per pass (verified 10 Nov 2026)
The blended pair from a shared reference is fixed by splitting the shot in the 3D layer: render the motion frames twice with
the other rig hidden (`hide_render` on the armature, its children and every mesh whose armature modifier targets it), build
each character's guide set from its own renders (the per-set union crop keeps that character's framing stable), draw each
with its own master as the IP-Adapter image and a solo prompt, then composite both cut-outs on the plate at the 3D
positions. On the crouch beat both came back on model (cardigan and brown trousers on him, brown bob and cream top on
her) where the shared reference had swapped them. Each still drifts alone (a skirt became trousers; a deep crouch hid the
face), and hands stay blobs. Gate note: a kneeling or crouching figure cannot be scored for build against a standing
master (`GATE_BUILD=0`), and a prop in frame (the can) counts as a second figure, so allow it.

## Hands: a hi-res pass cannot add fingers the guide does not have (verified 10 Nov 2026)
Hands were illegible in every 1344x768 / 1216x832 drawing. The obvious fix, crop the hand region from guide and drawing,
upscale to 1024, redraw with lineart ControlNet from the guide crop and img2img (denoise 0.55) from the drawing crop, then
paste back feathered, changed almost nothing: the motion-layer rig's hand is a fingerless mitten, so the guide offers no
finger lines and the model paints a smooth club. Two practical notes: take the crop position from the guide for both
images (the drawing may contain a stray second prop that fools a colour search), and centre the crop on the wrist, not on
the prop the hand reaches for, or most of the crop is empty background at the frame edge. Hands need either finger
geometry in the 3D layer (a hand mesh with bones) or drawn hand cels placed over the wrist, as the body-part program does.

## Gate rules per set type (verified 10 Nov 2026)
The whole-figure gate (one figure, palette <= 30, build 0.7-1.3, outside-guide <= 0.08) is wrong for two kinds of set:
- **Partial frames** (a low camera on legs and props): figure count and build are meaningless, and the props add colours
  the master never had, so the palette cap must be 1.6x (30 -> 48). With that, a good legs frame passed at palette 45;
  a bad one still failed on outside-guide 0.28 (an extra figure).
- **Two-shots:** the pass condition is figures == 2, build is skipped (it is per pair), palette is scored against a
  two-person reference. The blended-identity frames then fail honestly on palette (36-54).
Pass the set type to the gate (environment `GATE_PARTIAL=1`, `GATE_FIGURES=2`) rather than loosening the default.

## Character lock by img2img does not work for moving poses (verified 10 Nov 2026)
The flicker fix everyone reaches for first, feeding an earlier drawing in as the img2img latent with the same seed, was tested
four ways on a 6-frame walk (ControlNet lineart 1.0, IP-Adapter 0.85, seed fixed). Consecutive-frame palette distance and
aligned silhouette IoU (baseline 24.7 / 0.81, retried frames had new seeds; palette numbers in this section come from the
old single-init estimator, so compare them only with each other):
- **IP-Adapter 0.85 + fixed seed, no init:** 22.0 / 0.72. No change; the adapter is not a lock.
- **Chain, init = previous drawing, denoise 0.6:** 21.6 / 0.82. The costume, bag and boots stayed identical for four
  frames (nothing else achieved that), then the errors compounded: by frame five the backdrop was noise and a ghost head
  appeared. Outside-guide rose 0.07 -> 0.60 along the chain.
- **Anchor, init = frame 1, denoise 0.65:** 16.1 / 0.98, the best numbers, and useless: the drawings kept frame 1's
  pose and ignored the guide (outside-guide 0.58 by the last frame).
- **Anchor, denoise 0.85:** 19.5 / 0.77. Pose follows the guide again but the anchor's silhouette ghosts through as a
  translucent second figure.
- **IP-Adapter with two images (master + previous drawing, `ImageBatch`, concat embeds), weight 0.85:** 22.1 / 0.77. The
  costume held for four frames, then the adapter started inventing (a tail, a stack of boxes). No lock either.
So the img2img latent carries pose as strongly as colour: low denoise freezes the pose, high denoise ghosts it. Use it
only between frames whose pose barely changes (holds, dialogue) or for colour-only passes. For moving shots the
consistency has to come from drawing fewer keys and moving them on a rig (see the hybrid section below); a temporal
model on SDXL did not supply it in a half-size test (see the AnimateDiff section). Five variants, about 55 min of GPU, settled this; do not spend more on single-frame tricks. Two mechanics that bit: a VAEEncode of an 832x1216 init ran out of VRAM every second frame on a 16 GB card under
DirectML (use VAEEncodeTiled, 512/64), and ComfyUI's LoadImage caches by filename, so give each init file a unique name.
Graph node ids must not collide with the existing decode/save nodes when adding the init branch.

## Hybrid: draw one key, move its parts with the 3D bones (verified 14 Dec 2026)
Draw only the key poses through the gate, and make the in-betweens by cutting each key into body parts and moving each part
with its 3D bone. Costume and props cannot flicker inside a key span, because every in-between reuses the key's pixels.
1. **Export from the 3D pass**, per frame: each bone's head and tail projected to the camera (pixels plus depth), and a
   part-label render. For the labels, give every polygon an emission colour for the body part of its dominant vertex group
   (props are their own part), then turn off anti-aliasing, pixel filter, outlines and colour management (one sample,
   Standard view transform). Decode each pixel by nearest colour.
2. **Map bones and labels through exactly the guide's crop** (union box, any stretch, fit to the drawing size). Prove it:
   rebuild one guide from the render and require a pixel match, and require at least 95 % of joint points to land inside
   the key drawing's figure. A label render made at a different resolution from the guide render is the usual trap.
   Here a 2x scale difference shifted boxes by up to 450 px until it was applied.
3. **Part map on the key:** give each figure pixel the nearest 3D label, then snap the cuts to the drawing's own regions.
   - Quantise the key (median cut, 24 colours, no dither).
   - Mark ink with a black-hat filter (15 px ellipse, threshold 40), and leave it out of the regions.
   - Take the connected components of each colour. A region whose top part holds at least 60 % of it becomes that part.
     A part holding less than 20 % of a shared region is dropped from it.
   - Ink, specks under 60 px and dropped pixels take the part of the nearest remaining region.
   - Without this step, the 3D silhouette slices the drawing. The drawn box's edge travelled with the torso, and a
     hand-shaped chunk of box moved with the hand bone, leaving a notch.
4. **Move each part** with a two-point similarity transform from its bone segment (key frame to target frame).
   - Clamp the scale to 0.85-1.15, so foreshortening does not shrink drawn parts.
   - Dilate the mask 4 px inside the figure.
   - Paint far to near by bone depth, taking each part from the key that shows the most of it.
   - Hands on a held prop take the prop's transform, or the hand and the thing it grips drift apart.
   - Move a held prop with two projected points on the prop itself, not with the hand bone. Seen end-on, the hand bone
     was 6 px long on screen and its angle swung 35 degrees over half a step while the bag turned 5.5, so the bag
     tilted and slid off the hands.
5. **Fill and finish:**
   - Paint on the key's paper colour. On white, white props read as background.
   - Inpaint only the seams the warp opens: pixels with coverage under 0.5, inside a morphological closing of the
     coverage, and inside the target's 3D silhouette. Fill holes in the key's figure mask first, or light fills such as
     a white shirt get smeared into blobs.
   - Swap in the cel head on every frame as usual.

**Correction (14 Dec 2026):** the first results here (palette flicker 0.7 against 18.2, overlap 0.96-0.98, seams
95-146 px) were measured on a 3D walk that was frozen. An NLA hold strip had replaced the walk, so the guide was one pose
sliding sideways, and the hybrid only had to follow a translation. Before trusting any motion number, print one joint
angle over the frames and check that it changes (see `blender.3d-motion-layer-for-2d-drawing-guides`).

Results on the real walk: 6 frames on twos, one key at passing (34), in-betweens up to two frames before contact.
- All five in-betweens pass the gate (body-only 34.1-35.3).
- IoU of each drawn figure with its own guide falls from 0.88 to 0.80. On the same measure the frozen walk scored
  0.90-0.92, and the unmoved key falls from 0.75 to 0.39. The parts follow the step, but not all of it.
- Seam fill is 2,100-4,800 px per frame (about 450 on the frozen walk). Histogram colour flicker is 2.6 %.
- Independent review: it really steps, with bob and lean, and stays on model. The **far leg shreds** in the last three
  frames. It was hidden behind the near leg in the passing key, so there are no drawn pixels to move.

So one key per step is not enough. Key the poses where each limb shows (the contacts as well as the passing position),
and take every part from the key that shows the most of it. The key's own mistakes still carry into every in-between.

Composite review strips at one scale and offset for the whole set (every frame shares the union crop). A per-frame
fit to the figure's bounding box hid the bob and the travel, and once the legs stepped it pumped the figure's size.

Keys in one shot must agree with each other, gated against the hero key and not only the master: two keys with different
bag colours popped at the switch. Diagnose seams with an owner map first (which part painted each pixel, holes marked), not
by feathering edges. Here the notch came from masks built from the raw 3D labels instead of the snapped part map.

## Props: model the real object, then redraw only the prop (verified 14 Dec 2026)

Lineart ControlNet at strength 1.0 traces the guide, so a prop is only as good as its 3D stand-in. Two stacked cuboids
were drawn as cardboard boxes whatever the prompt said. Fix the guide first:

1. **Model the object's tells.** For a paper grocery bag that means kraft brown, a jagged cut mouth (zigzag silhouette,
   teeth about 3.5 cm), a slight flare, a gusset fold on the narrow sides and a fold near the bottom, with the folds
   marked as Freestyle edges. Add what shows above the rim (celery, bread), because a camera below the rim can't see
   into the bag. Blender's Base Color is **linear**: kraft entered as 0.62/0.43/0.22 rendered cream and still read as a
   box, while 0.32/0.15/0.05 reads as kraft.
2. **Keep a prop word out of the figure prompt.** Redrawing the whole figure with "a baguette" in it failed 3/3: a loaf
   grew across the frame (13 % outside the guide), and one seed drew two figures.
3. **Prop pass on the gated key.** Run a masked img2img (`SetLatentNoiseMask` on the encoded key) over only the prop and
   the hands on it:
   - The mask is where the new guide differs from the guide the key was drawn on, plus the hand labels, dilated about
     10 px.
   - Use a prop-only prompt and IP-Adapter weight 0, because the character reference pulls the prop toward the costume
     colours.
   - Take lineart from the new guide.
   - Paste the result back through the feathered mask, so the body stays the gated key's own pixels.
   - Render both guides on the **same crop** (a prop poking out of the old crop shifts the framing).
4. **Pre-paint flat colour.** Fill the prop's init with one flat lit colour (the median of the guide's bright prop
   pixels), and give groceries and hands the guide's colours. A toon-shadow pre-paint survived denoise 0.75 as a black
   band. At denoise 0.9 the colour wandered: cream bags, and green from "celery" bled onto the bag.

Result on the walk (one key, seed 18, denoise 0.75; with the shadow pre-paint, seed 7 also drew a black glove for a hand). Body score 31.9 to 34.3 on the masked gate, whole figure
32.5. The in-betweens moved from it overlapped their guides by 0.96 to 0.98, and colour flicker was 2.4 % against 2.1 %
for the box version (both on the frozen walk; see the correction above). An independent review judged it better: paper bags with produce, steady, and the same character.

Measure colour flicker with a histogram, not the palette. On many close browns (bags, trousers, skin), even k-means++
flipped between splits: one frame against itself with 1 % of pixels dropped scored anywhere from 1.0 to 12.6. The share
of figure pixels changing bin on a 16-level RGB histogram is stable (noise 0.1). On that measure, per-frame drawing
scored 54.7 %. Use it for in-between flicker only: two on-model drawings of the same key with the same tan bag scored 84,
so it cannot say whether two keys agree.

## Second key per step (verified 14 Dec 2026)

One key cannot make a step. In a passing pose the far leg is hidden behind the near leg, so there are no drawn pixels to
move and it shreds in the frames where it swings forward. Draw a second key where that leg shows (here 10 frames later, two
frames before contact) and take each part from the key that shows it.

1. **Draw several candidates.** Use the figure prompt with no prop words, keep every seed, and redraw the prop on each with
   the masked prop pass. For a key drawn on its own guide there is no old guide to diff, so take the prop region from the 3D
   label pass (the prop and bag labels, dilated a few pixels). On a wide stride the guide itself fails the build check
   (area over height squared 1.37 against the master, 1.14 in the passing pose), so switch the build check off there and let
   the outside-the-guide check guard the silhouette.
2. **Compare each candidate with the hero key, not the master.** The prop's median Lab colour against the hero key's is a
   hard limit: on-model redraws of the bag were 4.3 to 8.9 apart, drifted bags (cream, green, yellow, pale) 15.9 to 31.7, so
   the limit is 12. Body-part colour distances (per-channel Wasserstein over Lab quantiles, per part) only rank the
   candidates: fresh on-model drawings of one pose scored 5 to 36 per part, overlapping one-garment recolours (9 to 24), so
   no threshold separates them.
3. **Check by eye, cropped to the parts the second key supplies.** A part comes from the nearest key unless the other key
   shows 1.3 times more of it, so the second key supplies the torso and feet near its own frame as well as the far leg.
   Of five seeds, three passed the prop check; by eye one drew the cardigan as a vest and one had patterned boots.

Result on the real walk (frames 34 to 44): every frame passed the gate, and the drawings overlapped their own 3D guides by
0.90 to 0.99, against 0.58 to 0.88 with one key. With one key, the last frame failed with two figures (the shredded far
leg). A blind reviewer judged the two-key walk better because the far leg is a whole leg in every frame. It also saw a
costume pop where the second key takes over: a whiter cardigan, no shoulder patch, a scarf, darker trousers and dark hands.

Recolouring the drawn second key to the hero key's part colours did not fix the pop. Mapping each part's Lab quantiles onto
the hero's got the colours right but mottled parts whose hero mask was contaminated (cream hem pixels in the thighs).
Shifting each part's colour clusters onto the nearest hero cluster stayed clean but changed almost nothing (white stays
white when the hero has a white collar). The difference is in the design, not only the colour.

## AnimateDiff-SDXL runs on DirectML but did not lock the drawing at 512x768 (verified 17 Dec 2026)

AnimateDiff-class temporal models do load and run under DirectML. Tested with ComfyUI-AnimateDiff-Evolved at commit
90fb1331 (Aug 2025, the last before ComfyUI v0.3.59; it adds no pip packages) and the `mm_sdxl_v10_beta` motion module
(906 MB, loaded with safe_load), added to this skill's graph (ControlNet 1.0, IP-Adapter 0.6) on an 8-frame 3/4 walk
at 512x768, 16 steps, on an RX 6900 XT. It took 23.6 s a frame (16.1 without the motion model), peaked at 9.1 GB of
RAM, and raised no errors.

It did not lock the drawing. Histogram colour change between frames, mean of the 7 pairs (lower is steadier), measured
inside the 3D render's own silhouette eroded by 5 px, because generated backgrounds are not white and the gate's figure
mask fails on them. These numbers are not comparable with the gate-mask flicker figures elsewhere in this skill:

- with the motion model: 59.6 %;
- the same batch without it: 72.7 %;
- each frame drawn on its own: 74.3 %;
- the 3D cel render of the same frames: 4.0 %, a floor, because the mask is cut from these renders (the same frames
  scored 4.7 % on black instead of white).

The fair comparison is with against without the motion model: 59.6 % against 72.7 %.

The motion-model frames also washed out (a blue hoodie drawn nearly white), and one frame broke into a camouflage-like
pattern. At 832x1216 and 28 steps, eight frames would take over 13 minutes. At these settings the SDXL beta motion module
does not fix per-frame flicker; draw fewer keys on a rig (above) or use a 3D cel body. Untested: production size
(832x1216, 28 steps; the washout may partly be a low-resolution effect), and other motion modules (Hotshot-XL, or the
SD1.5 modules, which would mean leaving the SDXL model and its look).

## Still open

Garment details (a cardigan read as a shirt or a vest) and hands still drift. The prop-pass hand touches the bag and
doesn't grip it, because the 3D hand is a mitten; finger geometry in the 3D layer is the next lever. Also open: the costume
pop where a second key takes over, and the hybrid on a two-character contact beat.

See `pipeline.cel-character-from-generated-master` for the head system, `pipeline.cutout-rig-from-flat-character-master`,
and `methods.reverse-engineer-drawing-style-from-benchmark`.
