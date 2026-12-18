---
name: moknah-api
description: Integrating the Moknah (moknah.io) REST and WebSocket API as a developer - base URLs, bearer-key authentication and key permissions, every public endpoint with its method and path (voices, text to speech, streaming speech, speech to text submit/status and streaming, key info, logs, statistics), the Article to Speech callback API, error formats, rate limits and concurrency, retries, and how to confirm a call worked. Use when writing or debugging code that calls the Moknah API, choosing between REST and streaming, or handling a Moknah API error or close code.
---

# Moknah API

Read the endpoint page before you write code. Never invent an endpoint, a
field or a default. Never quote a price or a limit from memory: live values are
at `https://moknah.io/docs/md/pricing/index.md` and
`https://moknah.io/docs/md/limits/index.md`.

Start page: `https://moknah.io/docs/md/api/overview.md`.

## Base URLs

| Use | Base URL |
| --- | --- |
| REST | `https://moknah.io/api/v1/` |
| WebSocket | `wss://moknah.io/api/v1/` |
| Article to Speech callback API | `https://api.moknah.io/process-text` |

All REST paths end with a slash. Include it.

## Authentication

Every REST request and every WebSocket handshake:

```http
Authorization: Bearer YOUR_API_KEY
```

- Keys start with `mk_`. Create one in the dashboard: **API**, **Manage API
  Keys**, **New Key**. API access must be in the plan. The full key is shown
  once.
- Browsers cannot set WebSocket headers, so both WebSocket endpoints also
  accept `?api_key=YOUR_API_KEY`. Use it only from trusted code.
- A key carries: allowed services (`tts`, `tts_ws`, `stt`, `stt_ws`), one
  voice type (`standard` or `advanced`; make a second key for the other), an
  optional total credit limit (`0` = no cap), requests per minute, credits per
  minute, an optional IP allowlist and an optional expiry.
- Keep the key on your server. Never ship it in a web page, a mobile app or a
  public repository.

## Endpoints

| Method | Path | Purpose | Doc |
| --- | --- | --- | --- |
| POST | `/api/v1/voices/` | Voices the key can use (GET gets `405`) | `api/voices` |
| POST | `/api/v1/tts/generate/` | Text to speech, returns the audio file | `api/tts-generate` |
| WSS | `/api/v1/tts/ws/` | Streaming text to speech | `api/tts-stream` |
| POST | `/api/v1/stt/submit/` | Submit an audio file for transcription | `api/stt-transcribe` |
| GET | `/api/v1/stt/status/{job_id}/` | Poll a transcription job | `api/stt-transcribe` |
| WSS | `/api/v1/stt/ws/` | Streaming speech to text | `api/stt-stream` |
| POST | `https://api.moknah.io/process-text` | Article to audio and subtitles, sent to a callback | `api/article-to-speech` |
| GET | `/api/v1/key/info/` | The calling key | `api/key-and-usage` |
| GET | `/api/v1/logs/` | The key's recent requests | `api/key-and-usage` |
| GET | `/api/v1/statistics/` | The key's daily usage | `api/key-and-usage` |

Read a doc as `https://moknah.io/docs/md/<doc>.md`. There are no public REST
endpoints for Voice Cloning, Voice Changer, Dubbing, Translation, PDF to Word or
Audio Studio projects. The key info, logs and statistics endpoints are not in
the OpenAPI schema (`https://moknah.io/schema/`); their fields may change.

Request bodies: voices and text to speech take JSON; speech to text submit takes
`multipart/form-data`; WebSockets take JSON text frames (and raw binary audio
for speech to text).

## Endpoint essentials

