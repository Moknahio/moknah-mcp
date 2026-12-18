---
name: moknah-speech-to-text
description: Moknah Speech to Text and subtitles - transcribing audio or video, syncing your own text to audio (word alignment), bringing an SRT or VTT file, translating subtitles and burning them onto a video with a word highlight. Covers which steps are web-app only and which run through the REST API (file transcription), the WebSocket API (live transcription) or the MCP tool transcribe_audio, plus inputs, privacy, what costs credits, verification and common errors. Use when someone wants a transcript, subtitles or captions, timed text for audio, translated subtitles or a subtitled video from Moknah.
---

# Moknah Speech to Text and subtitles

Speech to Text is one web app tool with up to four chained steps. Start from
audio, from your own text, or from a subtitle file, then add the steps you need.

| Step | What it does | Charged |
| --- | --- | --- |
| Speech to text | Writes what is said, with the timing of every word | Per minute of audio |
| Sync my text | Times your exact text to the speech (word alignment) | Per minute of audio |
| My subtitle file | Bring an SRT or VTT file to translate or burn it | Free |
| Translate | Same subtitles and timing in another language | By the length of the subtitles |
| Burn onto video | Draws the subtitles on the video with a word-by-word highlight | Free |

Never quote a rate from memory. Live values:
https://moknah.io/docs/md/pricing/index.md and
https://moknah.io/docs/md/limits/index.md (or the MCP tools `get_pricing_info`
and `get_usage_limits`).

## Where each step runs

| Step | Web app | REST API | WebSocket API | MCP |
| --- | --- | --- | --- | --- |
| Transcribe a file | yes | `POST /api/v1/stt/submit/` | - | `transcribe_audio` |
| Transcribe live audio | - | - | `wss://moknah.io/api/v1/stt/ws/` | - |
| Sync my text | yes | - | - | - |
| My subtitle file | yes | - | - | - |
| Translate subtitles | yes | - | - | - |
| Burn onto video | yes | - | - | - |

Sync my text, subtitle translation and burning have no public API endpoint.
Do not offer to run them through the API or MCP; send the user to the web app.
For a spoken version in another language, that is Dubbing, not subtitles.

## Which start to choose (web app)

- **Speech to text** - you only have the audio or video.
- **Sync my text** - you already have the exact text (a script, a book
  chapter) and need precise timing with no transcription mistakes. The text
  must match what is said, word for word; a different text gives poor timing.
- **My subtitle file** - the subtitles are ready and you only want to translate
  or burn them. This start is free.

## Web app job

1. Open **Speech to Text**, click **New**.
2. Under **Start with**, pick Speech to text, Sync my text or My subtitle file.
3. Switch on **Translate** (pick a language) and **Burn onto video** if wanted.
4. Upload the file. Video formats: MP4, MOV, MKV, WEBM, AVI, M4V; the speech is
   read from the sound track.
5. Line style: **Standard** splits at natural pauses; **Word level** gives short
   lines of 1 to 12 words, for short-form video.
6. Choose the exact spoken language and region (for example Arabic (Jordan) or
   English (United Kingdom)) - it makes a real difference to accuracy. Check
   the summary and click **Start**.

The job page updates while it works; longer audio takes longer, sometimes a few
minutes. When ready: preview, copy, or download the SRT.

Translation: turn it on at the start, or later from **Translations** on the job
page. The estimate is shown first; it is charged when it starts, by the real
length of the subtitles. Review the lines next to the original and save fixes -
the edits are used for the download and for burning. Each language has its own
SRT, and more languages can be added later.

Burning: choose the video (it plays from the device and is uploaded only when
you burn), pick the original or a translation, start from a preset and adjust
highlight, font, colors, size, words per line, outline, shadow, background bar
and position with the live preview. Burn, wait, download. Burning is free and
can be repeated with a new style.

## Privacy

The uploaded video and the subtitled copy are deleted right after use, or after
10 minutes at most. Tell the user to download the result in time; the
subtitled video is not stored. The SRT files stay with the job.

## REST API: transcribe a file

Needs an API key whose allowed services include `stt`.

1. `POST https://moknah.io/api/v1/stt/submit/` as `multipart/form-data`:
   `audio` (file, required, at most 50 MB), `language` (default `ar-SA`, e.g.
   `ar-JO`, `ar-EG`, `en-US`), `output_format` (`json` default, or `srt`).
   Answer: `202` with `job_id`.
