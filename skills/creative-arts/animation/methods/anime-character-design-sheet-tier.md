---
id: creative-arts.animation.methods.anime-character-design-sheet-tier
name: anime-character-design-sheet-tier
category: creative-arts
field: animation
product: methods
tags: [method, recipe, production-method, anime, character-design, model-sheet, turnaround, expression-sheet, hand-sheet, model-pack, consistency, draw-once, 2d, quality-tier]
level: advanced
status: draft
description: "Recipe: skills, order and gates to produce a modern-anime character model pack (master, turnaround, expression and mouth sheets, hands) that a 2D puppet and animators can draw from without drift."
sources: []
licence: Apache-2.0
version: 5
updated: 2026-12-15
aliases: []
---

# Method: anime character design sheet (model pack) tier

A **method** is a recipe, not a technique. Every "how" is a link to a skill.

**Outcome:** a model pack per character — one approved master, a turnaround (front,
3/4, profile, back), an expression sheet, a mouth chart, a hand sheet and a size
comparison — such that every later drawing (puppet layer, key pose, in-between) is
checked against it and nothing drifts. This is what a 2D studio hands to animators;
without it, "consistency" is a wish.

**Status: draft.** Phases 1–2 were executed end to end for four characters (three
traced masters + one pure-vector mascot; parametric front and 3/4 faces; variant sheets). Phases 3–5 (profile/back, hands, size chart)
are the industry-standard order and bundle verified skills, but the full pack has not
yet been produced for one character in this pipeline. Gates there are targets.

---

## Ingredients

| Phase | Skill |
|---|---|
| Master | `creative-arts.animation.comfyui.anime-character-master-on-amd-directml` |
| Master | `creative-arts.animation.character-design.lead-character-design` |
| Master | `creative-arts.animation.character-design.iconic-and-simple-characters` |
| Master | `creative-arts.animation.character-design.silhouette-breakers` |
| Master | `creative-arts.animation.comfyui.dbz-line-and-flat-character-master` |
| Face | `creative-arts.animation.pipeline.cel-character-from-generated-master` |
| Face | `creative-arts.animation.character-design.anime-face-construction` |
| Face | `creative-arts.animation.character-design.anime-hair-as-one-mass` |
| Face | `creative-arts.animation.character-design.expression-range-per-character` |
| Face | `creative-arts.animation.character-design.expression-design` |
| Face | `creative-arts.animation.principles.mouth-shapes-and-chart` |
| Turnaround | `creative-arts.animation.character-design.model-sheet-turnaround` |
| Turnaround | `creative-arts.animation.character-design.construction-sheet` |
| Turnaround | `creative-arts.animation.character-design.head-tilt-and-angle-in-expression` |
| Turnaround | `creative-arts.animation.vector-graphics.parametric-features-over-traced-master` |
| Hands | `creative-arts.animation.character-design.cartoon-hands-and-hand-sheets` |
| Cast | `creative-arts.animation.character-design.character-size-comparison-sheet` |
| Cast | `creative-arts.animation.character-design.cast-contrast-in-a-lineup` |
| Cast | `creative-arts.animation.character-design.one-style-rule-set-across-the-cast` |
| Cast | `creative-arts.animation.art-direction.master-palette-specification` |
| Cast | `creative-arts.animation.art-direction.skin-tone-palettes` |
| Check | `creative-arts.animation.character-design.model-sheet-do-and-dont-callouts` |
| Check | `creative-arts.animation.art-direction.on-model-checks-across-departments` |

## Ordering law
The master fixes silhouette, palette and proportions; the face is built to the
master; the turnaround is derived from the master (traced or drawn to its
construction lines), never from a second generation; hands and the size chart come
last because they depend on the final proportions. Do-and-don't callouts are written
only after the pack exists, from the errors found while making it.

## Phases and gates
1. **Master.** One prompt, ≥ 4 seeds, choose one. For a cel (Dragon Ball) tier
   generate it as line+flat and keep its pixels (bust + body masters); for a painted
   tier trace it. *Gate:* owner signs the
   still; silhouette reads at 64 px; palette sampled by region medians and written
   into the master palette.
2. **Face and mouths.** Parametric front and 3/4 face; 4 mouth shapes; ≥ 3 brow
   states; 3 eye states. *Gate:* 12-variant sheet reads as one person; mouth chart
   covers the lip-sync map.
