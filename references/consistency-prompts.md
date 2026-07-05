# Consistency Prompt Patterns

Use this reference when a project needs stable people, products, spaces, outfits, colors, camera language, line style, or brand style across multiple AI-generated shots.

Core rule: do not start any generated prompt with the shot action. Start every video, image, reference, and keyframe prompt with a substantial style-and-continuity lock, then character and scene locks, then the frame or shot action.

## Visual Bible

Create `02_references/visual_bible.md` with:

- Story world: real place, time period, mood, realism level.
- Camera language: lens feel, shot scale, movement speed, allowed moves, handheld vs stable, start/end framing patterns.
- Lighting: key light, contrast, color temperature, practical lights.
- Palette: 3-5 named colors with hex values when possible. Mark primary, secondary, accent, skin-safe, and forbidden colors.
- Line/edge language: soft edges, crisp ink, thin contour lines, no outlines, painterly brushwork, or other repeatable style markers.
- Texture: clean, cinematic, documentary, glossy, grain, haze, sharpness, paper texture, cel shading, realistic skin texture, or other surface rules.
- Typography/graphics: only if titles/subtitles appear.
- Negative rules: forbidden colors, camera moves, clothing, faces, props, locations, logos, or moods.

## Prompt Front Matter Blocks

Use these blocks at the beginning of every prompt. Expand them instead of shortening them when consistency is fragile.

```text
Style and continuity lock:
Use the approved visual bible and reference files: [file names]. Keep the same [realism/stylization level], [line/edge style], [texture], [lighting], and [contrast]. Use the approved palette exactly: [primary name #hex], [secondary name #hex], [accent name #hex], [neutral name #hex]. Maintain the approved camera language: [allowed camera moves], [lens feel], [stable/handheld rule], [pace]. Do not change the overall look between shots.

Character lock:
Use the approved character reference for [name]. Preserve the same face shape, age impression, hairstyle, skin tone, body proportions, outfit, accessories, hands, posture traits, and expression range. Do not alter identity, clothing, proportions, hairstyle, age, or accessories. No extra people unless specified.

Scene lock:
Use the approved background/location reference for [scene]. Preserve the same spatial layout, landmarks, furniture/props, foreground/middle/background structure, time of day, lighting direction, and palette. If this scene appeared earlier, keep it visually continuous with those shots.
```

## Character Reference Prompts

For exact or near-exact people, use image references whenever possible. Text alone is not enough.

Character sheet prompt:

```text
Style and continuity lock: Use the approved visual style for this project: [style], palette [primary #hex], [secondary #hex], [accent #hex], line/edge style [line style], texture [texture], and lighting [lighting]. This reference sheet must match the look that will be reused in all video shots.

Character lock: Create a clean character reference sheet for [character name], preserving the provided person's identity, face shape, hairstyle, skin tone, body proportions, age impression, and distinctive features. Keep the same outfit, shoes, accessories, posture traits, and hand structure that future shots must reuse.

Frame description: Show a neutral standing pose, outfit details, close-up face, hands, and two natural expressions. Simple plain background, even studio lighting, realistic proportions.

Negative constraints: no stylization drift, no extra people, no changed clothing, no invented accessories, no altered age, no changed hair, no distorted hands.
```

Three-view prompt:

```text
Style and continuity lock: Use the approved visual style, palette [primary #hex], [secondary #hex], [accent #hex], line/edge style [line style], texture [texture], and neutral reference lighting. Keep the sheet visually compatible with the project's video prompts.

Character lock: Create a three-view turnaround reference for [character name]: front view, side view, and back view in the same outfit and hairstyle. Keep face, body proportions, clothing, shoes, accessories, silhouette, and age impression consistent across all views.

Frame description: Neutral expression, arms relaxed, plain background, full body visible, realistic lighting.

Negative constraints: no dramatic pose, no extra objects, no hairstyle change, no clothing change, no body proportion drift.
```

Expression/pose prompt:

```text
Style and continuity lock: Use the approved visual style, palette [primary #hex], [secondary #hex], [accent #hex], line/edge style [line style], texture [texture], and reference lighting. Keep the sheet visually compatible with the approved video look.

Character lock: Create an expression and pose reference sheet for [character name] using the same face, hairstyle, outfit, accessories, hands, and body proportions.

Frame description: Include neutral, gentle smile, focused, surprised, and warm greeting expressions. Include one standing pose, one walking pose, and one waving pose.

Negative constraints: keep identity and clothing unchanged; no new accessories, no age change, no face drift, no hand distortion.
```

## Object or Product Prompt