- **Voices**: optional body `engine` (may only repeat the key's type) and
  `language` for names and badges (English fallback). Each item has
  `voice_id`, `voice_name`, `voice_sample_url`, `voice_fees`, `voice_badges`,
  `voice_engine`. Ids differ per account: always read them from here.
- **Generate speech**: `text` (1 to 1,500 characters) and `voice_id` required;
  optional `output_format` (default `mp3_44100_128`), `prerecording` (`1`
  Basic, `2` Arabic Tashkeel, `3` AI Poet; `2` and `3` Arabic only),
  `language`, `voice_settings`. Unknown `voice_settings` keys return `400`.
  Synchronous. One request per account at a time. Longer text: split at
  sentence boundaries and send the parts one after another, never in parallel.
- **Stream speech**: connect, send one `init` (`voice_id`, optional
  `output_format` default `pcm_24000`, no `wav_*`; Advanced
  engine voices stream only `pcm_*` or `mp3_*`), wait for
  `{"status": "ready"}`, send `{"type": "text", "data": "..."}` (at most 2,000
  characters, end chunks with sentence punctuation), send `{"type": "stop"}`,
  read binary frames until `{"type": "end_of_stream"}`. One stream per account.
- **Transcribe**: submit `audio` (at most 50 MB), optional `language`
  (default `ar-SA`) and `output_format` (`json` or `srt`); get `202` with a
  `job_id`; poll status every few seconds. With `srt`, a finished job returns
  the SRT file itself, not JSON: check status and `Content-Type` first.
- **Stream transcription**: send raw PCM only (16,000 Hz, 16-bit
  little-endian, mono, small frames such as 100 ms); query `language` (default
  `ar-JO`) and `hints`; receive `partial` and `final` messages; end with
  `{"command": "stop"}`. Billed by the audio you send (not by how long the
  connection stays open), prepaid one minute of audio at a time; the unused
  part of the last minute is returned. If credits run out mid-stream you get
  an `{"error": ...}` frame and close code `4002`.
- **Article to Speech**: uses the **company API key**, not a dashboard key.
  Body: `text` and `postData` (`name`, `articleId`, `voiceId`, `callbackURL`
  required; `preprocessType`, `language`, `regenerate` optional). Answers `202`
  with plain text; the MP3 and SRT URLs arrive at `callbackURL`. `articleId` is
  the idempotency key. Verify the callback's HMAC-SHA256 `signature` as the
  doc shows. A callback with `audioFile` or `srtFile` `null` is a failure.

## Errors

REST errors from endpoint logic:

```json
{"success": false, "error": {"code": "...", "message": "...", "details": {}}}
```

Flat exceptions: `401 authentication_failed`, `403` with `detail` (key lacks the
service), `405 method_not_allowed`. WebSocket errors are `{"error": "..."}`
frames or close codes (`1000` normal, `3011` speech generation failed, `4001`
no key, `4002` auth failed or no credits (speech stream: at connect only), `4009` speech to text frame over
256,000 bytes, `4290` a stream of that service is already open). Article to
Speech errors are `{"code": "...", "error": "..."}`, except `429`, which is
plain text.

| Status | Retry? | Action |
| --- | --- | --- |
| 400, 422 | No | Fix the request. `error.details` names the field. |
| 401, 403 | No | Fix the key or its allowed services. |
| 402 | No | `INSUFFICIENT_CREDITS`: top up. `CREDIT_LIMIT_EXCEEDED`: raise the key's cap. |
| 404, 405 | No | Fix the URL, id or method. |
| 409 (Article to Speech) | Later | Wait for the callback. |
| 429 | Yes | Wait `Retry-After`, else back off 1, 2, 4, 8 seconds. |
| 500 | Yes | Back off; report `error.details.request_id` to support@moknah.io if it persists. |

`429 CONCURRENT_REQUEST` means another text to speech REST request of the
account is still running. `429 RATE_LIMIT_EXCEEDED` means requests or credits
per minute were exceeded. Per-minute limits are counted per account across all
its keys. After an unexpected stream disconnect, wait about 15 seconds before
reconnecting. Every code: `https://moknah.io/docs/md/errors/index.md`.

## Credits

Every generation is charged in credits; listing voices and the key endpoints
are free. Text to speech depends on characters, the `prerecording` rate, the
voice fee and the mode or engine multiplier. Speech to text is per minute of
audio. Give each integration its own key with a credit limit so a bug cannot
spend the whole balance.

## Worked example (from the docs)

```python
import requests

API = "https://moknah.io/api/v1"
HEADERS = {"Authorization": "Bearer YOUR_API_KEY"}

voices = requests.post(f"{API}/voices/", headers=HEADERS).json()
voice_id = voices[0]["voice_id"]

response = requests.post(
    f"{API}/tts/generate/",
    headers=HEADERS,
    json={"text": "مرحبا بك في منصة مكنة", "voice_id": voice_id, "language": "ar"},
)
if response.status_code == 200:
    with open("speech.mp3", "wb") as f:
        f.write(response.content)
else:
    print(response.status_code, response.json())
```

A production client with retries is in
`https://moknah.io/docs/md/workflows/tts-integration.md`; a voice agent that
joins both streams is in
`https://moknah.io/docs/md/workflows/realtime-voice-agent.md`.

## Verify before you say it is done

- Key: `GET /api/v1/key/info/` returns `status` `active`.
- Voice: the `voice_id` came from `POST /api/v1/voices/`.
- Text to speech: status `200` and a `Content-Type` starting with `audio/`.
- Speech stream: `{"status": "ready"}`, binary audio, then `end_of_stream`, and
  NO `{"error": ...}` frame on the way. If credits run out mid-stream the
  server sends an error frame, stops, and still sends `end_of_stream`: the
  audio is then incomplete, so say so.
- Transcription: the status call returns `"status": "completed"` with
  `result.subtitles` (or the SRT file).
- Article to Speech: the callback arrived with a valid signature and non-null
  file URLs.

If the check has not passed, say what happened instead.

Search the docs: `https://moknah.io/docs/search.json?q=...`. Everything in
one file: `https://moknah.io/llms-full.txt`.
