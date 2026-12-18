---
name: moknah-translation
description: Moknah Translation - the standalone text Translation page in the Moknah web app, and the other places Moknah translates (a whole document while importing it into an Audio Studio project, subtitles in Speech to Text, speech in Dubbing). Covers the web steps, how each kind of translation is charged, which one an agent can run over MCP (only document translation during an Audio Studio import, via create_project), and how to then hear the result. Use when a user wants text, a book, subtitles or audio in another language, or asks an agent to translate something with Moknah.
---

# Moknah Translation

The Translation page translates text from one language to another. Moknah also
translates in three other places, and only one of them can be run by an agent.

Source: https://moknah.io/docs/md/products/translation.md

## What an agent can and cannot do

| Translation | Where | Agent can run it? |
| --- | --- | --- |
| Text (the Translation page) | Web app | **No.** No public API endpoint, no MCP tool. |
| A whole document, while importing it into Audio Studio | Web app, or MCP `create_project` | **Yes, over MCP** |
| Subtitles, keeping their timing | Speech to Text in the web app | No |
| The speech of a video or audio file | Dubbing in the web app | No |

Never pretend to translate text "with Moknah" through the API or MCP. If you
translate text yourself, say it was not done by Moknah. Over MCP,
`find_capability` with "translate text" returns the web app link for the
Translation page; give the user that link instead of building one.

## Text translation in the web app

1. Open **Translation**.
2. Type or paste the text.
3. Choose the language to translate from and the language to translate into.
4. Click **Translate**, then copy the result.

Recent translations are listed below the form, and **View History** shows all
of them.

To hear a translation, paste it into Text to Speech or create an Audio Studio
project from it.

## Document translation during an Audio Studio import (MCP)

In the web app: Audio Studio, **New project**, add the document, turn on
translation and pick the languages, then **Create Project**.

Over MCP, `create_project` with:

- a document: `filename` + `file_base64` (translation needs a file; raw `text`
  with translation is rejected with `INVALID_INPUT`),
- `enable_translation: true`,
- `source_language` and `target_language` (both required, and they must
  differ),
- `language` set to the **target** language, because the project's lines will
  be in that language. The project stores `language` exactly as you pass it;
  it is not taken from `target_language` for you (see the
  `moknah-voice-settings` skill).

Flow:

1. Optional, for PDF books only: `estimate_book_cost` with `pages` (required)
   and `translate: true`. It prices the whole book as imported: OCR for every
   page plus full text to speech, with translation added. For other files, use
   the estimate that `create_project` returns in step 2.
2. Call `create_project` without `confirm_spend`. A translating import is
   billable, so it returns an estimate and creates nothing.
3. Show the estimate. Translation is charged per character of the extracted
   text, so the estimate carries a note about it rather than a final figure.
4. Only on the user's clear yes, call again with the same file and
   `confirm_spend: true`. It returns a `job_ref`.
5. Poll `get_job` until it is terminal, then `get_project` to check the
   chapters.

Notes:

- `create_audiobook` has no translation option. Use `create_project`, then
  `set_project_voice` and `generate_audio`.
- AI-Enhanced normalization (`normalization: "2"`) with translation is only
  accepted when the target language is Arabic.
- `create_project` needs a plan that includes Audio Studio; otherwise expect
  `UPGRADE_REQUIRED` (https://moknah.io/docs/md/errors/index.md).
- The MCP upload has its own size cap. If the file is refused as too large,
  the user imports it in the web app instead.

Full production steps: https://moknah.io/docs/md/workflows/audiobook.md

## Subtitles and dubbing

- Translated subtitles: Speech to Text, **Translate**.
  https://moknah.io/docs/md/products/speech-to-text.md and
  https://moknah.io/docs/md/workflows/subtitles.md
- A video speaking another language: Dubbing.
  https://moknah.io/docs/md/products/dubbing.md

Both are web app only.

## Cost

Translation is charged per character. Text translation, project translation
and subtitle translation each have their own rate. Current rates:
https://moknah.io/docs/md/pricing/index.md, or the MCP tool `get_pricing_info`.
Never quote a price from memory. Limits:
https://moknah.io/docs/md/limits/index.md

## Verify before you say it is done

- Text translation: the user ran it in the web app; you did not.
- Document translation over MCP: the user approved the estimate,
  `create_project` was re-called with `confirm_spend: true`, `get_job` is
  terminal with status `completed`, and `get_chapter` on a sample chapter shows
  text in the target language.
- Before rendering audio from the translated project, a voice that speaks the
  target language was chosen and a sample line was approved.

More: https://moknah.io/llms.txt or
https://moknah.io/docs/search.json?q=translation
