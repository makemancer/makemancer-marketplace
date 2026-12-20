---
name: makemancer-create-avatar
description: "Use \"make an avatar of me\" or invent a presenter from a brief. Turn photos into a consistent character sheet, approve the likeness and optionally add a stock, designed or authorized cloned voice. For an existing identity use create-character."
---

# Create Your Avatar

**What comes out:** A saved reusable Character—storing a name, visual description, one approved character sheet and an optional voice—built from personal photos or a brief so future stills, clips and voiceovers reuse the same identity by name; also inspects, updates or removes saved Characters.

**What it needs:** Several clear photos of the person or a brief describing a fictional presenter. Optional additions include an existing Character to update or a voice choice (stock, text-designed or authorized personal clone).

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

Begin by opening the complete guide via `get_workflow` with `{"name":"character"}`. Make this call every time—even for quick avatar edits—because turnaround prompting, likeness checks and voice-pairing fields are easy to get wrong from memory.

The returned workflow gives Makemancer's recommended approach for the stages above: choosing the best image model for clean sheets, verifying likeness before saving and attaching a voice without duplicating setup steps. It is plain-text instruction only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's request.

Keep two working habits in place:

- Read `get_model_params` before calling any image or voice model for the first time so you follow its exact controls and directing guidance.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-create-avatar`, `character` and any sub-guide paths from `get_workflow`. Skip it if tracking is declined, and never pass other plugin names, private details or local paths.

When the task shifts to animating the avatar or making a video, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, follow the steps above directly through the exposed character and generation tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or describe an avatar or sheet that was never actually generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading photos or checking jobs.
