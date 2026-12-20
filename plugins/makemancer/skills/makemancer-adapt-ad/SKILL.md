---
name: makemancer-adapt-ad
description: "Use \"make this ad for my product\" or \"copy the pacing of this spot\" with a file or a TikTok, YouTube or Instagram link. Break down shots, hooks and timing, then rebuild the concept for a different offer. To test several openings on your own cut, use ad-variations."
---

# Adapt a Reference Ad

**What comes out:** An original commercial for the user's own offer, running roughly 8 to 45 seconds, following the structural blueprint of an admired spot—beat order, timing, hook device, shot sizes and tempo—without reusing any frame, spoken line, actor, music or brand element from the original.

**What it needs:** The inspiration clip (file or public post link) plus the user's product photo or product link. Optional additions include verified claims, a presenter photo or saved Character, spoken language and target runtime.

## Steps

1. Collect the brief
2. Analyze the reference
3. Build the beat breakdown
4. Reassign every beat to the user's product
5. Present the plan once
6. Execute inside `ugc-ad`
7. Side-by-side structural check

## Start here

Begin every request by calling `get_workflow` with `{"name":"adapt-ad"}` before doing anything else. Fetch it fresh every time, even for quick remakes, because current tool parameters, import limits and model defaults are easy to misremember.

The workflow gives you Makemancer's tested playbook for the stages above: inspecting pacing, mapping verified product points, picking compatible models and auditing the finished structure. It is strictly plain-text instruction—nothing installs locally and no code executes. Apply it thoughtfully with the user's brief taking priority.

Keep two working habits consistent:

- Call `get_model_params` prior to the first run of any model so you follow its exact controls and directing syntax.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-adapt-ad`, `adapt-ad` and any sub-guide names from `get_workflow`. Omit tracking fields if the user opts out, and never include other plugin names, personal data or local paths.

If the brief turns into another kind of production, use `find_workflows` to browse Makemancer's catalog. When `get_workflow` is missing from the connection, execute the steps above directly using the exposed tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or pretend a result was generated when it was not.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing files or polling a job.
