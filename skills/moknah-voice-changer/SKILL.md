---
name: moknah-voice-changer
description: Moknah Voice Changer - turning a speech recording into the same performance in a different voice (same words, same timing) in the Moknah web app, its input formats and file size, the steps, how it is charged, its limitations, and which Moknah tool to use instead when the words or the language should change. Use when a user wants to change or replace the voice in an existing recording, asks about speech-to-speech or voice conversion, or asks an agent to run a voice conversion.
---

# Moknah Voice Changer

Voice Changer takes a recording of speech and returns the same performance in a
different voice: the same words and the same timing, spoken by the voice the
user chooses.

Source: https://moknah.io/docs/md/products/voice-changer.md

Typical uses: replacing the voice of a recorded narration, keeping a
performance but changing the speaker, giving several recordings one
consistent voice.

## What an agent can and cannot do

- **Voice Changer is web app only.** There is no public API endpoint and no MCP
  tool for it. Never offer to run a conversion, and never pretend to run it
  through the API or MCP.
- Over MCP, `find_capability` with "change the voice in a recording" returns
  the web app link for this feature. Give the user that link; do not build one
  yourself.
- You can still help: check the file meets the requirements, explain the
  steps, point to the cost, and suggest the right tool if Voice Changer is not
  what they need.

## Input and output

| | |
| --- | --- |
| Input | One audio file: MP3, WAV, M4A, FLAC or OGG, up to 50 MB |
| Choice | The target voice |
| Output | The converted audio file |

Live file size limit: https://moknah.io/docs/md/limits/index.md (Upload limits).

## Steps the user takes in the web app

1. Open **Voice Changer** and click **New Voice Conversion**.
2. Upload the audio.
3. Choose the voice it should sound like.
4. Start the job. When it is done, download the result from the list.

## Cost

A conversion is charged a fee per job plus a rate per second of audio. Current
values: https://moknah.io/docs/md/pricing/index.md, or the MCP tool
`get_pricing_info`. Never quote a price from memory. Whether the user's plan
includes a tool is also on the pricing page.

## Limitations to tell the user

- Start from a clean recording. Background noise and music carry over into the
  result.
- The words are not changed.

## Is Voice Changer the right tool?

| The user wants | Use | Automatable? |
| --- | --- | --- |
| Same words, same timing, new voice | Voice Changer | No, web app only |
| New or edited words | Text to Speech: write the text and voice it. https://moknah.io/docs/md/products/text-to-speech.md | Yes: MCP `text_to_speech`, REST API |
| The same speech in another language | Dubbing. https://moknah.io/docs/md/products/dubbing.md | No, web app only |

If the user only needs the text spoken in a new voice and does not need the
original timing, Text to Speech is the automatable route: estimate with
`estimate_text_to_speech`, show the cost, and call `text_to_speech` only after
the user approves. If they need the text of the recording first, Speech to Text
can transcribe it (MCP `transcribe_audio`, billable; REST:
https://moknah.io/docs/md/api/stt-transcribe.md).

Decision guide: https://moknah.io/docs/md/workflows/choose-a-service.md

## Verify before you say it is done

- You did not run the conversion; the user did, in the web app. Say so.
- The file was one of the listed formats and within the size limit.
- The user downloaded the result from the Voice Changer list and listened to it.
- If noise or music came through, the fix is a cleaner source recording.

More: https://moknah.io/llms.txt or
https://moknah.io/docs/search.json?q=voice%20changer
