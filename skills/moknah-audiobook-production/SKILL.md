---
name: moknah-audiobook-production
description: End-to-end workflow for turning a document (PDF, EPUB, Word, TXT) into a finished audiobook with Moknah - production modes, intake, cost gates, sampling, rendering and delivery. Use when the user wants a book or long document narrated. Not needed for one-off text-to-speech of a short passage.
---

# Moknah audiobook production

Take a document and deliver a finished audiobook. The governing rule: **no credit
is ever spent without an estimate shown and an explicit approval given.**

## Mental model

```
Project -> Chapters -> Lines
```

One line = one spoken unit = one TTS request. A line is "converted" once it has
rendered audio. `total_chars` on a line means **billed** characters (0 until it
renders) - it is not the length of the text.

Projects persist. If a session is interrupted, call `get_project` and continue -
never restart a book from scratch.

## Step 1 - Always ask for a production mode first

- **Full Control** - confirm every decision and every stage.
- **Guided** *(recommended default)* - ask only the 7 key decisions below, decide
  everything else from these skills.
- **Express** - decide everything from the book itself. Only two touchpoints
  remain: spend confirmation and sample approval.

The 7 Guided decisions:

1. Cleaning - you do it, the user does it, or skip (warn that skipping hurts quality)
2. AI-Enhanced normalization (tashkeel, Standard Arabic only, billed per
   character - show the estimate) or Basic
3. Translate to another language?
4. Segmentation style (sentences / newline / custom)
5. Read chapter titles aloud? Include the title in the chapter text?
6. One voice for the whole book, or a voice per character?
7. Voice mode: `emotion` (default, x1), `quality` (x2) or `studio` (x2) - warn
   that the expressive modes' tone may vary between lines

## Stage 0 - Intake

Accepts pdf, epub, doc, docx, txt, xlsx. A file sent through the chat
(`file_base64`) must be under 25 MB. For a larger file, extract and clean the
text and use `create_project(text=...)`, split the file, or have the user
upload it in the Moknah web app.

Determine:
- **PDF type** - has a text layer (use directly) or scanned (OCR, billed per
  page; treat the result as OCR text and review it far more strictly)
- **Language** - fusha / dialect / non-Arabic / mixed
- **Structure** - TOC, front matter, appendices

**Gate 0:** page count, the proposed body range (skip cover, TOC and appendices
with `start_page` / `end_page`), any flags, and `estimate_book_cost`.

## Stage 1 - Extraction

Prefer extract -> clean -> `create_project(text=...)` over handing the raw file
over, because it lets you clean before anything is billed. For PDFs use
`create_project` with `start_page` / `end_page`.

## Stage 2 - Cleaning (free)

Follow the **`moknah-text-preparation`** skill. Produce a cleaning report.

**Gate 2:** the report - change counts, before/after samples, proper-names
dictionary, chapter list.

## Stage 3 - Language review

Review before any spend. Post-generation fixes cost double, because you pay to
render the mistake and again to render the correction. Be stricter when
the text came from OCR.

**Gate 3:** itemized in Full Control, a summary in Guided, silent in Express.

## Stage 4 - Create the project

- Name = the exact book title
- `language` = the book's ISO 639-1 code; always `"ar"` for Arabic (Arabic
  Tashkeel and AI Poet only work with it)
- More than 500 chapters needs the user's explicit OK
  (`confirm_large_project=true`); prefer splitting a huge book into several
  projects. Imports split chapters longer than 150 lines into parts
  automatically.
- `chapter_style = Heading 1`, `include_chapter_title` per gate
- `line_split_mode` per gate
- **Normalization by language:**
  - fusha -> AI-Enhanced (billed per character, best result). If the user refuses the cost,
    use Basic and manually add tashkeel only to genuinely ambiguous words
  - dialect -> Basic, always
  - non-Arabic -> Basic
  - mixed -> split by language, or follow the dominant one
- Translation (`enable_translation` + `source_language` / `target_language`,
  billed) - the user reviews the translation *before* any audio is generated

For a short, already-clean text where the user wants it fast,
`create_audiobook` does create + voice + estimate + generate in one call - it
still returns the estimate first and starts only with `confirm_spend=true`.

After creation, verify the chapters match your map. If headings were missed, fix
the source document and re-import rather than patching chapter by chapter.

## Stage 5 - Voices and settings

