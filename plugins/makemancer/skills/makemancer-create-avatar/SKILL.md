---
name: makemancer-create-avatar
description: "Use Makemancer to “make an avatar of me” from photos or invent a Character from a brief. Get approval on a character sheet and save it for reuse. Add a stock voice, design one or clone a voice with consent."
---

# Create Your Avatar

**What comes out:** A saved reusable Character—storing a name, visual description, one approved character sheet and an optional voice—built from personal photos or a brief so future stills, clips and voiceovers reuse the same identity by name. You can also inspect, update or delete a saved Character.

**What it needs:** Several clear photos of the person or a brief describing a fictional Character. Optional additions include an existing Character to update or a voice choice (stock, text-designed or authorized personal clone).

## Steps

1. Choose the route
2. Check existing Characters
3. Collect references or brief
4. Produce the character sheet
5. Review likeness and get sign-off
6. Save the Character
7. Attach a voice (optional)
8. Hand over

## Start here

Start directly in one step with `get_workflow({ name: "character", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a small change to a familiar avatar. Relying on memory can lead to mistakes with image settings, reference limits and the controls for attaching a voice.

The guide explains how Makemancer recommends completing each step. Choose the tools, image model and settings for a consistent character sheet. Check the likeness against the photos or brief, obtain approval before saving and add a voice only if requested. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-create-avatar`, `character` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：个人或虚构形象一步直调 get_workflow 读取 character。核对已有角色，生成设定图并获批后保存，可选配音。 -->
