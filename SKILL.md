---
name: ai-video-production
description: Use when a user wants to make an AI-assisted promotional video, family video, product video, social short, script-to-video workflow, Seedance/Veo/Sora/Kling-style API generation, character-consistent shots, strict visual style continuity, detailed keyframe prompts, reference sheets, online AI video platforms, AI video editing, subtitles, music, or final MP4 export with human approval checkpoints.
---

# AI Video Production

## Overview

Guide the user through a reproducible, beginner-friendly video workflow: script review -> visual bible -> character/reference package -> storyboard/keyframes -> AI/generated shots -> human review -> edit -> music/subtitles -> preview -> final export. Treat the user as non-technical unless they clearly prefer technical detail.

Core rule: never jump straight from script to final video. Lock intent, visual style, character identity, scene continuity, and camera language first, then generate and edit in small reviewable pieces.

Hard prompt rule: every video prompt, image prompt, reference prompt, and keyframe prompt must begin with a substantial style-and-continuity block before describing the shot action. Restate the approved art direction, main color palette with hex codes when available, line/texture language, lighting, camera language, character identity anchors, outfit, props, and scene anchors. Repeat these anchors inside every prompt when identity or style consistency matters.

## Plain-Language Model

Explain the system like this when the user is new:

- Seedance/Veo/Sora/Kling/etc. make new AI video clips.
- Online AI platforms can be used manually: Codex gives prompts, the user uploads generated clips back into the project.
- FFmpeg or a video MCP cuts and combines clips.
- Codex coordinates the work, writes prompts, calls tools, tracks files, and asks for approval.
- The user approves meaning, look, pacing, music, and final publish readiness.

Avoid leading with terms like MCP, EDL, codec, render graph, or pipeline. Introduce them only when needed.

## Start Here

First decide the project state:

| User situation | Do this |
| --- | --- |
| Starting from nothing | Ask for the intake fields below, then draft script and storyboard. |
| User already has a script | Polish lightly, then turn it into a storyboard for approval. |
| User already has clips | Inventory clips, create a rough edit plan, then ask what must stay or go. |
| User has partial generated clips | Build a status table: accepted, rejected, needs regeneration, unknown. |
| User asks to continue an old project | Read `project_status.md`, `storyboard.md`, and latest preview before acting. |
| User asks for help mid-stage | Identify current stage, inspect available files, give next-step guidance without forcing a restart. |
| User only asks how it works | Give the plain-language workflow and the minimum setup. |

Minimum intake:

```text
Topic:
Purpose/platform:
Audience:
Duration:
Aspect ratio:
Style:
Script or key points:
Existing assets:
Logo/brand info:
Music direction:
AI video provider/API:
Character/person references:
Object/product references:
Location/background references:
Online platform or API generation:
```

If information is missing, make a reasonable beginner-friendly default and label it as a draft assumption.

## Folder Structure

Create or use one project folder. Keep outputs organized so the work can resume later:

```text
project/
  00_brief/
    project_status.md
    intake.md
    approvals.md
  01_script/
    original_script.txt
    script_review.md
    polished_script.md
    narration.md
    onscreen_text.md
  02_references/
    visual_bible.md
    characters/
      character_01/
        source/
        prompts/
        approved/
    objects/
    backgrounds/
    style/
  03_storyboard/
    storyboard.md
    continuity_matrix.md
    shot_review.md
  04_prompts/
    seedance/
    online_platform/
    image_references/
    keyframes/
  05_assets/
    raw_videos/
    photos/
    logo/
    music/
    user_uploads/
  06_generated/
    ai_video/
    ai_images/
    platform_exports/
    rejected/
  07_edit/
    edit_plan.json
    subtitles.srt
    preview_v1.mp4
  08_final/
    final_video.mp4
```

If a folder already exists, do not reorganize destructively. Add missing files and preserve user files.

## Human Approval Gates

Use these gates. Do not skip them unless the user explicitly asks for a fast draft.

1. Script approval: confirm wording and tone.
2. Reference approval: confirm characters, styling, color palette, camera language, objects, backgrounds, and visual rules.
3. Storyboard approval: confirm each shot before generation.
4. Keyframe approval: confirm detailed keyframes before video generation when a shot is complex, character-sensitive, or uses image-to-video/keyframe controls.
5. Shot approval: user reviews every generated or selected clip.
6. Rough cut approval: user reviews timing, order, subtitles, and music direction.
7. Final approval: user checks final MP4 before publish.

For each gate, ask in the user's language: "Can this version move to the next step? What should change?"

## Script Review and Optimization

When the user provides a script:

