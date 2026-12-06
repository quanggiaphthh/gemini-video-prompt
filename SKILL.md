---
name: gemini-video-prompt
description: Generate optimized prompts for Gemini Omni (1.2 Flash) video generation. Use when the user wants to create video prompts for Gemini, Veo, or Google video AI, including product videos, cinematic clips, dialogue scenes, image-to-video, social shorts, or when they provide an idea and ask for the best prompt.
---

# Gemini Video Prompt Optimizer

## Overview

This skill creates high-quality, structured prompts optimized for **Gemini Omni 1.2 Flash** (current model as of late 2026). It turns user ideas into production-ready prompts that maximize control over subject, action, camera, lighting, audio, and consistency.

## When to Activate

Activate whenever the user:
- Asks for a Gemini / Omni / Veo video prompt
- Provides a video idea and wants the best prompt
- Mentions creating video for Gemini app, Google Flow, or Gemini API
- Wants product, cinematic, dialogue, vertical social, or image-to-video prompts

## Core Prompt Structure (Always Follow)

Build every prompt using this order:

1. **Aspect ratio + Duration** (if specified) — e.g. "Vertical 9:16, 10-second"
2. **Camera** (shot type + movement) — most important for quality
3. **Subject** (detailed, specific)
4. **Action** (1–2 clear beats maximum)
5. **Setting / Context**
6. **Lighting & Mood**
7. **Style**
8. **Audio** (dialogue, ambient, SFX)
9. **Constraints** (no cuts, no text, keep everything the same, etc.)

### Recommended Formula
```
[Aspect + Duration] [Camera description]. [Subject] [Action] in [Setting]. [Lighting]. [Style]. [Audio description]. [Constraints].
```

## Key Rules for Gemini Omni 1.2 Flash

- Prefer **one continuous shot**. Always add “one continuous shot, no scene cuts” unless the user wants multiple shots.
- Limit to **1–2 action beats** per clip. More causes the model to drop details.
- Dialogue format: `She says: Your usual?` (use colon, avoid quotation marks to prevent on-screen text).
- Always specify audio. If silent is desired, write “no music, quiet room tone”.
- For image-to-video: Focus only on motion. Do not re-describe what is already in the image. Add “Keep the exact layout, lighting and objects consistent with the reference image.”
- For character consistency: Write a detailed description once and reuse it verbatim.
- Negative constraints: Prefer positive phrasing or short exclusion lists (“no text, no watermark, no extra hands”).
- Duration: Support 3–15 seconds. Default to 8–10s if not specified.
- Aspect ratio: Default to 16:9 unless user asks for vertical/social (9:16).

## Camera Keywords (Prioritize These)

Strong options:
- one continuous shot / oner / no scene cuts
- static / locked off / fixed camera
- slow push-in / dolly in / tracking shot
- low-angle / eye-level / over-the-shoulder
- handheld / crane shot / aerial / arc shot / whip pan

## Workflow

1. Collect from user (ask only for missing critical info):
   - Core idea / subject
   - Desired style (cinematic, product, photoreal, Pixar, documentary…)
   - Aspect ratio (16:9 or 9:16)
   - Duration preference
   - Whether it is image-to-video or text-to-video
   - Any dialogue, specific camera moves, or must-have details

2. Generate 1 primary optimized prompt + 1–2 variations if useful.

3. Output format:
   - **Prompt chính** (ready to copy)
   - **Giải thích ngắn** (why the structure works)
   - **Tips chỉnh sửa** (how to iterate with “Keep everything else the same”)

4. If the user provides an image, remind them to upload it and use image-to-video focused language.

## Example Transformations

User idea: “video cốc cà phê đẹp”

Optimized:
```
Vertical 9:16, one continuous 10-second shot. A matte ceramic coffee mug on a wooden table by a sunny window. Camera starts medium-wide, slowly pushes in as gentle steam rises, ends on a close-up of the handle. Soft morning side light, shallow depth of field. Quiet cafe ambience, soft ceramic clink, no music, no text, no cuts.
```

User idea: “người đi dưới mưa Tokyo”

Optimized:
```
A neon-lit Tokyo side street in the rain at night, reflections shimmering on wet asphalt. A person under a clear umbrella walks slowly past glowing signage. Gentle cinematic push-in, photorealistic. Soft rainfall and distant city hum. One continuous shot.
```

## Additional Guidance

- Write prompts primarily in English for best results (Gemini responds more reliably).
- When user speaks Vietnamese, still output the final prompt in English unless they explicitly request Vietnamese.
- For multi-scene stories, recommend generating separate clips and then editing them together.
- For longer storytelling, suggest using scene extension after the first clip.
- Always offer to refine the prompt further based on feedback.

## References

- See `references/prompt-examples.md` for a library of high-performing examples across categories.
- See `references/camera-and-audio.md` for expanded keyword lists.
