# video-learn

Turn YouTube videos into structured knowledge for AI agents. Download, transcribe, and distill expert content into reusable skill files or reference documents.

## Requirements

- `yt-dlp` (brew install yt-dlp)
- `ffmpeg` (brew install ffmpeg) - for audio extraction
- OpenAI API key (for Whisper transcription)

## Usage

### Basic: Transcribe a video
```bash
video-learn https://www.youtube.com/watch?v=VIDEO_ID
```

### Create a skill from video(s)
```bash
video-learn --skill "python-async" https://www.youtube.com/watch?v=VIDEO_ID
```

### Create a reference document
```bash
video-learn --reference https://www.youtube.com/watch?v=VIDEO_ID -o expert-guide.md
```

### Batch process a playlist or channel
```bash
video-learn --skill "react-patterns" "https://www.youtube.com/playlist?list=PLAYLIST_ID"
```

## Options

| Flag | Description |
|------|-------------|
| `--skill NAME` | Generate a SKILL.md in `~/.clawdbot/skills/NAME/` |
| `--reference` | Generate a reference markdown doc (default) |
| `-o, --output PATH` | Output file path |
| `--transcript-only` | Just output raw transcript |
| `--summary` | Add executive summary |
| `--chapters` | Preserve video chapters as sections |
| `--visual` | Extract and analyze key frames (great for code/diagrams) |
| `--frame-interval N` | Seconds between frame captures (default: 30) |
| `--max-videos N` | Limit videos from playlist (default: 10) |

## How It Works

1. **Download**: Uses yt-dlp to fetch audio (m4a/mp3)
2. **Transcribe**: Sends to OpenAI Whisper API
3. **Visual Analysis** (optional): Extracts key frames, analyzes with GPT-4 Vision
4. **Structure**: LLM extracts key concepts, examples, and actionable advice
5. **Format**: Outputs as SKILL.md or reference doc

## Examples

### Learn from a coding tutorial
```bash
video-learn --skill "fastapi-basics" "https://youtube.com/watch?v=..."
```
Creates `~/.clawdbot/skills/fastapi-basics/SKILL.md` with structured knowledge.

### Include visual analysis (code on screen, diagrams)
```bash
video-learn --skill "react-hooks" --visual --frame-interval 20 "https://youtube.com/watch?v=..."
```
Extracts frames every 20 seconds and describes what's shown (code, diagrams, etc.).

### Create study notes from a lecture
```bash
video-learn --reference --summary "https://youtube.com/watch?v=..." -o lecture-notes.md
```

### Process multiple expert interviews
```bash
video-learn --skill "startup-advice" \
  "https://youtube.com/watch?v=VIDEO1" \
  "https://youtube.com/watch?v=VIDEO2" \
  "https://youtube.com/watch?v=VIDEO3"
```

## Output Format

Generated skills include:
- **Description**: What the skill covers
- **Key Concepts**: Main ideas and terminology
- **Techniques**: Actionable methods and patterns
- **Examples**: Code snippets or concrete examples from the video
- **Common Mistakes**: Pitfalls mentioned by the expert
- **References**: Source video links and timestamps

## Notes

- Long videos (>1hr) are split into chunks for transcription
- Whisper API has a 25MB file limit; audio is compressed if needed
- Cost: ~$0.006/minute of audio for Whisper
- Structuring uses your configured LLM (adds ~$0.01-0.10 depending on length)
- Visual analysis: ~$0.01-0.02 per frame analyzed (max 20 frames by default)
- For coding tutorials, `--visual` significantly improves code extraction accuracy
