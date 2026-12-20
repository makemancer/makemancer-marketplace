---
name: makemancer-create-3d-model
description: "Use \"make a 3D model\" for a textured GLB mesh, 3D game prop or rigged, animated humanoid from photos for Blender, Unity, Unreal or AR. For a flat 3D look use generate-image."
---

# Create a 3D Model

**What comes out:** A downloadable textured 3D mesh—delivered as a GLB plus any extra formats or clips the chosen engine returns—for one isolated object or character built from one to four views, optionally rigged and animated.

**What it needs:** One to four clean photos of the same single subject, or a brief to create reference views first. Optional preferences include the target engine, rigging, animation and polygon budget.

## Steps

1. Confirm the deliverable
2. Compare open 3D engines
3. Prepare single or multi-view inputs
4. Configure topology, rigging, and quote
5. Run image_to_3d and track progress
6. Inspect the mesh and attachments
7. Deliver and hand off

## Start here

Start by loading the full guide: call `get_workflow` with `{"name":"3d-model"}` before anything else. Fetch it fresh every time—even for simple prop conversions—because active 3D engines, rigging options and format limits are easy to misremember.

The returned document lays out Makemancer's tested route through the steps above: comparing open 3D engines, preparing clean multi-view inputs, tuning topology or rig parameters and checking the finished mesh. It is plain-text guidance only—nothing installs locally and no code executes. Treat it as practical direction while keeping the user's goals first.

Keep two habits consistent:

- Inspect `get_model_params` before using any 3D or image model for the first time so its controls and limits are accurate.
- Attach the optional `skills_used` array on Makemancer calls with `makemancer-create-3d-model`, `3d-model` and any sub-guide paths from `get_workflow`. Omit tracking if the user opts out, and never include other plugin names, personal data or local paths.

For another media type, call `find_workflows` to browse Makemancer's guides. When `get_workflow` is missing from this connection, follow the steps above directly through the exposed 3D and image tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate mesh files that were never actually created.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing photos or tracking jobs.
