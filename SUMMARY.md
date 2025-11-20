# AI Video Editing Agent - Implementation Summary

## Quick Overview
Build a local AI agent on Mac M4 Max to auto-edit streams into social-ready content with captions, music, and voiceover—no face required.

---

## Core Tools Stack

### Video Editing
- **DaVinci Resolve** (Free/$295): Best choice—GPU-accelerated, Python/Node scriptable, Apple Silicon optimized
- **ffmpeg + VideoToolBox** (Free): Hardware-accelerated CLI for transcoding, clipping, format conversion

### AI Captions
- **Whisper.cpp** (Free): Apple Silicon optimized speech-to-text, up to 2x real-time processing
- **SubtitleEdit** (Free): Auto-sync, styling, batch processing for captions

### AI Speech/Voiceover
- **macOS built-in TTS** (Free): High-quality Siri voices, fully scriptable
- **E2-TTS** (Free): Advanced voice cloning for natural commentary

### Music
- **Epidemic Sound/Artlist** ($10-25/mo): Royalty-free libraries with API
- **FreeSound API** (Free): Open source, API-accessible for automation

### Highlight Detection
- **Electric Sheep** (Commercial): Auto-detects stream highlights
- **Custom LLaVA/MLX models** (Free): DIY highlight detection with Python

---

## Automated Pipeline Workflow

1. **Input**: Raw stream files → input folder
2. **Highlight Detection**: AI extracts best moments
3. **Transcoding**: ffmpeg clips/converts to social formats (9:16, 16:9, 1:1)
4. **Captions**: Whisper.cpp generates + auto-syncs subtitles
5. **Music**: API pulls royalty-free tracks, auto-levels volume
6. **Voiceover**: TTS adds commentary if needed
7. **Export**: Output TikTok/Instagram/YouTube ready files + thumbnails
8. **Publish**: Push to social platforms or storage

---

## Quick Start Installation

```bash
# Install core tools
brew install ffmpeg python node
pip install whisper-ctranslate2 ffsubsync
npm install --global sharp ffmpeg-static

# Optional: Advanced TTS
pip install mlx e2-tts

# GUI editors
brew install --cask davinci-resolve
```

---

## M4 Max Performance

- **4K Export**: 2x faster than previous M-series, 10-20 min highlight = few minutes
- **Whisper STT**: Up to 2x real-time (30 min audio = ~15 min processing)
- **VideoToolBox**: Hardware-accelerated, smooth 4K editing
- **TTS**: Near real-time for 10 min commentary

---

## Cost Breakdown

| Tool | Cost |
|------|------|
| ffmpeg + VideoToolBox | Free |
| DaVinci Resolve (Free/Studio) | Free / $295 one-time |
| Whisper.cpp / E2-TTS | Free |
| Descript / Electric Sheep | $15-45/mo |
| Music (Epidemic/Artlist) | $10-25/mo |
| Music (FreeSound) | Free |

**Budget-Friendly Setup**: $0-10/mo (all open source + free music)
**Pro Setup**: ~$50/mo + $295 one-time for DaVinci Studio

---

## Recommended Stack for Your Use Case

### Indie Creator Budget Stack (Mostly Free):
- **Editing**: DaVinci Resolve (Free) + ffmpeg
- **Captions**: Whisper.cpp + SubtitleEdit
- **Voice**: macOS built-in TTS
- **Music**: FreeSound API
- **Highlight**: Custom Python script with LLaVA

### Total Cost: $0-10/mo

### Pro Stack (Better Automation):
- **Editing**: DaVinci Resolve Studio + ffmpeg
- **Captions**: Whisper.cpp + SubtitleEdit
- **Voice**: E2-TTS (voice cloning)
- **Music**: Epidemic Sound
- **Highlight**: Electric Sheep

### Total Cost: ~$50/mo + $295 one-time

---

## Next Steps

1. Install core tools (ffmpeg, Python, Whisper)
2. Test manual workflow with one stream clip
3. Build Python automation scripts
4. Set up batch processing pipeline
5. Integrate music API
6. Add social media export automation

---

## Key Advantages for M4 Max

- Hardware-accelerated video processing (VideoToolBox)
- Local AI inference (no cloud costs for STT/TTS)
- 2x faster than previous M-series
- High Starlink bandwidth for music API + cloud backups
- Can handle 4K editing + real-time AI processing simultaneously