1. Preserve the original in `01_script/original_script.txt`.
2. Create `01_script/script_review.md` with strict notes on clarity, feasibility, visual ambiguity, character requirements, and generation risks.
3. Rewrite into `01_script/polished_script.md` only after preserving the user's meaning.
4. Separate spoken narration from on-screen text.
5. Keep sentences short for video, but make visual instructions precise.
6. Mark uncertain claims, character identity details, and brand/legal claims for user confirmation.
7. Extract hard constraints: exact people, clothing, age range, body type, hairstyle, accessories, product details, location, forbidden changes, and must-not-generate errors.

If the script is too long, offer a shorter version instead of silently cutting important meaning.

For character-sensitive videos, do not rely on script text alone. Build a reference package first and require user approval before generating shots.

## Consistency Package

Create a visual consistency package before shot prompts when people, products, places, or brand style must stay consistent. Save it under `02_references/`.

Required files when relevant:

- `visual_bible.md`: overall style, reference images, line language, texture, lens language, camera movement grammar, color palette with primary/secondary/accent hex codes when possible, lighting, pacing, typography, and forbidden looks.
- `characters/<name>/prompts/`: character sheet, outfit sheet, expression sheet, hand/detail sheet, and three-view prompts.
- `objects/<name>/`: product/object prompts and approved reference images.
- `backgrounds/<name>/`: location/background prompts and approved reference images.
- `03_storyboard/continuity_matrix.md`: maps every shot to characters, outfit, objects, background, palette, and camera language.
- `04_prompts/keyframes/`: start/middle/end frame prompts for shots that need stronger control or are too complex for one video prompt.

Use `references/consistency-prompts.md` for prompt patterns. Generate reference prompts before scene prompts when consistency matters.

Do not promise perfect identity consistency from a video model. Increase reliability by using approved reference images, image-to-video mode, repeated wording, fewer character changes, simpler camera moves, and user review after each generated clip.

## Non-Negotiable Visual Continuity

Before writing any prompt or storyboard row, decide what the frame must actually show. If the visible subject, staging, background, palette, camera start/end position, or character identity anchors are unclear, define them first or ask the user. Do not write a prompt from mood words alone.

For every generated prompt:

1. Start with a large `Style and continuity lock` paragraph. Include the approved visual style, color palette with hex codes when available, line/edge quality, texture, lighting, contrast, lens feel, camera movement grammar, and reference files.
2. Add a `Character lock` paragraph before the shot action when any person appears. Repeat face shape, age impression, hairstyle, skin tone, body proportions, outfit, accessories, posture traits, and forbidden identity changes. If a real person or fixed character is required, prefer image-to-video or approved keyframes and require user review.
3. Add a `Scene lock` paragraph when a location has appeared before. Reuse the same spatial layout, landmarks, furniture, background objects, time of day, lighting direction, and palette unless the storyboard explicitly says the scene changes.
4. Only then describe the shot action, composition, and camera. Keep each generated clip to one clear visual idea and one controlled camera move.
5. End with negative constraints: wrong face, changed outfit, extra people, warped hands, altered colors, inconsistent line style, different background, excessive camera motion, unreadable text, or invented props.

Treat character inconsistency as a generation failure, not a minor polish issue. If a character's face, outfit, proportions, hands, or accessories change in a generated clip, mark it `needs revision` or replace it with a simpler shot/keyframe workflow.

## Camera and Model Feasibility

AI video models are better at short, simple, physically plausible shots than long compound scenes. Keep prompts within the model's control range:

- Use one main action per shot.
- Use one camera move per shot: locked-off, slow push-in, slow pull-back, lateral dolly, gentle pan, subtle tilt, or orbit only when the subject is simple.
- Describe camera start and end positions precisely: shot scale, angle, subject position, movement direction, movement speed, and whether the camera is stable or handheld.
- Avoid impossible continuity demands, fast cuts inside one generation, multiple scene changes, complex crowd choreography, large facial expression changes during a moving camera shot, or text-heavy frames.
- Split any long or complex storyboard beat into multiple shots or detailed keyframes before generation.
- When the user asks for cinematic movement, translate it into a controlled physical move instead of vague terms like "dynamic camera".

## Storyboard Rules

Turn the approved script into a shot table:

| Shot | Duration | Narration/Text | Visual Intent | Source | Character/Object/Background | Style Lock | Camera | Keyframes Needed | Review Question |
| --- | ---: | --- | --- | --- | --- | --- | --- | --- | --- |

Source values:

- `user footage`: existing user photo/video.
- `AI generate`: new video from Seedance or another model.
- `graphic`: title card, logo, simple motion text.
- `stock/music`: externally sourced asset.

