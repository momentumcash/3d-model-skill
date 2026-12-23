# Car card (the builder AND the critic read this for any car, truck or wheeled vehicle)

AI cars go wrong when the whole shell is made in one pass from text, the proportions are guessed, and the looks and the physics share one mesh.

## Builder rules

**1. Proportions first**
- Never freehand a car. Line up front, side, top and rear views on the same origin and scale. If the views disagree, fix them before building; the approved 3/4 picture wins.
- Put these in SPEC.md and lock them: length, width, height, wheelbase, front and rear track, ground clearance, wheel radius, wheel-to-arch gap.
- Model half and mirror it with clipping on. Add one-sided parts (steering wheel, driver controls) after.
- Render it in plain grey clay. If the side curve, roofline or fender-to-wheel ratio looks wrong, no detail work until it's right.

**2. Separate panels, not one blob**
- Order: hood, front fenders and bumper, doors, roof and pillars, rear quarters and trunk, rear bumper.
- Shape one smooth surface, then split it on the panel lines so reflections run straight across the gaps.
- Panel edges have real thickness and an even gap. Doors and hoods pivot on their hinge.
- Light, mostly four-sided faces. Hide poles on flat areas. No heavy bevels before the shape passes.

**3. Wheels are their own parts**
- Tire, rim and brake are separate from the body, so you can reuse them.
- Wheel centre = axle height = centre of the arch.

**4. In Roblox, split looks from physics (drivable cars)**
- Physics wheel: a smooth `Part` with `Shape = Cylinder`, invisible, collides with the road. Not a MeshPart or Union.
- Visual wheel: MeshParts welded to it with `CanCollide = false` and `Massless = true`. Keep the physics wheel as the root part: Massless does nothing on a root.
- Body panels: non-colliding and Massless, welded to a simple chassis.
- Put wheels in a collision group that doesn't collide with the chassis. A wheel rubbing its fender feels like a weak motor.
- Keep the weight low on the chassis and the knuckles light. If the suspension jitters, make the knuckles a little heavier.
- Display-only car: skip this part and write "display only" in SPEC.md.

**Extra renders to make for a car:** clay from every view, a glossy render with striped lighting from two angles, a wireframe, close-ups of the seams, and the front wheels at full steer with the suspension fully compressed.

## Critic gates: PASS / FAIL / UNVERIFIED, each with a file or number as proof

| # | Gate | Lane | PASS means |
|---|---|---|---|
| 1 | Proportions | SHAPE | every view matches the locked wheelbase, track and wheel-to-arch gap |
| 2 | Symmetry and panels | SHAPE checks symmetry, FINISH checks panels | clean mirrored centreline; separate hood, doors and fenders with visible seams; nothing intersects |
| 3 | Reflections | FINISH | no ripples or stray poles across doors, hood or fenders |
| 4 | Wheels and clearance | BUILD | centred in the arches, no fender contact at full steer and full compression together |
| 5 | Physics split | BUILD, in Studio | cylinder physics wheels, Massless non-colliding visual meshes, chassis-wheel collision off. N/A only for "display only" |

UNVERIFIED counts as not passed. Any FAIL is at least a P1. A car that can't drive, or flips in a normal turn, is a P0.