Follow **`moknah-voice-settings`** for parameters, and
**`moknah-dialogue-and-pacing`** for casting, line merging and pause placement.

**Gate 5a - casting approval, in every mode.** Express proposes and confirms once.
Use `play_voice_sample` so the user *hears* a voice before choosing it.

## Stage 6 - Sample, then generate

Render **one sample line per content type** - narration, dialogue, verse or
poetry, a line with converted numbers, a line with a foreign name. Pick
non-adjacent lines. With AI-Enhanced normalization, sample from the start, middle
and end to check tashkeel consistency.

**Gate 6 - the big spend gate, never skipped in any mode.** The user listens and
approves. On rejection, iterate in this order: settings -> voice -> text. Cap it
at 3 loops, then recommend human help rather than burning credits.

Then generate, chapter by chapter (better fault isolation) or whole book. If one
line comes out wrong, re-render only that line with `generate_lines` - never the
whole chapter. Log every re-render.

## Stage 7 - Review and delivery

- After each chapter renders, offer an **AI audio QA** pass:
  `run_ai_qa(chapter_id, mode='audio')` listens to the rendered audio and flags
  wrong harakat, missing/extra words, clipped starts/ends, noise and long
  silences. It is billable: show the estimate (the default call) and start it
  with `confirm_spend=true` only on the user's OK. Read the findings with
  `get_qa_results(chapter_id, mode='audio')`, then fix the text with
  `update_lines` and re-render only the affected lines with `generate_lines`.
  A finding with only a `note` (clipped, noise, pacing) needs a re-render, not
  a text edit. Record what was wrong / fixed in each line's `qa_note` (same
  `update_lines` call) and set its `qa_status`.
- Spot-check the start, middle and end of each chapter (`get_chapter_audio`)
- Deliver per-chapter files (default) or one merged file via
  `merge_chapters_audio`
- Matching subtitles via `merge_chapters_subtitle` (`srt` or `vtt`)
- Both merges are **free**; omit `chapter_ids` to cover the whole book in order
- Naming: `{NN} - {chapter}.mp3`, zero-padded
- Final report: durations, credits spent, lines re-rendered

## Gate matrix

| Gate | Full Control | Guided | Express |
|---|---|---|---|
| 0 intake / page range | ask | ask | auto |
| 2 cleaning report | ask | ask if AI cleaned | on demand |
| 3 corrections | itemized | summary | auto |
| 4 project options | ask all | 7 questions | auto |
| 5a voice casting | ask | ask | propose + confirm once |
| 6 sample approval | ask | ask | **ask - never skip** |
| 7 merge / format | ask | ask | auto |
| **any credit spend** | ask | ask | **ask - never skip** |

## Money

**Free:** creating, editing text, reordering, voice settings, QA status, merging
audio, merging subtitles, and every `estimate_*` call.

**Billed:** generation (TTS), PDF OCR, AI-normalization, translation,
transcription, AI-QA.

Always call the matching `estimate_*` tool and show the number before a billable
action. If the balance is short (`INSUFFICIENT_CREDITS`), say so plainly and
give the user both links from `error.details` exactly as returned:
`buy_credits_url` (one-time top-up) and `subscribe_url` (a plan). Reducing
scope - rendering a single chapter now - is a legitimate third option.

## Jobs

Long work returns a `job_ref` shaped `<kind>:<id>` (`project:1234`,
`chapter:58210`, `task:...`). Poll `get_job` roughly every 5 seconds until
`is_terminal`, then call `get_job_result` for the artifact URL. If `get_job`
returns `slow: true`, follow its `advice`: tell the user, poll less often, and
report a job that stays stuck with `report_issue`.

## Hard limits

- 200 lines per chapter
- More than 500 chapters needs the user's explicit OK
- Files sent through the chat: 25 MB
- 1,500 characters per line, in every mode
- 20 breaks and 30 s of total pause per line
- Destructive tools require `confirm=true`
- You can only ever touch the signed-in user's own content

## Related Moknah knowledge

For anything outside Audio Studio production (other products, the REST and
WebSocket API, current prices, limits and error codes) use the `moknah-guide` skill,
the MCP tools `search_docs` and `read_doc`, or https://moknah.io/llms.txt.
Never quote a price or a limit from memory: read `get_pricing_info` and
`get_usage_limits`.