3. **Turnaround.** Profile and back drawn on the master's construction lines
   (head heights, eye line, shoulder and hip widths carried across with guide
   lines). *Gate:* heights and widths match the front within 2 %; hair mass volume
   matches in every view.
4. **Hands.** ≥ 8 hand poses in the character's line style (open, fist, point, grip,
   hold-small-object, hold-large-object, relaxed, splayed). *Gate:* each reads at
   80 px; finger count obvious.
5. **Cast sheet.** All characters at true relative height on one sheet, with
   palette swatches. *Gate:* every pair of characters is distinguishable by
   silhouette alone.
6. **Callouts.** Do/don't sheet from the mistakes made in 1–5.

## Acceptance criteria
- Any new drawing of the character can be overlaid on the matching view of the pack
  with features within 2 % of position and size.
- A cold viewer identifies each cast member from a 64 px silhouette.
- The pack is the only reference given to the puppet and to any animator.

## Failure modes this prevents
- Regenerating the character per view or per shot.
- Hair and outfit that change volume between views.
- Hands invented per shot (claws, wrong finger counts).
- A cast that reads as one person in different clothes.

## Verify
Produce the pack for one character in one sitting; log every gate; mark this method
`verified` when phases 3–5 have been executed and the gates held.

## Run log
- 22 Oct 2026: traced painted masters judged "not real anime" by the owner against a Dragon Ball
  frame. Rebuilt the cast as line+flat cel masters with blink/mouth replacement cels only; first
  all-2D cut (73 shots, close/medium/wide) reads at 1990s Dragon Ball level beside Daima.
  Still open: head turns (no generated 3/4), hard-edged cel shadow pass, hands, turnarounds.
- 15 Dec 2026: phase 3 (turnaround) run for the first time, on a generated-3D route. A program built the
  turnaround from an image-to-3D mesh coloured from the master (see
  `creative-arts.animation.trellis-cpp.mesh-paint-from-design-drawing`). Overlay gate: within 2 % on height, head,
  shoulders, chest and hips (worst 1.1 %). At 64 px the front, 3/4 and back silhouettes read, and the side reads
  worst (fused arms). Blind reviewer: YES WITH FIXES as the base for a drawing pass, NO as a finished sheet. The
  hands (phase 4) and size chart (phase 5) were not run.
- 16 Dec 2026: phase 3 for a second character, from an arms-out source drawing. The program's sheet was within 1.2 %
  on height, head, chest and hips, but 2.5 % on the shoulders, at the hood bulge of the cut-out drawing. The drawing pass
  over it lost the blind review: the drawn sheet got NO, and the undrawn sheet got YES WITH FIXES and was kept as the
  reference. The colours drifted per view, and the model's own profile face was malformed. Review a drawn sheet against
  the sheet it was drawn over, not on its own.
- 16 Dec 2026: a third character (slim, sweater and pencil skirt). The image-to-3D model built her arms-out drawing as a
  flat card in six variants (depth 1-6.5 % of height). A grey clay stand-in of her silhouette gave a body 14 % deep (see
  `creative-arts.animation.trellis-cpp.character-mesh-from-design-drawing`). Her first sheet got NO in blind review,
  and every fault traced to the painting step, not the clay. The mesh faced away, the width fit pinched the armpit row,
  the colour seams followed the triangles, and the hands were mislabelled (fixes in
  `creative-arts.animation.trellis-cpp.mesh-paint-from-design-drawing`). Her third sheet got YES WITH FIXES as the base
  for a drawing pass and for the rig, the same bar as the second character. The clay's limits remain: lumpy knees,
  mitten hands, loose sleeves. When a review blames the model, check the painting step first.
- 16 Dec 2026: the first character rebuilt from an arms-out source drawing, so the rig gets free arms. That drawing also
  built nearly flat (3.9 % deep), so he got a clay stand-in (14.8 %). His sheet passed every front gate (within 0.8 %,
  outline overlap 0.91) and got YES WITH FIXES in two blind reviews. Both reviews preferred his earlier sheet, from the
  mesh built from his arms-down drawing, for the side and back views. The clay has no belly, and doubling its depth only
  gave a deeper box. The clay mesh became the rig base, because its arms are free, and the earlier sheet the guide to
  shape and costume. Choose the rig base by what the rig needs, and keep the better-looking sheet as the reference.
