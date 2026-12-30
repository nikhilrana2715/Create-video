---
name: story-video-director
description: >-
  Unified end-to-end story-to-video generation orchestrator for this workspace.
  Use whenever the user provides a story, topic, script, or sample video and
  asks to generate a complete rendered video into rendered-videos/. Combines
  hyperframes, zackd-director, cartoon-3d-short, whisper, and ffmpeg skills.
---

# Story-to-Video Director (Unified Workspace Pipeline)

When the user provides a story or topic and asks for a complete video, follow this unified pipeline using the installed skills in `.agents/skills/`:

## 1. Choose the Right Visual Style / Engine

- **Motion Graphics / Explainer / Illustrated / 3D WebGL (Local, No Paid API Required)**:
  - Use **`hyperframes`** (`.agents/skills/hyperframes/SKILL.md`) + **`hyperframes-cli`** + **`hyperframes-registry`**.
  - Renders HTML/CSS/SVG/Canvas/Three.js directly to MP4 via local Chrome + FFmpeg.
- **2D Cartoon Characters in a 3D World (History/Science Story Shorts)**:
  - Use **`cartoon-3d-short`** (`.agents/skills/cartoon-3d-short/SKILL.md`) for the shot plan, Three.js world, `toon.ts` bean-head characters, lighting, and audio mix rules.
  - Can be rendered via Remotion or ported to HyperFrames using **`remotion-to-hyperframes`**.
- **Zack D Films-Style 3D Curiosity Short**:
  - Use **`zackd-director`** (`.agents/skills/zackd-director/SKILL.md`) for the curiosity-loop script structure, 2–4s fast pacing, and beat breakdown.
  - If `MUAPI_API_KEY` is configured, run `zackd-director/scripts/` (`character_sheets.py`, `keyframes.py`, `clips.py`, `audio.py`, `assemble.py`). Otherwise, use its beat/script formula with HyperFrames + FFmpeg.

## 2. Standard End-to-End Story Pipeline

1. **Story & Beat Breakdown**:
   - Break the user's story into timed scenes/beats (Hook -> Escalation -> Climax/Explanation -> Twist/Ending).
   - Confirm script & visual style with the user if anything is ambiguous.
2. **Audio & Subtitles**:
   - If the user provides voice/sample video in `video-samples/`, transcribe with **`whisper`** (`.\whisper\.venv\Scripts\whisper.exe`) to get `.srt` and word-level `.json` timestamps.
   - If generating local TTS/SFX/BGM, use **`media-use`** or **`ffmpeg`** audio mixing.
3. **Scene Composition & Render**:
   - Build the composition (in HyperFrames or Three.js/Remotion) and verify frames (`lint`, `check --json`, `snapshot`).
   - Render the video and save the final output to **`rendered-videos/<project-name>.mp4`**.
4. **Post-Processing (`ffmpeg`)**:
   - Use **`ffmpeg`** (`.agents/skills/ffmpeg/SKILL.md`) to mux voice + BGM + SFX, burn `.srt` captions (if requested), and encode final H.264/AAC MP4 (`-movflags +faststart`).
   - Verify final output with `ffprobe`.
