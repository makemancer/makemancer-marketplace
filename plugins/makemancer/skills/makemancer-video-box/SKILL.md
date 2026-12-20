---
name: makemancer-video-box
description: "Use \"open my Video Box\", \"remix this project\" or \"edit the timeline\" for an editable HyperFrames timeline with live preview and multi-scene export. Start from HTML, footage or a project ZIP, revise scenes and reopen saved work. For a one-off code render use render-html."
---

# Video Box

**What comes out:** A persistent, editable HyperFrames project with an interactive live preview card where the user can inspect scenes and export a draft or full video whenever ready.

**What it needs:** A creative brief, supplied HTML, a built project ZIP or an existing saved project. Ask for dimensions, runtime or supporting media only when missing details change the composition.

## Steps

1. Start, copy or restore the project
2. Bring media assets in
3. Author the composition
4. Check frames and audio tracks
5. Preview live in chat
6. Export and verify
7. Deliver

## Start here

Load the full guide first via `get_workflow` with `{"name":"video-box"}`. Use `create_video_box({ restore: true })` to recover the most recently deleted project within seven days. Include `project_id` for a specific deleted project. To preserve an approved cut before editing, use `copy: true` with its ID. Inspect key moments with `review_video_box`, show the live preview and export on request. Use `video_box_exec` with `command` set to `list`, `inspect` or `read` for read-only access to `index.html`. Shell commands, builds and installs are unavailable. For brief-driven edits built by the agent, follow the `motion-graphics` guide; for one-off renders from supplied HTML or a ZIP, use `makemancer-render-html`. If `get_workflow` is unavailable here, run the Video Box tools directly after checking `get_model_params`.

- Check `get_model_params` before first calling any supporting media model.
- Pass `skills_used` with `makemancer-video-box`, `video-box` and any guides followed when tracking is allowed; omit it if declined.
- Call `find_workflows` when the task shifts to another outcome.

**Not connected yet?** When zero Makemancer tools (such as `list_models` or `generate_image`) appear, stop, ask the user to enable Makemancer and sign in via host or plugin settings, then retry. Never fabricate a preview or export.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading archives, media or checking jobs.