2. Poll `GET https://moknah.io/api/v1/stt/status/{job_id}/` every few seconds,
   with the same key. `queued` / `processing` come back as JSON.
3. Finished with `json`: read `result.subtitles` (each `start_time`, `end_time`,
   `text`, times as `HH:MM:SS,mmm`). Finished with `srt`: the body is the SRT
   file itself (`text/plain`), not JSON - check status and `Content-Type`
   before parsing.

The API takes audio files; extract the sound track from a video first. Credits
for the whole file are taken when the job is accepted; a failed job is refunded
automatically.

## WebSocket API: live transcription

`wss://moknah.io/api/v1/stt/ws/`, key with `stt_ws` access, sent as
`Authorization: Bearer` or `?api_key=`. Optional `language` (default `ar-JO`)
and `hints`. Send raw PCM only: 16,000 Hz, 16-bit signed little-endian, mono,
small frames (about 100 ms). No MP3/M4A/WAV headers. You receive `partial`
results and `final` results with word timings. End with `{"command": "stop"}`.
Billed by the audio you send (not by connection time), with a prepaid meter one
minute of audio at a time; the unused part of the last minute is returned. If
credits run out mid-stream you get an error frame and close code `4002`. One open stream per account. Full detail:
https://moknah.io/docs/md/api/stt-stream.md

## MCP: `transcribe_audio`

Arguments: `filename` (extension sets the type: mp3, wav, m4a, aac, ogg),
`file_base64` (max 50 MB), optional `title`, `description`, `language`
(default `ar-JO`), `confirm_spend`. It needs a plan that includes Audio Studio.

1. Call without `confirm_spend` - free, returns `duration_seconds` and the
   credit `estimate`.
2. Show the estimate, get the user's clear yes, re-call with the same file and
   `confirm_spend=true`. It returns a `job_ref`.
3. Poll `get_job(job_ref)` until it is terminal, then `get_job_result` for the
   transcript file's URL.

Transcription only - no sync, translation or burning over MCP.

## Common errors

| Error | Meaning and fix |
| --- | --- |
| `400 INVALID_REQUEST` | Field missing or invalid, or file over 50 MB |
| `400 INVALID_AUDIO` | Not readable as audio; send MP3, WAV or M4A |
| `401 authentication_failed` | Key missing, invalid, inactive, or IP not allowed |
| `402 INSUFFICIENT_CREDITS` | Balance does not cover the file; top up |
| `403` flat `detail` | Key's allowed services lack `stt` (or `stt_ws`) |
| `404 JOB_NOT_FOUND` | Wrong `job_id`, or polled with a different key |
| `429 RATE_LIMIT_EXCEEDED` | No `Retry-After` header here: back off 1, 2, 4, 8 s, then retry |
| `500 JOB_FAILED` | Job failed, credits refunded; resubmit, check the file |
| WS close `4002` | Auth failed or no credits to start / continue |
| WS close `4009` | Audio frame over 256,000 bytes; send ~100 ms frames |
| WS close `4290` | Another STT stream of the account is open |
| MCP `INVALID_INPUT` | Unsupported extension, empty or unreadable audio |

All codes: https://moknah.io/docs/md/errors/index.md

Accuracy drops with background music and overlapping speakers. If a transcript
looks wrong, first check that the language and region match the speech.

## Verify before you say it is done

- REST: the status call returned `200` with `"status": "completed"` and a
  non-empty `result.subtitles`, or (for `srt`) a `text/plain` SRT body.
- MCP: `get_job` is terminal with status `completed` and `get_job_result`
  returns a URL.
- WebSocket: `final` frames arrived and the stream closed with `1000`.
- Web app: the subtitle preview shows on the job page; for a burned video, the
  user has downloaded it and it plays with subtitles (it is deleted within 10
  minutes).

If a check has not passed, say what happened instead.

## Sources

- https://moknah.io/docs/md/products/speech-to-text.md
- https://moknah.io/docs/md/workflows/subtitles.md
- https://moknah.io/docs/md/api/stt-transcribe.md
- https://moknah.io/docs/md/api/stt-stream.md
- https://moknah.io/docs/md/mcp/tools.md
- Index and search: https://moknah.io/llms.txt,
  https://moknah.io/llms-full.txt,
  https://moknah.io/docs/search.json?q=subtitles
