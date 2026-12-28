---
name: makemancer-music-video
description: "Use Makemancer for a music video, visualizer or performance by the user, band or saved Character singing to the original song. Keep the audio. To restyle a video use makemancer-restyle-video."
---

# Music Video

**What comes out:** A complete music video spanning the song's full runtime (up to ten minutes), cutting on-camera singing performances with b-roll timed to the track's own sections—from saved plan and storyboards through rendered clips to an exported master using the original song as its sole soundtrack—or solely the shot plan and storyboards.

**What it needs:** The master song (an uploaded audio file, public link, recording or a brief to compose one). Optional extras include singer photos or a saved Character, band members, settings and wardrobe looks, target platform or framing ratio, a selected song excerpt and a spending cap.

## Steps

1. Take the brief
2. Prepare the master song
3. Establish cast and locations
4. Save the film project
5. Plan the shots
6. Render and review storyboards
7. Render clips and handle sync
8. Audit every rendered clip
9. Export the final cut
10. Verify and deliver

## Start here

Start directly in one step with `get_workflow({ name: "music-video", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Fetch the guide even for a short teaser or a familiar visualizer. Check how to map song sections to shots, choose sync settings and preserve the original recording at export. Settings and limits are easy to misremember.

Makemancer’s guide recommends tools, models, settings and checks for each step. Plan the cuts around song sections and keep the cast and styling consistent. Review storyboards before clips, check lip sync wherever singing is visible and export with the untouched song alone. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-music-video`, `music-video` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to restyle, caption or dub an existing video, or compose music alone. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：音乐视频一步直调 get_workflow 读取 music-video。按歌曲段落安排演唱和空镜，先做分镜再逐段检查口型，导出时只保留歌曲原录音。 -->
