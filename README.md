# 🎬 Create-Video — AI Story-to-Video Generation Workspace

[![HyperFrames](https://img.shields.io/badge/Engine-HyperFrames-blue?style=flat-square)](https://github.com/heygen-com/hyperframes)
[![FFmpeg](https://img.shields.io/badge/Media-FFmpeg%209.0.2-green?style=flat-square)](https://github.com/ffmpeg/ffmpeg)
[![Whisper](https://img.shields.io/badge/Captions-OpenAI%20Whisper-orange?style=flat-square)](https://github.com/openai/whisper)
[![Skills](https://img.shields.io/badge/Antigravity%20Skills-14%20Installed-purple?style=flat-square)](./.agents/skills)

An end-to-end, agent-ready video generation workspace built for **Google Antigravity**. Connect this repository to Antigravity to instruct the AI agent from desktop or mobile—give it a story, topic, or sample clip, and let it script, animate, transcribe, mix audio, and render complete MP4 videos into `rendered-videos/`.

---

## ✨ Key Capabilities

- **Story-to-Video Orchestration (`story-video-director`)**: Turn a raw story or prompt into a timed beat breakdown, visual composition, narration/captions, and final rendered MP4.
- **HTML/CSS/WebGL Video Rendering (`hyperframes`)**: Build and render frame-accurate motion graphics, explainers, slideshows, and 3D scenes locally using Chrome + FFmpeg.
- **Cartoon 3D Story Shorts (`cartoon-3d-short`)**: Produce 55–70s vertical animated shorts featuring 2D bean-head characters in a 3D Three.js world.
- **Curiosity-Loop 3D Shorts (`zackd-director`)**: Structure fast-paced, Zack D Films-style 3D explainer shorts with 2–4s cuts, impact zooms, and transitions.
- **Speech-to-Text & Subtitles (`whisper`)**: Generate `.srt`, `.vtt`, and word-level `.json` timestamps in Hindi, English, and 90+ languages using OpenAI Whisper.
- **Media Processing & Mastering (`ffmpeg`)**: Inspect, trim, concatenate, mix BGM/SFX, burn styled subtitles, and encode YouTube-ready H.264/AAC MP4s.

---

## 🔄 Production Pipeline

```text
  User Story / Topic / Sample (video-samples/)
        │
        ▼
  1. Beat & Script Breakdown (story-video-director / zackd-director / cartoon-3d-short)
        │
        ▼
  2. Visual Composition & Frame QA (hyperframes lint -> check -> snapshot)
        │
        ▼
  3. Transcription & Word Timings (whisper -> .srt / .json)
        │
        ▼
  4. Render, Audio Mix & Subtitle Burn (hyperframes render + ffmpeg)
        │
        ▼
  Final Video Output (rendered-videos/<name>.mp4)
```

---

## 📁 Workspace Structure

| Path | Purpose |
| :--- | :--- |
| `.agents/skills/` | All 14 installed Antigravity skills (`SKILL.md` + scripts, templates, references). |
| `hyperframes/` | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) source repository & packages. |
| `ffmpeg/` | FFmpeg helper scripts, concat manifests, and filter presets. |
| `whisper/` | OpenAI Whisper workspace (`whisper/.venv/` for local Python env, `whisper/output/` for transcripts). |
| `video-samples/` | Input sample videos, reference clips, and audio tracks. |
| `rendered-videos/` | Final completed MP4 renders ready for publishing. |

---

## 🧠 Installed Agent Skills (`.agents/skills/`)

| Skill | Description |
| :--- | :--- |
| `story-video-director` | Unified end-to-end story-to-video orchestrator combining all workspace tools. |
| `hyperframes` | Core HTML-to-video composition contract, motion rules, and rendering workflow. |
| `hyperframes-cli` | CLI commands for linting, checking, snapshotting, previewing, and rendering. |
| `hyperframes-registry` | 450+ reusable transitions, overlays, kinetic typography, charts, and 3D blocks. |
| `zackd-director` | Curiosity-loop 3D animated short pipeline (supports MuAPI or local HyperFrames). |
| `cartoon-3d-short` | Vertical Three.js + 2D cartoon character story short pipeline. |
| `ffmpeg` | Media inspection (`ffprobe`), transcoding, muxing, trimming, and subtitle burning. |
| `whisper` | Local speech-to-text transcription and timestamped caption generation. |
| `media-use` | Audio mixing, TTS, transcripts, cutouts, and color grading helpers. |
| `remotion-to-hyperframes` | Port Remotion / Three.js / Canvas / Lottie compositions into HyperFrames. |
| `reverse-any-video` | Rebuild any reference video into an editable HyperFrames project. |
| `style-sampling` | Produce new episodes matching proven explainer and 3D video styles. |
| `slideshow` | Interactive live presentation decks with speaker notes. |
| `figma` | Import Figma designs, brand tokens, and assets into HyperFrames. |

---

## 🛠️ Prerequisites & Local Setup

1. **Node.js `22.19+`** (verified on `v24.15.0`)
2. **Python `3.12+`**
3. **FFmpeg & FFprobe** installed and available on `PATH`:
   ```powershell
   winget install Gyan.FFmpeg
   ```
4. **OpenAI Whisper** (isolated in `whisper/.venv`):
   ```powershell
   python -m venv whisper\.venv
   .\whisper\.venv\Scripts\pip.exe install openai-whisper
   ```
5. **HyperFrames Verification**:
   ```powershell
   node ".agents/skills/hyperframes/scripts/plugin-cli.mjs" doctor --json
   ```
6. *(Optional)* **MuAPI Key** for cloud 3D keyframe/motion generation in `zackd-director`:
   ```powershell
   $env:MUAPI_API_KEY = "sk-..."
   ```

---

## 🚀 Usage Examples

### Generate a Video from a Story (via Antigravity)
Simply prompt the agent with your story:
> *"Create a 60-second vertical explainer video about how black holes bend time, with Hindi captions, and render it to `rendered-videos/black-holes.mp4`."*

### Transcribe a Sample Video with Whisper
```powershell
.\whisper\.venv\Scripts\whisper.exe "video-samples\sample.mp4" --model medium --output_format all --output_dir "whisper\output"
```

### Burn Subtitles & Master Final MP4 with FFmpeg
```powershell
ffmpeg -y -i "input.mp4" -vf "subtitles=whisper/output/sample.srt" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart "rendered-videos/final.mp4"
```

---

## 📄 License

Workspace configuration and orchestration skills are provided for personal and creative production. Individual upstream tools (`hyperframes`, `ffmpeg`, `openai-whisper`, `zackd-director`, `cartoon-3d-short`) remain subject to their respective repository licenses.