Every AI shot needs:

- visual intent
- visible subject and composition
- camera movement with start position, end position, speed, stability, and shot scale
- space/composition
- mood
- palette and lighting, including hex codes when available
- line/texture/realism language
- character/object/background references
- continuity anchors copied from the visual bible
- character identity anchors copied from approved references
- scene anchors copied from previous shots when reusing a location
- must-avoid items
- review question

Be imaginative, but disciplined. Improve spatial staging, camera movement, color, rhythm, and visual metaphors only when they strengthen the user's goal and remain consistent with approved references.

If a storyboard row contains multiple actions, multiple emotional beats, a location change, a large camera move, or more than one important character interaction, split it into separate shots or create keyframes. Do not hide complexity inside a long prompt.

## Keyframe Prompt Generation

Generate detailed keyframe prompts when a video model supports image-to-video/keyframe input, when character consistency is critical, when a shot has a precise start/end composition, or when the storyboard beat is too complex for one plain video prompt.

Default keyframe set:

- Start frame: establishes exact style, character, scene, composition, and camera start.
- Middle frame: only when the action needs a controlled midpoint.
- End frame: establishes the final composition and camera end.

Every keyframe prompt must follow the same order as video prompts:

1. `Style and continuity lock`: approved style, palette hex codes, line/texture language, lighting, contrast, camera grammar, reference files.
2. `Character lock`: identity, face, hair, body proportions, outfit, accessories, hands, expression limits, forbidden changes.
3. `Scene lock`: background layout, landmarks, props, lighting direction, time of day, color continuity.
4. `Frame description`: exact still-image composition with foreground, middle ground, background, subject placement, pose, gaze, readable objects, and empty space for text if needed.
5. `Negative constraints`: specific errors to avoid.

Save keyframe prompts as `04_prompts/keyframes/shot_XX_start.md`, `shot_XX_middle.md`, and `shot_XX_end.md`. If generated keyframe images are used, store accepted outputs under `06_generated/ai_images/shot_XX_keyframes/` and reference them in the video prompt.

## AI Video Generation

Use the `video-prompting` skill when writing prompts for Seedance, Sora, Veo, Wan, Kling, LTX, or other video models.

Default generation loop:

1. Confirm the shot has a clear visual intent, style lock, character lock, scene lock, and feasible camera move.
2. Write keyframe prompts first when needed; get approval or generate/approve keyframe images before video generation.
3. Write one prompt per approved shot, beginning with the style-and-continuity block and repeating character/scene anchors.
4. Save prompts in `04_prompts/`.
5. Generate low-cost draft clips first when possible.
6. Save each version with clear names: `shot_03_v1.mp4`, `shot_03_v2.mp4`.
7. Present a shot review table before using clips in the edit.

Use this prompt order for every AI video prompt:

```text
Style and continuity lock:
[Approved art direction, reference files, palette with hex codes, line/texture language, lighting, contrast, realism/stylization level, camera grammar.]

Character lock:
[Only if characters appear: exact identity anchors, outfit, body proportions, hair, face, accessories, hands, expression range, forbidden identity changes.]

Scene lock:
[Approved/reused location layout, landmarks, background objects, lighting direction, time of day, palette continuity.]

Shot:
[One clear action, visible subject, composition, spatial blocking.]

Camera:
[One precise camera move with start frame, end frame, shot scale, angle, movement direction, speed, and stability.]

Negative constraints:
[Specific visual/style/identity/background errors to avoid.]
```

Never overwrite generated clips. Rejected clips remain useful for comparison.

If the user uses an online AI video platform manually:

1. Provide platform-ready prompts, settings, reference-image notes, keyframe notes when useful, and negative prompts.
2. Tell the user exactly where to place downloads, usually `06_generated/platform_exports/shot_XX_vN/`.
3. When files appear, inspect filenames, timestamps, and previews; classify them as accepted, rejected, or needs review.
4. Rename or copy into the organized project structure only when it helps clarity; preserve originals.
5. Update `04_prompts/online_platform/prompt_log.md` and `03_storyboard/shot_review.md`.

## API Keys

Never ask the user to paste secrets into a public artifact. Prefer environment variables:

```powershell
setx SEEDANCE_API_KEY "..."
```

If the user pastes a key in chat, do not repeat it back. Tell them it should be moved into a local environment variable or a local `.env` file. Store `.env` only in the local project if the user approves, and never include it in deliverables.

Use provider-specific variable names when known:

