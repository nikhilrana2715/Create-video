---
name: ffmpeg
description: >-
  Video processing, transcoding, audio/video muxing, subtitle burning, trimming,
  concatenation, and frame extraction using FFmpeg and FFprobe in this workspace.
  Use when preparing assets in video-samples/, post-processing renders, or
  generating final videos in rendered-videos/.
---

# FFmpeg Video Processing Skill

Use `ffmpeg` and `ffprobe` (installed system-wide via Winget, v9.0.2-full_build) for all media inspection, conversion, trimming, muxing, and final encoding tasks.

## Workspace Directories

- `video-samples/` — Input sample videos, audio, and reference clips provided by the user.
- `rendered-videos/` — Final completed video renders (MP4, H.264/AAC unless specified otherwise).
- `ffmpeg/` — FFmpeg helper scripts and filter presets.

## Common Workflows

### 1. Inspect Media (`ffprobe`)
```powershell
ffprobe -v quiet -print_format json -show_format -show_streams "video-samples/input.mp4"
```

### 2. Re-encode to Standard Web/YouTube MP4 (1080p, H.264 + AAC)
```powershell
ffmpeg -y -i "input.mp4" -c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart "rendered-videos/output.mp4"
```

### 3. Extract Audio for Whisper Transcription (16 kHz mono WAV)
```powershell
ffmpeg -y -i "video-samples/input.mp4" -vn -acodec pcm_s16le -ar 16000 -ac 1 "whisper/audio.wav"
```

### 4. Burn Subtitles (`.srt`) into Video
```powershell
ffmpeg -y -i "input.mp4" -vf "subtitles=whisper/subtitles.srt:force_style='FontSize=24,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2'" -c:a copy "rendered-videos/output_subtitled.mp4"
```

### 5. Trim / Cut a Clip (Fast Keyframe-Accurate or Re-encoded)
```powershell
ffmpeg -y -ss 00:00:05 -to 00:00:25 -i "video-samples/input.mp4" -c:v libx264 -crf 18 -c:a aac "rendered-videos/clip.mp4"
```

### 6. Concatenate Multiple Clips (Same Resolution & Codec)
Create `ffmpeg/concat.txt` with lines `file '../path/to/clip1.mp4'`, then run:
```powershell
ffmpeg -y -f concat -safe 0 -i "ffmpeg/concat.txt" -c copy "rendered-videos/merged.mp4"
```

### 7. Replace or Mix Audio Track
```powershell
ffmpeg -y -i "video.mp4" -i "audio.mp3" -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 -shortest "rendered-videos/muxed.mp4"
```
