---
id: creative-arts.animation.trellis-cpp.character-mesh-from-design-drawing
name: character-mesh-from-design-drawing
category: creative-arts
field: animation
product: trellis-cpp
tags: [animation, trellis-cpp, trellis2, trellis, image-to-3d, single-image-3d, mesh-from-image, 3d-character, character-model, base-mesh, glb, ggml, gguf, vulkan, amd, radeon, rdna2, gfx1030, windows, local-ai, q8, nan, integer-dot, ggml-vk-disable-integer-dot-product, blender, turntable, workbench, matte, alpha, cel-character, anime, a-pose, rocm, hip]
level: practitioner
status: draft
description: "Local 3D character mesh from one design drawing with trellis.cpp (TRELLIS.2 in GGML) on AMD RDNA2/Vulkan, Windows: matte, the integer-dot NaN fix, the flat-card check and clay stand-in, mesh quality"
sources: [https://github.com/pwilkin/trellis.cpp, https://github.com/pwilkin/trellis.cpp/issues/50, https://github.com/pwilkin/trellis.cpp/pull/55, https://huggingface.co/ilintar/trellis2-gguf, https://huggingface.co/microsoft/TRELLIS.2-4B]
licence: Apache-2.0
version: 2
updated: 2026-12-16
---

# Character mesh from a design drawing: trellis.cpp on AMD/Vulkan

trellis.cpp (MIT) runs Microsoft's TRELLIS.2-4B image-to-3D model in C++/GGML, with no Python.
It takes one image and writes a UV-textured GLB. Everything below was run on a Radeon RX 6900 XT
(gfx1030, 16 GB) with the AMD proprietary Windows driver, trellis.cpp v0.8.1. The input was a
full-figure, front-view cel character drawing (832x1216, flat colours, black ink).

## Install (no driver or SDK change)
- Unzip the release asset `trellis-vulkan-windows-x64.zip` (14 MB: `trellis-cli.exe`,
  `trellis-server.exe`, ggml DLLs) into its own folder. The Vulkan runtime comes with the
  display driver.
- Weights come from `ilintar/trellis2-gguf`. The q8 set for the res-512 path is 7.3 GB:
  `q8/{ss_flow, shape_flow_512, tex_flow_512, ss_dec, shape_dec, tex_dec, dinov3, birefnet}.gguf`.
  Download them with `curl -L -C -` (about 30 MB/s from the HF CDN). The `_1024` flows are only
  needed for `--res 1024`.
- Skip the Trellis Studio installer (`irm ... | iex`), because it picks its own paths and
  downloads 16.5 GB. The ROCm zip's `ggml-hip.dll` imports `amdhip64_7.dll` and `hipblas.dll`,
  so it needs the HIP SDK 7. A driver that ships only `amdhip64_6.dll` cannot run it.
- CPU backend: the sparse-structure flow took 539 s for 2 of its 12 steps, so CPU is not usable
  for this model.

## Matte the drawing yourself
By default (`auto`), a pre-matted RGBA image keeps its alpha. Otherwise BiRefNet runs.
`--bg-removal threshold` is a white-background keyer and cuts highlights into holes.
- Paper is any pixel within **8 per channel** of the border median. Paper components of 50 px
  or more get alpha 0; smaller specks stay part of the figure. Pale fills (a cream cardigan on
  pale-blue paper) are only about 40 from the paper in summed RGB, so a summed threshold drops
  them.
- Peek the cutout over a dark fill before spending GPU time.
- Wherever arms touch the body in the drawing, the mesh fuses them to the torso. For a model you
  will rig, use an A-pose drawing with the arms clear of the body.
  - Test the source first: count figure runs per row from chest to crotch. Three runs (arm,
    torso, arm) mean a gap. Three cel designs scored 0/335, 34/539 and 2/364 rows. The mesh
    made from the 0/335 drawing had a gap on 0 of 160 rows at arm height.
  - If a cut-out rig already separates the arms at the shoulder, pose it arms-out (30 degrees
    was enough) instead of redrawing: everything but the arms stays pixel-identical, so the
    head, costume and proportions hold. Keep each arm one piece: an elbow split leaves an inked
    cut line, and a hand that straddles the cut stays behind on the hem. Drop loose specks under
    ~200 px; extending the arm polygon below the hand only grabs trouser outline.
  - Overlay the rig's arm polygons on the body they cut before posing. Polygons sized for
    dialogue acting can leave a strip of sleeve on the torso, or take a bite of the garment
    beside the arm. Measured on a sleeve hanging beside a tapering skirt: a 17-33 px strip on
    one side, up to 14 px of skirt on the other. The outer edges also sat 1-5 px inside the
    sleeve ink, which left a detached ink sliver. Move each inner edge onto the garment edge
    (for example the first light pixel beside a dark skirt, measured every 10 rows), and push
    the outer edges out into the empty background.
  - A sleeve that hung in front of a garment hid that garment's edge. Once the arm is out, the
    edge shows a notch or sits too far in (469-483 px against 486-512 for the far edge
    mirrored). Rebuild it from the far edge, mirrored about the garment's centre where nothing
    hides it (at the hem), ink and fill both. Only ever widen.
  - Pad the cut-out square (about 15 % margin) before the run, since the figure may touch the
    canvas edge. Measured: gap on all 294 armpit-to-wrist rows in the source, and on 160/160
    rows at arm height in the mesh's front render (156/161 from the back). Run time was 223 s
    at res 512 with no NaN.
  - The arms-out drawing then becomes the master for everything fitted to that mesh, such as
    proportion warps and front-view scores. An arms-down master cannot match it. Any width taken
    per row must then use the body's own run, not the outer width: in the arm band, the outer
    width is the arm span.

## Run
```
set GGML_VK_DISABLE_INTEGER_DOT_PRODUCT=1
trellis-cli.exe in_rgba.png out.glb --models <q8 dir> --res 512 --seed 42 --webp off -v
```
- **RDNA2 + the AMD Windows driver needs `GGML_VK_DISABLE_INTEGER_DOT_PRODUCT=1`** (issue #50).
  - Without it, ggml-vulkan's integer-dot matmul returns NaN for quantised layers with a small
    contraction dim (K < 128: the latent input/output projections). The shape flow is then
    100 % NaN.
  - The flow runner silently zeroes non-finite velocities, so the final `[stats] slat ...
    nan/inf=0` line proves nothing.
  - The decode then dies with exit code `0xC0000409` (3221226505) and no message.
  - The variable changes the numerics of every q8 matmul, so one seed gives different results
    with and without it: 1201 vs 1332 sparse-structure voxels, though that flow was NaN-free
    either way. Compare seeds only within one setting.
  - With `-v`, read the per-forward `[dit-fwd N] ... nan/inf=` lines; all of them must be 0.
  - PR #55 (merged after v0.8.1) expands those tensors to F16 at load, so integer dot can stay
    on once a release includes it.
- `--webp off` writes PNG textures. The default WebP textures need `EXT_texture_webp` support
  in whatever imports the GLB.
- Measured on the RX 6900 XT, res 512, 12 steps:
  - 190 s end to end, including model load. The sparse-structure flow took 123 s, the shape
    flow 23 s and the texture flow 14 s; disabling integer dot slows q8 matmuls.
  - Peak working set 0.75 GB (private 1.95 GB). Sampled dedicated GPU memory was about 1.7 GB,
    because weights stream per stage. 14 GB of system RAM stayed free.
- Output: one connected mesh of about 141k faces / 102k vertices (QEM target 150k at res 512),
  a 1024 atlas and a `.ply` raw mesh. After Blender's glTF import it is Z up, about 1 unit tall,
  and **faces -Y** (the input view).

## Check every run: voxels and depth
Read two numbers before any downstream step, because a flat result still decodes cleanly:
- the log's `active voxels @res32` line;
- the mesh's depth: its Y extent after the glTF import (the input view faces -Y) as a fraction
  of its height (Z).

Reference runs from the same card and settings:

| Input drawing | Active voxels | Depth / height |
|---|---|---|
| Chunky hooded figure, arms out | 1271 | 0.29 |
| Slim figure in sweater and pencil skirt, arms out | 248 | 0.011 (a flat card) |
| Stocky figure in cardigan and tie, production body, arms out | 586 | 0.039 (nearly flat; his design drawing, arms down, built 0.27 deep) |

### When it builds a flat card
- **None of these fixed the slim figure** (seed 42 unless noted):

  | Variant | Active voxels | Depth / height |
  |---|---|---|
  | Black instead of white under alpha 0 | 248 (identical) | not measured: trellis composites over the alpha |
  | Pillow shading added to the drawing | 241 | 0.014 |
  | `--gss 3` | 269 | 0.010 |
  | Another seed | 492 | 0.037 |
  | Her untouched arms-down drawing | 444 | 0.065 |

  A control run of the good figure's input gave its 1271 voxels again, so the cause was the
  drawing, not the toolchain.
- **Fix: a clay stand-in.** Feed it the silhouette alone, in uniform grey, shaded as one smooth
  inflated volume:
  - Solve the Poisson equation lap(h) = -1 inside the silhouette, with h = 0 outside. Use a
    sparse 5-point solve at half resolution: about 56k unknowns, under 1 s with SciPy.
  - Take the height as K * sqrt(h), with K = 8 on a 1360 px square.
  - Light it with Lambert shading from the upper left, at 150 grey. Make it black under alpha 0.
  - Result: 679 voxels, 0.141 deep. The arms stay clear on 179 of 191 armpit-to-wrist rows from
    the front, and 180 of 192 from the back.
  - The stocky figure's clay: 807 voxels, 0.148 deep overall, but a slab: the torso is 0.096 of
    the height deep at every height, where the mesh from his design drawing is 0.17-0.27 with a
    belly. The clay gives the outline and free arms, not the volume (see
    `creative-arts.animation.trellis-cpp.mesh-paint-from-design-drawing`).
- **Do not use sqrt(distance to the edge) as the clay's height.** Its crease along the medial
  axis, and the distance transform's pixel staircase, came back in the mesh as a ridge down the
  torso and horizontal ribs (737 voxels, 0.164 deep).
- **The clay carries geometry only.** Costume shapes (collar, cuffs, skirt hem) and the face are
  lost, so the colour and costume must come from the drawing, for example by projecting its
  part labels from the front view.

## Check it: a turntable in Blender
- Run Blender headless (`blender -b --gpu-backend vulkan --python tt.py -- in.glb outdir`).
  Use an orthographic camera at 8 azimuths around the bounding-box centre, with Workbench, a
  STUDIO light, cavity on, and colour `SINGLE` grey. Shape reads best untextured.
- Workbench `TEXTURE` shows the material's **active** image node. The glTF importer leaves a
  non-base-colour node active, so set `nodes.active` to the node feeding Base Color.
- Check the costume (is it geometry?), the build and head ratio against the drawing, what it
  invented for the back, whether limbs are separate, the hands and the face.

## What to expect from a cel drawing
- **Good:** costume as real geometry: cardigan V-neck, ribbed hem, button strip and cuffs; collar
  and tie; trouser turn-ups; laced sneakers. Proportions follow the drawing (stocky build, big
  head), and from a front view it invents a believable back (hair mass, garment back, seat).
- **Bad:**
  - Anime eyes and brows become a goggles-like ridge, and the profile is flat. Plan to replace
    the head (for example with 2D cel heads) rather than use the 3D face.
  - Hands come out as small fists.
  - Arms touching the body come out fused to it.
- **Texture came out black on gfx1030.** The base colour was at most 2/255, and the `.ply`
  vertex colours were black too, while the flows were NaN-free.
  - Ruled out: quantisation (f16 `tex_flow_512` + `tex_dec` were also black) and sparse-conv
    precision (`--f32`).
  - Cause unconfirmed. If flat colours are the target, colour the parts from the design sheet
    instead.
- Use it as a base mesh or 3D guide, not a final asset. Expect cleanup (separate limbs,
  decimate or retopologise, rig) before animation.
