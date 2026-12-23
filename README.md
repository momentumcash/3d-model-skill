# Momentum's Ultimate 3D Model Skill

Build a Roblox model in Blender that actually looks like the reference. Shape first, finish second.

1. **Research real references.** Collect multiple angles, count the parts, and figure out what makes the real thing recognizable.
2. **Approve one target.** Use ChatGPT to turn the references into a consistent set of views and close-ups.
3. **Check the gray clay.** Compare the actual model to the target from several angles. Fix the silhouette before paint.
4. **Polish and review.** Add materials, lighting and detail, then have independent critics check one thing each (shape, finish, build), prove every fault with a picture or number, and end on SHIP, GATE or BLOCK.
5. **Verify the original export.** Reopen the files and check the look, scale, pivots and materials in Roblox Studio when available. No publishing by default.

## Set it up

Install [Blender](https://www.blender.org/download/). Download or clone this repository and copy the `momentum-3d-models` folder into your agent's skills directory. For Claude Code, that's `~/.claude/skills/` (Mac/Linux) or `%USERPROFILE%\.claude\skills\` (Windows). Restart the agent if it doesn't pick up the skill.

Ask your agent:

> Use momentum-3d-models to build an original realistic arcade cabinet for Roblox. Show me the reference sheet first.

The [skill](momentum-3d-models/SKILL.md) includes the phase gates, [reference prompts](momentum-3d-models/prompts/reference-images.md), [critic checklist](momentum-3d-models/prompts/critic.md), a [car card](momentum-3d-models/prompts/car.md) with 5 pass/fail gates, a [Studio parity card](momentum-3d-models/prompts/studio-parity.md) so it looks the same in Roblox as in Blender, brief templates and a sample Blender script. If image generation or Studio isn't available, the agent should say which step it couldn't verify.

MIT license.
