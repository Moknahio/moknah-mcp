---
name: moknah-text-to-speech
description: Making speech from text with Moknah (moknah.io) in all three channels - the web app's Text to Speech page, the REST and WebSocket API, and the MCP tools (text_to_speech, list_voices, play_voice_sample, estimate_text_to_speech, get_job, get_job_result). Covers choosing a voice, the Standard engine modes (emotion, quality, studio) and the Advanced engine, emotion tags and [break_X] pauses, languages and Arabic text processing, output formats, what costs credits, the confirm-before-spending rule, how to check the result and the common errors. Use when a user wants a short text turned into audio, asks which voice or mode to use, or a clip sounds wrong.
---

# Moknah text to speech

Text to Speech turns a short text (up to 1,500 characters per clip) into an
audio clip. For books, long articles or anything longer, use Audio Studio
(see the `moknah-audiobook-production` skill).

Full reference: `https://moknah.io/docs/md/products/text-to-speech.md`.

## Rules

1. Never invent a voice id. Take it from the voice list of the channel you use.
2. Never quote a price, a multiplier or a limit from memory. Live values:
   `https://moknah.io/docs/md/pricing/index.md` and
   `https://moknah.io/docs/md/limits/index.md` (over MCP: `get_pricing_info`,
   `get_usage_limits`).
3. Show the cost and get the user's clear OK before anything that spends
   credits.

## Pick the channel

| Channel | Use it for | Where |
| --- | --- | --- |
| Web app | A person making a clip by hand | **Text to Speech** page |
| REST | One complete audio file per request | `POST https://moknah.io/api/v1/tts/generate/` |
| WebSocket | Audio that starts while text is still arriving (LLM output) | `wss://moknah.io/api/v1/tts/ws/` |
| MCP | An assistant acting for the signed-in user | `text_to_speech` tool, available on every plan |

For API details (auth, fields, errors) use the `moknah-api` skill.

## Web app steps

1. Open **Text to Speech**.
2. Click **Select a voice**, press play on a voice to hear it, choose one.
3. Type or paste the text.
4. Check the estimated credits next to **Generate**, then click **Generate**.
5. Play the result and download it (MP3 or WAV). Earlier clips are in
   **History**. **Mastering** in the player offers presets such as Podcast,
   Warm or Cinema.

## MCP steps

1. `list_voices` (pass `language`, for example `ar`, for names and badges in
   that language). Each voice has an `engine` and `badges`.
2. `play_voice_sample` with the chosen `voice_id` so the user hears it.
3. `text_to_speech` with `text`, `voice_id` and optional `settings`, leaving
   `confirm_spend` false. This call is free and returns only the estimate.
   (`estimate_text_to_speech` also prices a text; `get_balance` shows the
   balance.)
4. Show the credits to the user. Only on a clear yes, call `text_to_speech`
   again with `confirm_spend: true`. It returns a `job_ref`.
5. Poll `get_job` until `is_terminal` is true, then call `get_job_result` for
   the audio URL. `cancel_job` cancels a job that has not started yet; nothing
   is charged for it.

`audio_format` is `mp3` (default) or `wav`, at the same credits.

## Engines and modes

Each voice belongs to one engine.

**Standard engine** - three modes, set as `mode`:

| `mode` | Name | Best for |
| --- | --- | --- |
| `emotion` | Emotion and dialect (default) | Fast, expressive speech with emotions and dialects. Supports tags. |
| `quality` | Quality emotion and dialect | Richer, more natural emotions and dialects. A little slower. Supports tags. |
| `studio` | Studio Quality | Clean, consistent narration with full voice controls. No emotion tags. |

`quality` and `studio` cost more credits than `emotion`. Tell the user before
using them; the current multipliers are on the pricing page.

Controls: `temperature` (0 to 100; lower is steadier, higher more expressive;
around 25 to 50 is a good start) and similarity (0 to 100; how closely the
result follows the original voice). `speed` (0.7 to 1.2) applies in `studio`
only. Expressiveness (web app and MCP `settings`, `studio` only) adds emotion;
keep it low for long narration. The REST endpoint has no expressiveness key and
rejects unknown keys. The similarity key is `voice_similarity` in REST and
`similarity` in the WebSocket `init` and in MCP `settings`.

