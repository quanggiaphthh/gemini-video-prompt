# Gemini Video Prompt Skill

**Optimized prompt generator for Gemini Omni 1.2 Flash video generation.**

This skill helps create high-quality, structured prompts for Google's Gemini Omni (current video model as of late 2026). It turns simple ideas into production-ready prompts with strong control over camera, lighting, audio, subject consistency, and motion.

## Features

- Structured prompt formula based on official Google DeepMind & Cloud guidance
- Support for:
  - Text-to-video
  - Image-to-video
  - Product / E-commerce clips
  - Cinematic scenes
  - Dialogue scenes
  - Vertical social (9:16)
  - First + Last frame
  - Multi-beat up to 15 seconds
- Camera movement & audio keyword library
- Ready-to-copy high-performing examples

## Repository Structure

```
gemini-video-prompt/
├── SKILL.md                          # Main skill definition
├── references/
│   ├── prompt-examples.md            # Curated high-quality prompts
│   └── camera-and-audio.md           # Camera & audio keyword reference
└── README.md
```

## How to Use (with Grok / Agent)

Just describe your video idea in natural language, for example:

- “Tạo prompt video Gemini cho chai serum dạng dọc”
- “Make a cinematic prompt of a fox walking in snow”
- “Image-to-video prompt for this product photo”

The skill will return a clean, optimized English prompt ready to paste into Gemini.

## Key Prompt Rules (Quick Reference)

1. Prefer **one continuous shot**
2. Limit to **1–2 action beats**
3. Always specify **camera** and **audio**
4. Dialogue format: `She says: Your usual?`
5. For image-to-video → focus only on motion + “keep consistent with reference”

## License

MIT (feel free to use, modify, and improve)

---

Created for easy collaboration and continuous improvement of Gemini video prompting best practices.
