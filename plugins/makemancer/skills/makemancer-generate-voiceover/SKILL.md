---
name: makemancer-generate-voiceover
description: "Generate narration, dialogue, or expressive speech with Makemancer, or design a new custom synthetic voice from a description. Use for finding voices by accent, previewing stock voices, repairing pronunciation, or speaking in a saved Character voice. To copy a real person's voice from a recording, use makemancer-clone-voice."
---

# Generate voiceover

**What comes out:** Spoken audio from a script, one file per take: a narration, a character line, a dialogue of up to 10 voices in one file, or a new synthetic voice designed from a description and saved on a Character.

**What it needs:** The words to speak, or what they should say. Optional: language and accent, a voice (a saved Character, a stock pick or a description), delivery, pace.

## Steps

1. Take the brief
2. Choose the voice
3. Prepare the script
4. Generate
5. Check
6. Deliver

## Start here

Identify the final deliverable, required source/frame checks, and hard constraints (duration, ratio, language, audio boundaries) from the conversation. Infer ordinary defaults; ask at most one combined question only if a missing detail materially changes the result or credit estimate.

Then call Makemancer's `get_workflow` tool once with `{ "name": "voiceover", "outcome_goal": "<concise non-sensitive deliverable brief>", "outcome_media": "<voice|video>" }` (add `"output_languages": ["<iso-639-1>"]` when speech or on-screen text is involved), and keep the returned `intent_id` on calls that accept it through final assembly. Set `"outcome_media"` to the user's final deliverable media (`"voice"` for standalone output, or `"video"` when this step prepares assets/narration for a finished video). If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only).

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-generate-voiceover`, `voiceover` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
