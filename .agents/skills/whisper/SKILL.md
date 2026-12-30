---
name: whisper
description: >-
  Speech-to-text transcription, timestamped captions (.srt, .vtt, .json), and
  translation using OpenAI Whisper. Use when transcribing sample videos in
  video-samples/ or generating subtitles for rendered-videos/.
---

# OpenAI Whisper Transcription Skill

Use OpenAI Whisper (`openai-whisper`) installed in `whisper/.venv` (or global `whisper` CLI) to transcribe audio/video and generate timestamped subtitles.

## Workspace Paths

- Virtual environment: `whisper/.venv/Scripts/whisper.exe` (or `whisper/.venv/Scripts/python.exe -m whisper`)
- Input media: `video-samples/` (or extracted WAV in `whisper/`)
- Output transcripts & subtitles: `whisper/output/`

## Common Commands

### 1. Transcribe Video/Audio to SRT Subtitles (Auto Language)
```powershell
.\whisper\.venv\Scripts\whisper.exe "video-samples\input.mp4" --model medium --output_format all --output_dir "whisper\output"
```

### 2. Transcribe Hindi or English Explicitly
```powershell
# Hindi
.\whisper\.venv\Scripts\whisper.exe "video-samples\input.mp4" --model medium --language Hindi --output_format srt --output_dir "whisper\output"

# English
.\whisper\.venv\Scripts\whisper.exe "video-samples\input.mp4" --model base --language English --output_format srt --output_dir "whisper\output"
```

### 3. Translate Non-English Speech to English Subtitles
```powershell
.\whisper\.venv\Scripts\whisper.exe "video-samples\input.mp4" --model medium --task translate --output_format srt --output_dir "whisper\output"
```

### 4. Word-Level Timestamps (JSON)
```powershell
.\whisper\.venv\Scripts\whisper.exe "video-samples\input.mp4" --model small --word_timestamps True --output_format json --output_dir "whisper\output"
```

## Notes
- FFmpeg is required by Whisper to decode audio/video; FFmpeg v9.0.2 is already on `PATH`.
- Model sizes: `tiny`, `base`, `small`, `medium`, `large`, `turbo`. Use `base` or `small` for fast drafts on CPU, and `medium` or `turbo` for higher accuracy.
