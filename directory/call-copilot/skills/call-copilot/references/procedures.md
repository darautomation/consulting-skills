# Procedures (no bundled code)

This edition of the skill ships without scripts. Each procedure below is done by Claude with its built-in tools: Read and Write for files, Bash for `ffmpeg` and `curl` when they are installed. Show the user any command before it sends audio or data outside the machine.

## A. VTT or SRT → clean transcript

Input: a `.vtt` or `.srt` file from Zoom, Teams or Meet. Output: `transcript.txt` next to it.

1. Read the file. Skip the `WEBVTT` header, `NOTE`, `STYLE`, `Kind:` and `Language:` lines, empty lines and lines that are only a cue number.
2. A timing line (`00:12:31.040 --> 00:12:35.200` or `12:31,040 --> ...`) sets the current time. Keep minutes and seconds of the start.
3. Speaker: take it from a `<v Name>` voice tag, or from a `Name: text` prefix (ignore prefixes that start with `http`). Strip all other `<...>` tags.
4. Merge consecutive cues of the same speaker into one paragraph. Start each new speaker paragraph with `[mm:ss] Name: `. Drop a cue that exactly repeats the end of the paragraph (rolling captions repeat lines).
5. Separate paragraphs with one empty line. Write `transcript.txt` and report its length in characters.
6. If the user asks for no timestamps, omit the `[mm:ss]` markers.

## B. Audio or video → transcript (Whisper-compatible API)

Use only after the consent check in `privacy-consent.md`. For therapy, medical and legal calls prefer a local Whisper server so audio never leaves the machine.

1. Ask which endpoint to use: a local server (for example `http://localhost:8000/v1`) or a hosted OpenAI-compatible one (Groq, OpenAI). The API key must come from an environment variable the user already set (`WHISPER_API_KEY`, `GROQ_API_KEY` or `OPENAI_API_KEY`). Never write a key into a file or into the chat.
2. Set the language explicitly (`en`, `ru`, `de`). Auto-detect fails on short or mixed calls. Collect names and jargon from the calendar event or notes for the `prompt` field to bias spelling.
3. Files under 20 MB and under 15 minutes go in one request:
   `curl -s "$BASE/audio/transcriptions" -H "Authorization: Bearer $KEY" -F file=@call.m4a -F model=$MODEL -F language=en -F temperature=0 -F response_format=json -F prompt="Anna, ETF, mortgage"`
4. Longer files: with `ffmpeg` split into 10-minute mono 16 kHz chunks:
   `ffmpeg -i call.mp4 -vn -ac 1 -ar 16000 -c:a aac -b:a 48k -f segment -segment_time 600 chunk_%03d.m4a`
   A failed chunk then loses 10 minutes, not the whole call. Without `ffmpeg`, tell the user the file is too large to send in one piece.
5. Before sending a chunk, check its loudness with `ffmpeg -i chunk.m4a -af volumedetect -f null -` and skip chunks with mean volume below about -55 dB: Whisper invents text on silence.
6. On HTTP 429 or 5xx wait and retry, doubling the pause (5, 10, 20 s), at most 5 attempts. Any other error: stop and show it.
7. Clean the text: drop sentences that are known Whisper hallucinations, such as "thank you for watching", "subtitles by", "please subscribe", "amara.org", "продолжение следует", "спасибо за просмотр", "редактор субтитров". Join chunks in order with an empty line between them.
8. Write `transcript.txt`, delete the temporary chunks, skim the first and last minute of text for leftovers.

## C. Zoom cloud recordings in bulk

Needs a Zoom Server-to-Server OAuth app created by the user (marketplace.zoom.us, Develop, Build App) with scopes `cloud_recording:read:list_user_recordings:admin`, `cloud_recording:read:recording:admin`, `meeting:read:summary:admin`, and the variables `ZOOM_ACCOUNT_ID`, `ZOOM_CLIENT_ID`, `ZOOM_CLIENT_SECRET` set in the environment.

1. Token: `POST https://zoom.us/oauth/token?grant_type=account_credentials&account_id=$ZOOM_ACCOUNT_ID` with Basic auth `client_id:client_secret`. Use the `access_token` from the answer as a Bearer token.
2. List recordings: `GET https://api.zoom.us/v2/users/me/recordings?from=YYYY-MM-DD&to=YYYY-MM-DD&page_size=100`, follow `next_page_token` until it is empty.
3. For each meeting create `calls/{YYYY-MM-DD_HHMM}_{topic-slug}/`. Skip the folder if `meta.json` already exists there.
4. If `recording_files` has a file with `file_type` `TRANSCRIPT`, download its `download_url` with the Bearer token to `transcript.vtt` and run procedure A on it. If there is no transcript and the user wants it, download the `M4A` file as `audio.m4a` for procedure B.
5. Summary: `GET https://api.zoom.us/v2/meetings/{uuid}/meeting_summary` (double URL-encode a uuid that starts with `/` or contains `//`). Save the overview and per-topic details to `ai_summary.txt`. It is an internal source, not the client recap.
6. Write `meta.json` with topic, start time, duration, share link, whether a transcript and a summary exist, and the Zoom uuid. Report how many meetings were found and how many folders are new.

## D. Pre-send guard (wrong person, placeholders, AI tells)

Run on every outgoing draft. Any failed check blocks the draft: fix it or report it to the consultant, never send around it.

1. **Recipient present.** The recipient's first name appears in the source notes or the draft. Compare in lower case and also in Latin transliteration, allow grammatical endings (Anna, Anny, Анне, Annu).
2. **No other client.** None of the names from the consultant's client list (if provided), other than the recipient, appear in the draft. No other client's numbers or story.
3. **No placeholders.** Nothing like `{...}`, `<name>`, `TODO`, `XXX`, `[insert ...]`.
4. **No AI tells or banned phrases:** "hope this finds you well", "hope you're well", "feel free to reach out", "don't hesitate to", "I hope this helps", "delve", "in today's fast-paced world", "надеюсь, это было полезно", "не стесняйтесь обращаться", "важно отметить", long dashes, and the `banned_phrases` from the user's config.
5. **Length.** Above about 3500 characters for a messenger: propose splitting at paragraph boundaries.
6. Print the result as a short checklist (passed or failed per line) above the draft when asking the consultant for approval.
