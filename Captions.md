---

## **Captions**  
```markdown
# Captions ♾️

Automatic caption generation for all media uploads.

---

## How It Works
- Uses AI transcription (Whisper) to convert audio/video to text.
- Adds autonorms for formatting.
- Saves captions alongside deployment.

---

## Setup
1. Install Whisper/Gemini pipeline.
2. Link script in workflow:
```yaml
- name: Generate Captions
  run: bash scripts/captions_autonorm.sh