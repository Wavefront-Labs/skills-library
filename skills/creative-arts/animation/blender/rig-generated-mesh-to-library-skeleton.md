---
id: creative-arts.animation.blender.rig-generated-mesh-to-library-skeleton
name: rig-generated-mesh-to-library-skeleton
category: creative-arts
field: animation
product: blender
tags: [animation, blender, rigging, auto-rig, skinning, bone-heat, automatic-weights, voxel-remesh, data-transfer, retarget, copy-rotation, library-skeleton, universal-animation-library, image-to-3d, trellis, generated-mesh, cartoon-character, walk-cycle, ground-lock, headless, bpy]
level: advanced
status: draft
description: "Rig a generated (image-to-3D) character mesh to a library skeleton headless in Blender and retarget a clip: joints from the mesh, bone heat on a voxel proxy, world/local Copy Rotation."   # quoted: YAML would cut an unquoted value at " #" or choke on ": "
sources: ["https://docs.blender.org/manual/en/latest/animation/armatures/skinning/parenting.html", "https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/remesh.html", "https://docs.blender.org/manual/en/latest/modeling/modifiers/edit/data_transfer.html", "https://docs.blender.org/manual/en/latest/animation/constraints/transform/copy_rotation.html"]
licence: Apache-2.0
version: 1
updated: 2026-12-16
---

# Rig a generated character mesh to a library skeleton and drive it with a clip

**Goal:** give a mesh from image-to-3D (see `creative-arts.animation.trellis-cpp.character-mesh-from-design-drawing`
and `creative-arts.animation.trellis-cpp.mesh-paint-from-design-drawing`) a library skeleton, so the library's clips
move it. Everything runs headless (`blender -b --python`). Measured 16 Dec 2026 with Blender 4.5.14 on a 110k-vertex
cartoon figure, about 4 heads tall and 1 unit high, built with its arms out 30 degrees. The skeleton was the 65-bone
Quaternius Universal Animation Library (UAL) skeleton, a T-pose facing -Y; the clip was its Walk_Loop.
For general retarget practice see `creative-arts.animation.blender.bone-mapping-retarget`.

## 1. Keep the render mesh untouched
Per-face paint labels and per-vertex fitted positions index the mesh as exported. Any weld, decimate or remove-doubles
on it breaks them. Do all the geometry work on a proxy copy, and bring only the vertex-group weights back.

## 2. Find the joints on the mesh itself
Rasterise the front projection (X, height) of the posed-for-paint vertices:
- Fill one triangle per `cv2.fillConvexPoly` call. A filled list of contours is even-odd, so the front and back
  surfaces cancel and the mask comes out in streaks.
- Crotch: follow the gap between the legs up from the shoes to the row where it closes; that gap's column is the
  midline. Do not scan a fixed centre column such as the median vertex x. On a woman it sat 26 px (3 % of her height)
  off her torso centre, inside one thigh; on a stocky man it sat inside a trouser leg. Both scans ran past the real
  crotch: her hips landed at her knees, and a chunk of his trousers outsized his real arm as the largest leftover.
- Legs: the two parts under the crotch that reach the ground, split by component, not by the side of a column.
- Body: per row, the run that holds the midline. Arms: the largest part left over on each side.
- Arm axis: PCA of the arm's pixels. Leg axis: a line through the row centres. PCA tipped over on stubby cartoon
  legs, where the trouser part is barely taller than wide.
- Wrist and ankle: where the tip's own paint label (hand, shoe) gives way along the axis. If a sleeve covers the hand
  (one label to the tip), or the hand comes out under 10 % of the arm, put the wrist at 82 % of the shoulder-to-tip
  length. A thin band of trouser colour on a man's fingertips put the label change 1 % from the tip, and his hand bone
  got no weights.
- Shoulder: on the arm axis, 0.6 arm widths above the armpit. Hip: 0.4 leg widths above the crotch, at the thigh's
  centre just under the crotch. A line fitted down to splayed shoes put a stocky man's hips 0.066 apart inside
  0.125-wide trouser legs.
- Hidden crotch: if the label just above the crotch differs from the legs' label just below (a skirt, a long top), the
  crotch found is the hem. Put the hips at the garment's widest row below the waist (the trochanters; this fits a
  fitted skirt, not a flared one). Check shoulder-to-hip over shoulder-to-ankle against the library skeleton's 0.354:
  a woman in a pencil skirt went from 0.593 (hips at her knees) to 0.380.
  Elbow and knee: midpoints. Spine joints: split pelvis-to-neck in the library skeleton's own proportions.
- Depth of each joint: the centre of the mesh's cross-section around it.
- Draw the joints over the mask and look before rigging.

## 3. Fit the skeleton
- Import the library character, apply its transforms (armature space = world), copy the armature.
- In edit mode, turn off `use_connect`. For each mapped bone, take the source bone's rest matrix and rotate it by the
  minimal rotation from its old direction to the new head-to-tail direction (`rotation_difference`). Set
  `EditBone.matrix` to that, at the new head, then set the length. The bone keeps the source's roll, swung along, so
  the forearms do not twist when rotations are copied.
- Deform with the 23 core bones only (pelvis, three spine, neck, head, clavicles, arms, hands, legs, feet, balls).
  Leave the root, leaf bones and the 40 finger bones non-deforming: generated hands are mittens.

## 4. Weights: bone heat on a proxy
1. Copy the mesh, merge vertices by distance (1e-5) to close the glTF seams, voxel-remesh it (voxel = height / 150)
   and recalculate the normals.