```text
Style and continuity lock: Use the approved visual style, palette [primary #hex], [secondary #hex], [accent #hex], line/edge style [line style], texture [texture], and lighting [lighting].

Object lock: Create a product reference image for [object/product], preserving exact shape, color, material, logo placement, scale, and distinctive details.

Frame description: Show front, side, back, and close-up detail views on a clean neutral background.

Negative constraints: no extra text, no invented features, no color changes, no warped logo, no material change.
```

## Background or Location Prompt

```text
Style and continuity lock: Use the approved visual style, palette [primary #hex], [secondary #hex], [accent #hex], line/edge style [line style], texture [texture], and lighting [lighting].

Scene lock: Create a background reference for [location], preserving the intended time of day, lighting direction, atmosphere, landmark positions, and reusable spatial layout.

Frame description: Show foreground, middle ground, background, main entry paths, landmarks, lighting direction, and atmosphere. Keep it suitable for multiple camera angles.

Negative constraints: no characters, no distracting extra objects, no palette drift, no unrealistic scale, no changing landmark positions.
```

## Shot Prompt Consistency Formula

Use this order for every AI video shot:

```text
Style and continuity lock:
[Approved visual bible, style references, palette with hex codes, line/edge style, texture, lighting, contrast, realism/stylization level, allowed camera language.]

Character lock:
[Approved character identity anchors, outfit, hair, face, body proportions, accessories, hands, expression range, forbidden changes.]

Scene lock:
[Approved/reused location, layout, landmarks, foreground/middle/background, props, time of day, lighting direction, palette continuity.]

Shot:
[One clear action, visible subject, composition, blocking.]

Camera:
[One precise move with start frame, end frame, shot scale, angle, direction, speed, and stability.]

Negative constraints:
[Specific identity, style, color, background, hand, text, prop, and camera errors to avoid.]
```

Example:

```text
Style and continuity lock:
Use the approved visual bible and references: visual_bible.md, Jingjiang character sheet, Bund riverside background. Keep a realistic documentary style with clean natural edges, gentle skin texture, soft morning haze, low contrast, and a silver-gray / pale blue palette: Pearl Gray #D8DDE2, River Blue #8FB6CC, Scarf Blue #2F6FA3, Warm Skin #CFA58E. Maintain a stable, slow camera language with no fast motion.

Character lock:
Use the approved character reference for Jingjiang. Keep the same face shape, hairstyle, skin tone, body proportions, blue scarf, coat, hands, and warm expression. Do not alter her age, outfit, hairstyle, face, or accessories.

Scene lock:
Use the approved Bund riverside background. Keep the same skyline position, railing, river direction, morning light from camera-left, and pale blue-gray atmosphere.

Shot:
Jingjiang stands slightly left of center and raises one hand in a natural greeting, shoulders relaxed, looking toward the camera.

Camera:
Slow stable push-in from a medium shot to a medium-close shot, eye-level angle, no handheld shake.

Negative constraints:
Avoid extra people, changed clothing, cartoon style, exaggerated beauty filter, distorted hands, different skyline, wrong scarf color, fast camera movement, or invented props.
```

## Keyframe Prompt Formula

Use keyframes when a shot needs strong identity control, a precise start/end composition, image-to-video generation, or the plain video prompt would contain too many actions.

```text
Style and continuity lock:
[Repeat approved style, reference files, palette hex codes, line/texture language, lighting, contrast, and camera grammar.]

Character lock:
[Repeat character identity, outfit, proportions, face, hair, accessories, hands, and forbidden changes.]

Scene lock:
[Repeat location layout, landmarks, props, lighting direction, time of day, and previous-shot continuity.]

Frame description:
[Describe one still frame only: foreground, middle ground, background, subject placement, pose, gaze, composition, empty space, readable objects.]

Camera implication:
[Whether this is the start, middle, or end frame; shot scale and angle it represents.]

Negative constraints:
[Specific frame errors to avoid.]
```

Save keyframe prompt files as `04_prompts/keyframes/shot_XX_start.md`, `shot_XX_middle.md`, and `shot_XX_end.md`.

## Continuity Matrix Columns

Use `03_storyboard/continuity_matrix.md`:

| Shot | Character | Outfit | Object | Background | Palette Hex Codes | Line/Texture Style | Camera | Scene Anchors | Must Stay Same | May Change |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Online Platform Handoff

When the user generates clips manually:

1. Give one prompt per shot, plus reference image names and platform settings.
2. Include keyframe prompt files and keyframe image names when the platform supports them.
3. Ask the user to download files into `06_generated/platform_exports/shot_XX_vN/`.
4. Record the platform, settings, prompt file, keyframe files, reference files, and result file.
5. Classify returned clips as accepted, rejected, needs revision, or unknown.
