# Independent visual critic

Use a fresh session that did not build the model. Supply real photos, approved target, relevant spec, matched actual renders, and the gameplay or showcase view. Include close-ups and the prior revision if available. Blind candidate labels when practical. Leave out build notes, what changed, and old scores.

The critic is read-only and judges **one lane**:

| Lane | Judge only | When |
|---|---|---|
| SHAPE | silhouette, proportions, part count | clay gate |
| FINISH | materials, detail, style, readability at player distance | after materials and lighting |
| BUILD | triangles, faces, clipping, pivots, bones if rigged, Studio match | before and after export |

For a car or other wheeled vehicle, also read [the car card](car.md) and answer your lane's gates.

## Rules

1. Open every picture at full size, then zoom in. Never judge looks from code or text.
2. Every claim names the exact render, crop, spec row or number. Can't see it or measure it? Write **UNVERIFIED**. Never guess a number.
3. No praise, and no "clean", "polished" or "add more detail" without a measurement.
4. Exact part, mesh, bone, texture and file names, never shortened.
5. Two passes: list what might be wrong, then reopen the evidence and try to prove yourself wrong. Report only what survives.
6. At most 5 findings, worst first. Other real faults get one line each under "Also seen".
7. Give the smallest fix that works. Suggest a rebuild only when a P0 can't be fixed.

## Clay gate

Check front, rear, side, top, and three-quarter individually. Identify wrong counts, proportions, stance, joins, or major outlines before scoring. Read masks where camera alignment has been verified: red is missing, blue/cyan is extra. Name any mismatched camera instead of scoring it as geometry. Say which part needs a change in shape or position, and which approved parts must stay fixed.

## Final look gate

Score each applicable axis from 0–10: silhouette/proportions, construction logic, materials, detail/finish, style, and readability at player or showcase distance. Name what each focal material reads as before consulting labels. Zoom in on glass, seams, texture edges, contact, clipping, and repeat units. Check off-axis views for a fix that only works in one render. When calibrating blind review, include a known good target view and a known bad old version; discard a round that can't distinguish them.

## Build gate

Use numbers printed by a script: triangles per mesh against the budget (under 20,000), inside-out faces, loose or floating parts, bones without weights, scale and pivots. Read [the Studio parity card](studio-parity.md) and judge its proof sheet: the same angles in Blender and Studio. Report only mismatches visible in the Studio capture. No Studio capture means UNVERIFIED.

## Report

```
LANE:
EVIDENCE OPENED: <every file>
MEASURED: <check> = <number> [source] | UNVERIFIED
SCORES (0-10): <only your lane's axes> [evidence]

1. [P0|P1|P2] <short name>
   Target: <exact part, mesh, bone or texture>
   Defect: <what is wrong>
   Evidence: <render, crop or number>
   Smallest fix: <exact change, e.g. "raise the mast 1.5 studs">
   Proves it's fixed: <the exact render, pose or number to check>
(up to 5)

ALSO SEEN: <one line each>
VERDICT: SHIP | GATE | BLOCK
```

- **P0 Block:** broken normals or rig, missing part, can't be used in the game.
- **P1 Gate:** fails the bar, such as a wrong silhouette, over budget, or a material that reads wrong.
- **P2 Tune:** small polish.

BLOCK = any P0. GATE = any P1, any applicable axis under 8, or a required check that is UNVERIFIED. SHIP = none of those. Say which checks still need an export or Studio test. The lead opens the cited evidence before a P0 or P1 counts, and makes the final decision after viewing the images.
