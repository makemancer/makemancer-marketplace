---
name: makemancer-create-character
description: "Use Makemancer for “save this face”, “reuse our narrator” or “change her voice”. Create or update a named Character with an approved face, character sheet or voice, including voice-only narrators. For a new likeness use create-avatar."
---

# Manage a Reusable Character

**What comes out:** A reusable Character built from photos or a brief, with a name, description, one approved character sheet and an optional voice. Recall it by name in images, video and narration. You can also save a voice-only narrator or inspect, update or delete a saved Character.

**What it needs:** Several clear photos of the subject, an approved reference portrait, or a brief for an original Character. Optional extras include an existing Character to inspect or update, or a voice choice (stock, text-designed or authorized personal clone).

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

Start directly in one step with `get_workflow({ name: "character", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a routine update to a saved Character. Relying on memory can lead to mistakes with the settings and limits for character sheets and voice attachments.

The guide explains how Makemancer recommends completing each step. Choose tools, models and settings for a new sheet or a voice-only narrator. Check the approved likeness before saving and verify that the intended Character carries the right voice when reusing it across projects. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-create-character`, `character` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For an existing Character, take the shorter route in the guide to save, inspect, update or delete that record.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：角色管理一步直调 get_workflow 读取 character。保存、查看、修改或删除已有角色可走简化流程，跨镜头和项目按名称复用形象或声音。 -->
