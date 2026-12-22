# call-copilot

Client-call workflow for consultants and helping professions: **Prep → Capture → Recap → Follow-up → Results**.

- Pre-call brief from calendar, chat history, email and public profiles
- Transcription: Zoom cloud recordings, audio files (Whisper API or local), VTT/SRT
- Client recap from platform notes + internal CRM note
- Follow-up draft with pre-send guard (right person, no placeholders, no AI tells)
- Progress report and next-session agenda
- Niche presets: coach, psychologist/therapist, realtor, lawyer/accountant, financial advisor, consultant

Plugin directory edition: instructions only, no bundled code. Transcription, Zoom download and the pre-send guard are described step by step in `skills/call-copilot/references/procedures.md` and run with Claude's built-in tools. The edition with optional Python helpers lives in [plugins/call-copilot](../../plugins/call-copilot).

Start with `skills/call-copilot/SKILL.md`. Optional config: `skills/call-copilot/templates/config.example.md`. Full example: [examples/coach-session](../../examples/coach-session).

License: MIT, see `LICENSE.txt`.

Install from this repository's marketplace (edition with optional helpers):

```
/plugin install call-copilot --marketplace darautomation/consulting-skills
```
