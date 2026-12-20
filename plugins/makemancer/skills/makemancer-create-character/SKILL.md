---
name: makemancer-create-character
description: "Use \"save this face\", \"reuse our narrator\" or \"change her voice\" to find, inspect or update a named Character. Keep an approved sheet, face or voice alone consistent across projects. For a new likeness use create-avatar."
---

# Manage a Reusable Character

**What comes out:** A saved Character record—holding a name, concise description, one approved character sheet and an optional voice (stock, text-designed through Google or Fish Audio, or an authorized personal clone)—so future stills, videos and narration recall the same identity by name; also handles inspecting, updating, deleting and voice-only narrator entries.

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

Start by loading the full Character guide via `get_workflow` with `{"name":"character"}`. Run this lookup every time—even for routine updates—because turnaround specs, likeness verification and voice-attachment rules shift easily when recalled from memory.

The returned guide maps Makemancer's proven route through the steps above: choosing the right image model for a clean sheet, checking likeness consistency before saving and pairing or swapping voices cleanly. It is plain-text instruction only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Keep two habits in place as you work:

- Call `get_model_params` before using any image or voice model for the first time so you follow its exact controls and prompting tips.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-create-character`, `character` and any sub-guide paths from `get_workflow`. Skip it if tracking is declined, and never include other plugin names, private details or local paths.

When the user only wants to save, inspect, edit or remove an existing Character, the workflow includes a shorter direct management path for that.

If the request pivots to another deliverable, call `find_workflows` to pick the matching guide. When `get_workflow` is absent from the active connection, carry out the steps above directly with the exposed Character and generation tools after inspecting `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a Character or sheet was created when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading photos or checking jobs.
