# Working in ChatGPT, Codex and Claude

ChatGPT, Codex and Claude share one Makemancer workspace. These notes cover host-specific file handling, jobs, cards and Studio.

## Attachments and imports

Choose the upload route by file location, and reuse the returned library ID or permanent URL in every later call (including logos and archives).

- **ChatGPT** — For files pasted, attached or generated in chat, call `import_chatgpt_media` once per file with `media_file`. Ask for the file again if `media_file.download_url` or `media_file.file_id` is absent. Never call `get_upload_url` for ChatGPT attachments; that sandbox cannot reach the upload host.
- **Local CLI** — When Codex or Claude Code reads local files and sends HTTP requests, call `get_upload_url` with the file kind in `type` and its MIME type in `content_type`. PUT the bytes with the exact returned headers. Only after a 2xx response, pass the issued `asset_id` to `confirm_upload`.
- **Device picker** — Call `import_media` only when the user must pick device files, then wait for returned assets. Skip it for files in chat or on disk.
- **Public HTTPS** — Pass direct links to the tool or save via `upload_asset`. Never pass local paths, private attachment links or expiring ChatGPT links to `upload_asset`. For social links, run `upload_asset` and follow its job; stop on failure.

Only your own PUT needs `confirm_upload`; other routes register automatically. For voice samples, get consent first, set `purpose` to `voice_clone`, keep the private ID and never share samples or signed URLs.

## Tools and jobs

- Call only Makemancer tools exposed here without hunting for missing ones. Start new creative requests, phases and deliverables with `find_workflows`, then read the named guide with `get_workflow`. If either tool is absent, consult `get_model_params` before using the available tools.
- Follow `usage.parameterPlacement` from `get_model_params` for each model. Put model options in `extras` only where the tool accepts it.
- In ChatGPT, media cards track image and video jobs automatically. Call `check_job` only when a next step needs the URL, the user asks for status, or no card tracks the job.
- Quote costs and multi-step plans with `estimate_generation`. For the current balance use `manage_account({ section: "overview" })`.

## Cards

Where cards appear, let the user act on the card instead of duplicating steps in chat.

- **Review card** — In Review mode, video calls show a card and wait until the user clicks Generate. State how many cards to expect, then pause. Never ask again in text, approve or resubmit, and call `check_job` only with a real `job_id`.
- **Voice Studio** — After `design_voice` or `clone_voice`, the card handles auditions, confirmation and saving to a Character. Read it back with `list_characters` instead of repeating creation.
- **Film and swap** — The film card manages storyboards, takes, timeline and export; the swap card previews and launches renders. Previewing alone never authorizes export.

## Studio

When `open_studio` is available, open it only on request to browse, pick or manage items—never mid-generation, never twice while open. Wait for their pick in chat. Omit Studio if `open_studio` is absent. Pass an exact `page` (omit for Home):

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

Pass `id` for a Character, film, Video Box, budget slug or feedback report (opening a report marks replies read).

## Save results to the user's folder

In a writable CLI, automatically save each finished output from its permanent URL with `curl --fail -L -o <path> <url>`. Create `makemancer/<YYYY-MM-DD>/` under the working directory first. Use a descriptive name in the user's language and the next unused number, e.g. `makemancer/2026-11-08/product-ad-01.mp4`. Never overwrite. Verify the download and report each path. In chat without filesystem access, point to Download on the result card.
