# Working in ChatGPT, Codex and Claude

ChatGPT, Codex and Claude share one Makemancer workspace. These notes cover host-specific file handling, jobs, cards and Studio.

## Attachments and imports

Choose the upload route by file location, and reuse the returned library ID or permanent URL in later calls (including logos and archives).

- **ChatGPT** — For pasted, attached or turn-generated files, call `import_chatgpt_media` with `media_file`. When native binding is missing (ChatGPT Library, Project or `/mnt/data/`), call `import_media` or ask to re-attach. Never call `get_upload_url` in ChatGPT.
- **Local CLI** — On Codex or Claude Code with outbound HTTP, call `get_upload_url` (`type`, `content_type`), PUT bytes with exact headers, then call `confirm_upload` on 2xx.
- **Device picker** — Call `import_media` for device picks or when ChatGPT native binding fails; skip it when `import_chatgpt_media` or CLI PUT applies.
- **Public HTTPS** — Send direct links or save via `upload_asset`. Never send local paths, private or expiring ChatGPT links to `upload_asset`. For social links, run `upload_asset` and follow its job.

Only your own PUT needs `confirm_upload`. For voice samples, get consent first, set `purpose` to `voice_clone`, keep the private ID and never share samples or signed URLs.

## Tools and jobs

- Call only Makemancer tools exposed here without hunting for missing ones. For known or skill-named tasks, call `get_workflow({ name, outcome_goal, outcome_media, output_languages })` directly in one step (omit tracking fields if declined). Use `find_workflows` only for vague, cross-category or saved workflows.
- Check `get_model_params` only when the workflow summary does not cover a model's exact limits, options or voice catalog, and follow `usage.parameterPlacement` (use `extras` only where accepted).
- In ChatGPT, media cards track image and video jobs automatically. Call `check_job` only when a next step needs the URL, the user asks for status, or no card tracks the job.
- Skip routine `estimate_generation` on standard single steps (Review quotes live; Auto uses agreed defaults). Call `estimate_generation` only for explicit credit asks, multi-step plans, flagship runs or low-balance shortfalls. For balance use `manage_account({ section: "overview" })`.

## Cards

Where cards appear, let the user act on the card instead of duplicating steps in chat.

- **Review card** — In Review mode, video calls show a card and wait until the user clicks Generate. State how many cards to expect, then pause. Never ask again in text, approve or resubmit, and call `check_job` only with a real `job_id`.
- **Voice Studio** — After `design_voice` or `clone_voice`, the card handles auditions, confirmation and saving to a Character. Read it back with `list_characters` instead of repeating creation.
- **Film and swap** — The film card manages storyboards, takes, timeline and export; the swap card previews and launches renders. Previewing alone never authorizes export.

## Studio

When `open_studio` is available, open it only on request to browse, pick or manage items—never mid-generation, never twice while open. Wait for their pick in chat. Omit Studio if `open_studio` is absent. Specify an exact `page` (omit for Home):

| Page | Destination |
| --- | --- |
| `home` | Overview (default) |
| `library` | Saved media |
| `characters` | Cast and identities |
| `films` | Film timelines |
| `video-box` | Editable projects |
| `voices` | Voice browser |
| `music` | Tracks |
| `approvals` | Pending reviews |
| `explore` | Example catalog |
| `swap` | Recasting |
| `projects` | Client budgets |
| `billing` | Credit history |
| `feedback` | Reports and replies |
| `settings` | Account preferences |

Include `id` for a Character, film, Video Box, budget slug or feedback report (opening a report marks replies read).

## Save results to the user's folder

In a writable CLI, automatically save each finished output from its permanent URL with `curl --fail -L -o <path> <url>`. Create `makemancer/<YYYY-MM-DD>/` under the working directory first. Use a descriptive name in the user's language and the next unused number, e.g. `makemancer/2026-11-08/product-ad-01.mp4`. Never overwrite. Verify the download and report each path. In chat without filesystem access, point to Download on the result card.