2. **Keep only the largest loose part.** The voxel pass left 11 loose 8-vertex specks. With them in the mesh, Automatic
   Weights reported "Bone Heat Weighting: failed to find solution for one or more bones" and gave zero weight
   everywhere, for every bone. Removing them fixed it. Scaling the proxy up 10 times was not needed at 1 unit tall.
3. Parent the proxy to the armature with Automatic Weights.
4. On the render mesh, add a Data Transfer modifier (vertex groups, nearest face interpolated) from the proxy. Run
   `object.datalayout_transfer` to create the groups, then apply the modifier.
5. Check: no warning in the log, no vertex with zero total weight, and every deform group non-empty. Measured: 0
   unweighted vertices, weight sums 0.91-1.00.
6. If the roughness check (section 6) reads high, smooth the weights over the welded mesh. glTF splits the mesh at UV
   seams (one woman: 142,251 vertices at 65,661 positions, in 13,949 pieces), so average the weights per position
   first: smoothing piece by piece would crack the seams. Then average each position with its neighbours (half each),
   and write the result to every copy. Ten passes took her legs from 0.030 to 0.004-0.006 of the height (40 passes:
   0.002-0.005), and the scribbles were gone from the render. Bone heat on thin parts (her legs were about 7 proxy
   voxels wide) is noisy; neighbouring vertices followed different bone mixes.

## 5. Retarget the clip
- Play the clip on an untouched copy of the library skeleton (the source).
- Scale the source by the ratio of the hip heights (target over source). Then move it so its rest pelvis sits on the
  target's. Copy Location (world to world) on the pelvis then gives the clip's bob at the target's size.
- Copy Rotation per bone, Mix Replace:
  - **World to world for the limbs** (upper arms, forearms, hands, thighs, calves). They take the clip's directions
    whatever the target's rest pose is, so an A-pose rest still hangs its arms down.
  - **Local to local for the pelvis, spine, neck, head, clavicles, feet and balls.** These take only the motion
    relative to rest. With world copy there, the library skeleton's own build went onto the cartoon: an S-curved spine,
    clavicles swept 26 degrees back, and its foot pitch. A blind reviewer saw a hunch, flopping toes with no ankle
    hinge, and pinched shoulders. With local copy the second blind review preferred the walk (clearer stride, arms
    swinging against the legs), though a slight forward lean remained.
- Ground lock: shift each frame so the lowest point of the whole body sits on the rest ground (a kneeling knee counts).
  Unlocked, the walk's feet sank 0.6-2.7 % of the figure's height, because the target's leg and foot proportions differ
  from the source's.
- Scale the spine's bend for big-headed figures. Give spine, neck and head the clip's bend at a share below 1 (the Copy
  Rotation influence). A realistic spine's bend throws a 4-head cartoon's head far past its support. In a kneel at the
  full bend the head reached the floor and left the frame; at half the bend it sat over the knee. The blind reviewer
  still saw the side view pitch forward, so balance needs the hips moved back over planted feet as well (not tried).
- Choose the clip for the shape the scene needs. A forward sneak crouch (Crouch_Idle_Loop) got NO as "getting down to
  pick something off the ground": the head ended past the feet and the hips stayed high. A kneel-and-work clip
  (Fixing_Kneeling) got YES WITH FIXES. A pick-up from a table reads as a bow from the waist with straight knees.

## 6. Check from cheap to expensive
1. Rest identity: at rest, the deformed vertices equal the painted ones (measured max difference 3e-7).
2. Arms down: swing the upper arms back by the angle they were raised for the build, about the fitted shoulders. Then
   compare the front silhouette with the production arms-down drawing over the arm rows. Measured IoU 0.961, against
   0.910 for the built pose and its own drawing, and 0.543 for the built pose and the arms-down drawing.
3. Source at rest: a clean T-pose with no twist.
4. Roughness, before any render: per vertex, the displacement from rest minus the mean of its mesh neighbours', as a
   fraction of the height; take the 99th percentile per height band. Two characters' legs read 0.002-0.007 at the
   walk's deepest knee bend. A third's read 0.030, and rendered as scribbles and shard-like marks, until step 4.6
   smoothing brought it to 0.004-0.006.
5. The clip: render 8 frames from the front, 3/4 and side, and send the strip to a blind reviewer. Widen the camera
   past a front-fitted frame for leaning poses: a crouch put the head outside it in the 3/4 and side views.

## Limits
- Linear blend skinning: knees pinch, and sleeves read as tubes.
- No cloth: hoods and hems stay rigid.
- The clip's own style comes through (a small arm swing, the lifted foot pointing down). Fixing that means editing
  the motion, not the rig.
- In the measured runs the walk, the kneel and the pick-up each got YES WITH FIXES from the blind reviewer, as bases for
  a later drawing pass, on a boy in a long hoodie and on a stocky man; so did a walk and a kneel on a woman in a pencil
  skirt, after weight smoothing (her skirt stays a stiff tube, a lowered hand pokes through its side, and at the
  kneel's deepest hip bend the hem tore into a zigzag down one side). The boy's hips came from the fixed-column scan
  and sit low; his hem stays stiff and his balance forward.
- Before weight smoothing fixed her thin bare legs (they rendered as scribbles; the blind reviewer said NO), these were
  ruled out or did not help. Not seams
  (duplicate vertices moved together), not paint labels, not geometry inside the body (every vertex within 0.9 voxels
  of the proxy). Dual-quaternion skinning made it slightly worse. Two weight edits did not help either: the skirt and a
  band of leg 0.04 of the height under its hem following the pelvis and the mean of both thighs, and stripping each
  leg's weights from the other leg's chain. Measured, the skirt had never dragged (its lowest point moved under 0.007
  of the height), and the edits roughened the upper thighs from 0.026 to 0.041. Measure skirt drag before blending a
  skirt.