- `SEEDANCE_API_KEY`
- `FAL_KEY`
- `REPLICATE_API_TOKEN`
- `RUNWAY_API_KEY`
- `ELEVENLABS_API_KEY`

If the exact provider API is unclear, stop before writing integration code and ask which service endpoint or SDK they use.

## Editing

Use `video-use`, `mcp-video`, or local FFmpeg for editing. Prefer reproducible edit files over one-off manual commands.

Editing tasks:

- arrange accepted clips
- trim timing
- add subtitles
- add logo or title cards
- add music
- balance volume
- export preview
- extract screenshots or short previews for review

Before editing, classify all usable files:

- raw user footage
- approved AI generated shots
- rejected AI generated shots
- reference images
- logo/brand files
- music/sound files
- subtitles/scripts
- previews/finals

For beginner users, describe edits as visible changes, not technical operations.

## Music and Sound

Ask what the music should feel like:

- warm
- energetic
- premium
- calm
- cinematic
- playful
- corporate

Three acceptable music paths:

1. User provides a music file.
2. Use royalty-free music selected by the user.
3. Generate AI music through a chosen platform.

Always warn about publish rights when music is not user-owned or clearly licensed. Keep voice/dialogue louder than music. If there is narration, lower background music under speech.

## Subtitles and Text

Default subtitle style for social videos:

- short lines
- high contrast
- bottom area
- readable on phone
- not covering faces, products, or logo

Always let the user review subtitle text. If speech recognition is used, treat it as a draft that may contain mistakes.

## Mid-Project Recovery

When taking over an existing project:

1. Find latest `00_brief/project_status.md`, `03_storyboard/storyboard.md`, `03_storyboard/continuity_matrix.md`, preview videos, and generated clips.
2. Build a status table:

| Item | Status | File | Next Action |
| --- | --- | --- | --- |

3. Ask the user to confirm the current state before continuing.
4. Do not regenerate approved clips unless the user asks.
5. Do not delete rejected clips unless cleanup is requested.
6. If files are mixed together, classify and propose a safe organization plan before moving anything.

If no status file exists, reconstruct from filenames and timestamps, then write one.

## Any-Stage Help

If the user asks for help at any stage, first identify the stage:

- idea/script
- visual references
- storyboard
- prompt writing
- online platform generation
- generated clip review
- editing
- music/subtitles
- final export
- troubleshooting

Then provide the smallest useful next action. The user may ask for only prompt guidance, only file cleanup, only a shot critique, only a music suggestion, or only final export help. Do not force the full workflow when they need targeted guidance.

## Common Problems

| Problem | Response |
| --- | --- |
| API key missing | Explain where to put it; continue with prompts/storyboard while waiting. |
| API fails | Save error, retry once, then offer lower resolution, shorter shot, or manual upload option. |
| AI character looks inconsistent | Treat as a failed shot; mark `needs revision`, use approved keyframes or image-to-video, simplify motion, and reduce identity-dependent shots. |
| User requires exact provided person | Build character references, keyframes, detail sheets, and three-view prompts; use image-to-video; require per-shot approval; do not claim exact identity guarantees. |
| Generated clip looks fake | Regenerate with stricter realism prompt or replace with user footage/graphic. |
| Online platform clips arrive unlabeled | Sort by creation time, ask user to identify uncertain clips, then rename/copy into shot folders. |
| Prompt is visually vague | Convert it into style lock, character lock, scene lock, visible subject, space, camera, palette, action, and negative constraints before generation. |
| User dislikes the style | Adjust storyboard and prompts before generating more clips. |
| Music too loud | Lower music under narration and export a new preview. |
| Subtitle wrong | Correct subtitle file and re-export; do not regenerate video clips. |
| Clip duration mismatch | Trim or extend with slower edit, title card, freeze frame, keyframes, or regenerated shot. |
| User changes script halfway | Update storyboard first, then mark affected shots for regeneration. |
| Project gets too expensive | Reduce number of AI shots; use more photos, title cards, and user footage. |
| User wants perfect result | Break "perfect" into visible review questions per shot. |

## Review Outputs

Before asking the user to approve, provide:

- the file path to preview/final video
- a short change summary
- known issues, if any
- what the user should check

For visual review, create screenshots or a storyboard contact sheet when possible. Final video should live under `08_final/`; previews under `07_edit/`.

## Completion Criteria

Only call the work complete when:

- final MP4 exists
- user-approved shots are used
- reference-sensitive characters/objects/backgrounds match approved materials closely enough for the user's purpose
- subtitles are checked
- music volume is acceptable
- final path is provided
- project status is updated

Use `references/project-template.md` when starting a new project or reconstructing a paused one.
