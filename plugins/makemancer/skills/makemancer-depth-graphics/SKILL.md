---
name: makemancer-depth-graphics
description: "Use \"put my logo behind me\" for promos, ads and edits with cuts or movement. Cut the person out of existing footage, place titles or graphics behind them and time each layer to speech. For a simple watermark on top use edit-media."
---

# Graphics Behind the Person

**What comes out:** The user's original footage—up to 300 seconds with any number of shots—with the moving subject matted cleanly so big titles, logos and graphic cards sit behind them while key readable callouts appear in front, timed to speech with source video and sound left intact.

**What it needs:** A source video showing a visible person. Optional extras include exact titles, logos, brand colors, visual aesthetic and the spoken moments where graphics should land.

## Steps

1. Inspect the foreground
2. Block the layers
3. Confirm the placements
4. Align the matte
5. Composite the sequence
6. Inspect moving edges
7. Deliver the master

Inspect the video and plan the graphics against the speech. Show the plan to the user, then isolate the person and fit the cut-out to the footage. Send the original video, fitted cut-out and graphics plan to the video agent for compositing. Check the result before delivery.

## Start here

Start directly in one step with `get_workflow({ name: "depth-graphics", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a short promo with one title. Tool settings and limits are easy to misremember. Check the guide for the render limit, the order of the layers and the timing of the cut-out across edits.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Use the original video as the base, put graphics under the person and keep essential words above both. Check the edges as the person moves and on either side of each cut. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-depth-graphics`, `depth-graphics` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　提供有人物出镜的视频，可指定文字、标志和出现时机。先看分层方案，再按原片对齐人物，重点检查转场和快速移动时的遮挡。
