---
name: momentum-3d-models
description: Build or polish game-ready Blender models for Roblox using Momentum's reference-first workflow. Use for custom props, vehicles, creatures, buildings, and visual revisions that need reference approval, a clay silhouette pass, independent visual critique, and a verified export or Studio test.
---

# Momentum's Ultimate 3D Model Workflow

Real references → ChatGPT target sheet → approved gray clay → materials and lighting → independent critique → export → Roblox Studio. Fix the shape before you polish it.

The lead agent owns the brief, phase gates, and final decision. Brief each builder or critic with the files, job, acceptance criteria, and stop condition before they work. Split only independent parts, use separate files, and keep one heavy Blender render or export running per computer. The same workflow works without subagents; do not call self-review independent.

## 1. Plan and collect real references

Read the project's context, lessons, and established style first. Reuse `STYLE.md` and create one folder per model. Use [the brief template](templates/BRIEF.md) to record function, player scale in studs, gameplay camera, the three features that must read, moving parts, and platform budget. Keep the user's approved shape, animation, and style locked unless the revision calls for changing them.

Gather 4–8 real photos of the object, animal, or real-world analog: different angles and close-ups of defining parts. Record source links and what each image proves in `refs/real/SOURCES.md`. Count repeat units (spokes, louvers, feathers), estimate proportions, and check how parts actually meet or move. Don't copy brands or logos onto the model.

For any car, truck or other wheeled vehicle, read [the car card](prompts/car.md) first and give it to the builder and every critic. It holds the car build rules and 5 PASS / FAIL gates.

## 2. Generate and approve the target

Use ChatGPT image generation with the real references attached. Keep one coherent design across front, rear, side, top, and three-quarter views; add close-ups and an exploded diagram when joins or moving parts matter. [Reference prompts](prompts/reference-images.md) explain what to request. Distinguish real photos, generated design targets, and actual Blender renders. If image generation is unavailable, say so; proceed only with user-approved alternatives, not an invented reference or a render of your own blockout.

Check that the views agree on length, part positions and part count, and redraw any view that doesn't. Name one master view, normally the side; for cars, the approved three-quarter picture settles how it looks. Resolve what's left in [the spec](templates/SPEC.md). Log part count, scale, joins, pivots, and any intentional departure from the photo. Show the reference sheet and wait for approval by the user or their explicitly delegated lead. An approved reference is not approval of the finished model.

## 3. Build gray clay, then check the silhouette

Build editable geometry in Blender first. Set origins, scale, facing, part splits, pivots, contact points, and the major forms now. The [example Blender script](scripts/blender_template.py) is a smoke test and starting point, not a required modeling technique or a quality ceiling. Save versioned checkpoints.

Messy meshes (AI image-to-3D, sculpts, scans) need a cleanup pass: remesh or decimate to the triangle budget, weighted normals, fresh UVs, then bake the old detail onto the new mesh. Re-run the silhouette check after; IoU must not drop more than 0.02. Clean kit-built parts can skip this.

Render the actual untextured model at the reference camera angles with matching scale and perspective. Compare side, front, rear, top, and three-quarter, plus the player or showcase view. Where masks are comparable, log silhouette IoU: target-only red means missing shape, model-only blue/cyan means excess. Aim for ≥0.90 side and ≥0.85 for each other measured view. No large unexplained mismatch; misaligned or inconsistent references make scores invalid, not grounds to waive a visual failure.

Inspect silhouettes and structure even when the scores pass: stance, weight, panel joins, openings, fit and proportions. Show a matched clay comparison; fix silhouette objections in clay, not with paint or a flattering angle. Do not move to materials until the clay gate passes and any requested user review is resolved.

## 4. Detail, materials, and lighting

Add detail to the features viewers actually see. Model physical details that affect silhouette, shading or parallax; bake microdetail when that preserves the look in Roblox. Give rubber, glass, paint, skin, and metal distinct roughness and believable thickness or recesses. Light like a real product without hiding seams. Inspect close crops and off-axis views as well as the phone-size player view. For a light asset on a white stage, use edge lighting and a contact shadow so it still reads.

Have fresh, read-only critics review actual renders against real references and the approved target using [the critic prompt](prompts/critic.md). Give each critic one lane: SHAPE at the clay gate, FINISH here, BUILD at export. Medium effort is enough. Each returns at most 5 proven findings and a SHIP, GATE or BLOCK verdict; fix those and the "Also seen" list in one pass, then run each "Proves it's fixed" check. Compare the previous version and candidate at the same angle. The lead opens the cited evidence and decides PASS, not just the scores. Require every applicable axis ≥8/10. On repeated misses, change the technique rather than tuning the same knobs; after four stalled rounds, give the honest blocker and next step. Save actionable feedback with the project when requested; make each concern a concrete check before advancing.

## 5. Export and verify in Roblox

Plan the import while building, not after texturing: read [the Studio parity card](prompts/studio-parity.md) before making materials, and make its side-by-side proof sheet for the BUILD critic. Preserve scale, orientation, pivots, animation, named part groups, UVs, and texture maps. Target fewer than 20,000 triangles **per mesh** as this workflow's Roblox budget unless the project specifies a stricter limit. Split large geometry where it makes sense instead of blindly stripping visible detail. Package editable Blender source and the original-model exports (FBX/GLB as needed), with textures and a short handoff. Reopen or reimport the exported asset and check the exact version; Blender checks are not Studio checks.

Use Roblox Studio MCP when connected and supporting the operation. Reuse one local test place/baseplate; no extra Studio windows or computer-control fallback when MCP-only was requested. Start with upload off. If the original export can't be imported or a map can't be applied, report which step failed; don't quietly substitute an approximation. Validate scale beside a character, facing, pivots, material maps, animation if applicable, and the same in-game views used to judge the source. Distinguish imported, visually matched, and not tested. Do not publish or put work into a live showcase without approval.

Deliver the exact revision, matched before/after or final renders, and a short note on what passed and what didn't. Keep the last accepted version intact.
