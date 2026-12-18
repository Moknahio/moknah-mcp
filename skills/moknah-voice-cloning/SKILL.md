---
name: moknah-voice-cloning
description: Moknah Voice Cloning - creating a custom voice from one to five recordings of one speaker in the Moknah web app, the recording requirements, voice rights, automatic deletion of unused clones, how clones are charged, and how to use a finished clone through text_to_speech, Audio Studio, the REST API or MCP. Use when a user wants their own voice or a brand voice, asks why a clone sounds wrong or disappeared, or asks an agent to clone a voice.
---

# Moknah Voice Cloning

Voice Cloning creates a voice from recordings of one speaker. The new voice
appears in the user's voice list next to the library voices and can be used in
Text to Speech and in Audio Studio. Cloned voices run on the Standard engine.

Source: https://moknah.io/docs/md/products/voice-cloning.md

## What an agent can and cannot do

- **Creating a clone is web app only.** There is no public API endpoint and no
  MCP tool for it. Never say you will clone a voice, and never pretend to run it
  through the API or MCP. Tell the user to do it in the web app.
- Over MCP, `find_capability` with "clone a voice" returns the web app link for
  this feature. Give the user that link; do not build one yourself.
- **Using a finished clone is automatable.** Clones are used by id through the
  API or MCP like any other voice (see "After the clone exists").

## Requirements

- 1 to 5 recordings of the same speaker.
- Formats: MP3, WAV, M4A, AAC or OGG.
- Up to 50 MB per recording.
- The user must have the right to use the voice: their own voice, or a voice
  they have permission to use. Ask about this if it is not clear; do not help
  clone someone else's voice without permission.

Live values: https://moknah.io/docs/md/limits/index.md (Upload limits).

## Steps the user takes in the web app

1. Open **Clone A Voice** and click **New Clone**.
2. Upload the recordings.
3. Give the voice a name. This is how it appears in the voice list.
4. Click **Clone Voice**. The voice is then ready to use.

## Recording advice to pass on

- Quiet room. Background noise ends up in the cloned voice.
- Good microphone. An external or headset microphone works better than a
  laptop microphone.
- Same setup every time. Do not change the microphone or room between samples.
- One speaker, clear speech, no music.
- Longer, cleaner recordings give a closer result.

## How many clones

The number of voices an account can clone depends on its plan. The clone page
in the web app shows how many are left. Do not quote a number.

## Unused clones are deleted

A cloned voice that is not used for text to speech for a number of days in a
row is deleted automatically and permanently. The owner is emailed a warning
beforehand. The current number of days is in the Upload limits table of
https://moknah.io/docs/md/limits/index.md (or the MCP tool `get_usage_limits`).

Tell the user this before they rely on a clone they use rarely. If a clone
disappeared, this is the likely reason: they clone it again from the recordings.

## Cost

Generating speech with a cloned voice is charged like any Text to Speech
generation. Current rates: https://moknah.io/docs/md/pricing/index.md, or the
MCP tool `get_pricing_info`. Never quote a price from memory.

## After the clone exists (the automatable part)

| Goal | How |
| --- | --- |
| Find the clone's id | MCP `list_voices` (it lists the user's own voices), or the REST voice list, which returns every voice the key may use: https://moknah.io/docs/md/api/voices.md |
| Let the user hear it | A clone may have no sample clip, so `play_voice_sample` can return `NOT_FOUND` ("This voice has no sample clip."). Then make a short sample instead: `estimate_text_to_speech` on one sentence, show the cost, and call `text_to_speech` only after the user approves. |
| Short speech | MCP `estimate_text_to_speech`, then `text_to_speech` after approval; or REST: https://moknah.io/docs/md/api/tts-generate.md |
| Audiobook or long narration | Audio Studio: `set_project_voice` with the clone's id. See https://moknah.io/docs/md/workflows/audiobook.md |

Never invent a voice id. Take it from `list_voices`.

## Fixing a clone that sounds wrong

| Problem | What to try |
| --- | --- |
| Does not sound like the speaker | Record again in a quiet room with one good microphone, same setup for every sample, and raise **Similarity**. |
| Carries noise or hiss | Lower **Similarity**, or clone again from cleaner recordings. |
| Disappeared | It was unused for the period above and was deleted. Clone it again. |

Similarity is a voice setting; see the `moknah-voice-settings` skill and
https://moknah.io/docs/md/products/text-to-speech.md.

## Verify before you say it is done

- You did not create the clone; the user did, in the web app. Say so.
- The clone appears in `list_voices` (or the REST voice list) with the name the
  user gave it.
- The user heard the clone before any long render: its sample clip if
  `play_voice_sample` has one, otherwise a short `text_to_speech` sample they
  approved the cost of first.
- The user knows unused clones are deleted after the period in the limits page.

More: https://moknah.io/llms.txt or
https://moknah.io/docs/search.json?q=voice%20cloning