**Advanced engine** (alpha) - enabled per deployment and may not be
available. Its voices ignore `mode` and are directed with `context` (the
strongest control: describe accent, feeling, mood or purpose), `setting`,
`style` (`neutral`, `warm`, `energetic`, `serious`, `cheerful`, `poetic`) and
`pace` (`slow`, `normal`, `fast`). Its credits carry a multiplier.

## Tags and pauses

- In `emotion` and `quality`, direct delivery with tags in square brackets,
  written in English whatever the text language. Examples: `[happy]`,
  `[sad]`, `[calm]`, `[whispering]`, `[shouting]`, `[laughing]`, `[sighs]`,
  `[applause]`.
- Tags do nothing in `studio`.
- Tags are still under testing and do not work every time. Listen to one
  tagged line before relying on them.
- Pauses in API and MCP text: `[break_X]`, X in seconds from 0.1 to 10, for
  example `[break_1.5]`. At most 20 pauses and 30 seconds of pause per text.
  In the web app, click **Add pause**.
- Very short texts can sound uneven. Give the voice a sentence or two.

## Language and Arabic text processing

`language` is the content language as an ISO 639-1 code. It is not sent to the
voice; it decides which `prerecording` modes are allowed.

| `prerecording` | Option | Use it for |
| --- | --- | --- |
| `1` | Basic (default) | Every language, and Arabic dialects |
| `2` | Arabic Tashkeel | Standard Arabic |
| `3` | AI Poet | Poetry and literary Arabic |

`2` and `3` are for Arabic only. With another language they are rejected; with
no language they imply Arabic. They have their own price per character. Details:
`https://moknah.io/docs/md/platform/languages.md`.

Write numbers, symbols and abbreviations as words (`Dr.` -> Doctor, `100%` ->
one hundred percent).

## Output formats

- Web app and MCP: MP3 or WAV.
- REST: MP3, WAV, PCM or Opus at several sample rates; default
  `mp3_44100_128`. WebSocket: any format except `wav_*` (Advanced engine voices: `pcm_*` or
  `mp3_*` only); default `pcm_24000`.
  The live list is in `https://moknah.io/docs/md/api/tts-generate.md`.

## What costs credits

Credits depend on the number of characters, the text processing option, the
voice (some voices carry a fee) and the mode or engine. Listing voices,
playing samples, estimates and balance checks are free. Streaming has its own
rate per character. Over REST and WebSocket, credits for a generation that
failed after the charge go into a refund request automatically.

## Verify before you say it is done

- Web app: the clip plays in the player and appears in **History**.
- REST: status `200` and a `Content-Type` starting with `audio/`.
- WebSocket: binary frames arrived, then `{"type": "end_of_stream"}`, with no
  `{"error": ...}` frame before it. An error frame such as "Insufficient
  credits during stream" means the audio stopped early, even though
  `end_of_stream` still arrives.
- MCP: `get_job` is terminal with status `completed`, and `get_job_result`
  returns the URL.

If the check has not passed, say what happened instead.

## Common errors and problems

| Error or symptom | What to do |
| --- | --- |
| `INSUFFICIENT_CREDITS` | Over MCP, give the user both `buy_credits_url` and `subscribe_url` from the error and offer to retry after a top-up. |
| `NOT_FOUND` (MCP) / `INVALID_REQUEST` (REST) on a voice | The voice does not exist or is not available. Use an id from the voice list. |
| `CONTENT_REJECTED` (REST, WebSocket) | The text was refused by the content policy check. Do not retry the same text. |
| `429 CONCURRENT_REQUEST` (REST) | One request per account at a time. Wait for the first, then send the next. |
| Flat audio | Raise temperature a little, use an emotion mode with a tag such as `[calm]`, or pick a better-fitting voice. |
| Unstable result | Lower temperature and expressiveness; give a full sentence or two. |
| A word is mispronounced | For Standard Arabic use Arabic Tashkeel; write numbers and abbreviations as words; try another voice. |
| Dialect does not come through | Choose a voice that speaks it, use Basic processing and an emotion mode. |
| Each take sounds a little different | Expected. Lower temperature for consistency. |

Every code: `https://moknah.io/docs/md/errors/index.md` (MCP: `get_error_help`).
