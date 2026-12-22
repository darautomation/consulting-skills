# Stage 2. Capture: recording → transcript

Goal: a clean, speaker-labelled text file next to the recording, ready for stage 3.

## Choose the source (best first)

1. **Platform notes** written during the call (Zoom Notes / AI Companion, Otter, Fireflies, tl;dv, Google Meet notes, Teams recap). Save them as `notes.txt`. They become the client recap in stage 3.
2. **Platform transcript** (Zoom cloud VTT, Teams/Meet VTT). Convert with procedure A in `procedures.md`.
3. **Audio/video file** without transcript. Transcribe with procedure B in `procedures.md`.
4. **Zoom cloud recordings** in bulk: procedure C in `procedures.md` (needs a Zoom Server-to-Server OAuth app). Creates one folder per meeting with `transcript.txt`, `ai_summary.txt` when Zoom produced one, and `meta.json`.

## Folder convention

```
calls/2026-03-14_anna-k/
  meta.json        # date, topic, duration, participants, recording link
  notes.txt        # platform notes (client-facing source)
  transcript.txt   # full text (internal source)
  ai_summary.txt   # long platform summary (internal only)
```

## Transcription settings that matter

- Language: set it explicitly (`ru`, `en`, `de`). Auto-detect fails on short or mixed calls.
- Long calls: split into 10-minute chunks so a failed chunk loses 10 minutes, not the call.
- Silence: Whisper invents text on silent audio ("Thank you for watching!", "Subtitles by..."). Skip silent chunks and drops known hallucination lines. Still skim the start and end.
- Names and jargon: put them in the transcription prompt (Anna, Kowalski, ETF, mortgage pre-approval) to bias spelling.

## Privacy

Before uploading audio to any API, check `references/privacy-consent.md`. For therapy, medical and legal calls prefer a local Whisper server (for example `http://localhost:8000/v1`) so audio never leaves the machine.
