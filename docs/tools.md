# Tools

All 55 tools of the Moknah MCP server, generated from the live server's `tools/list`.
Parameters and full descriptions are in each tool's schema, which your MCP client shows.

- **Spends credits: confirms** — the tool takes `confirm_spend`. With `confirm_spend: false` it only returns an estimate; the assistant shows it and asks you first.
- **Spends credits** — billed when it runs, and refused if your balance is short.
- **Asks first** — deletes something and needs an explicit confirmation argument.
- **Plan** — *All*: every plan, including free. *Studio*: a plan that includes Audio Studio ([pricing](https://moknah.io/en/pricing/)).

## Text to speech, speech to text and playback

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `text_to_speech` | Generate speech from raw text -- no project needed. | Spends credits: confirms | All |
| `play_audio` | Show an inline audio PLAYER for Moknah audio (MCP Apps widget). | Free | Studio |
| `transcribe_audio` | Transcribe an audio file to text (speech-to-text). | Spends credits | Studio |

## Voices

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `list_voices` | List voices available to the caller (owned, team, or free public), from both engines unless `engine` narrows it. | Free | All |
| `play_voice_sample` | Show an inline audio PLAYER for a voice's sample clip so the user can hear it before choosing. | Free | All |

## Audio Studio projects

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `list_projects` | List the caller's audiobook projects (most recent first). | Free | Studio |
| `get_project` | Project overview: metadata + a per-chapter summary (line counts and char totals) WITHOUT line text, so it stays small even on multi-million-character books. | Free | Studio |
| `get_chapter` | Get one chapter with its lines (text, QA status, per-line voice, audio state). | Free | Studio |
| `create_project` | Create a new audiobook project. | Spends credits | Studio |
| `delete_project` | Delete a project (soft delete). | Asks first | Studio |

## Chapters, lines and review

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `add_chapter` | Add a chapter to a project. | Free | Studio |
| `rename_chapter` | Rename a chapter (does not touch its lines or audio). | Free | Studio |
| `add_line` | Add a single line to a chapter (appended unless position is given). | Free | Studio |
| `add_lines` | Batch-add many NEW lines to a chapter in a single request (text + optional per-line voice settings / QA status). | Free | Studio |
| `update_line` | Edit a line's text. | Free | Studio |
| `update_lines` | Batch-edit many lines in a single request: text, voice settings, QA status and/or QA note per line. | Free | Studio |
| `reorder_lines` | Reorder a chapter's lines to match the given list of line ids. | Free | Studio |
| `reorder_chapters` | Reorder a project's chapters to match the given list of chapter ids. | Free | Studio |
| `set_line_voice_settings` | Override voice settings for one line (voice_id, temperature, similarity, speed, expressiveness, mode, context, language, prerecording). | Free | Studio |
| `set_project_voice` | Set the default voice for a whole project, optionally with its Standard engine mode, Advanced engine context or content language. | Free | Studio |
| `set_line_qa_status` | Set a line's QA status (1=NotStarted ... | Free | Studio |
| `run_ai_qa` | Run AI quality checking over a chapter: mode='text' (word-level check of the line text) or mode='audio' (listens to the rendered audio). | Spends credits: confirms | Studio |
| `get_qa_results` | Read AI QA results for a chapter (produced by run_ai_qa with the same mode). | Free | Studio |
| `delete_line` | Soft-delete a single line. | Asks first | Studio |
| `delete_chapter` | Soft-delete a chapter. | Asks first | Studio |

## Rendering, jobs and exports

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `merge_chapters_audio` | Merge rendered chapters' audio into ONE MP3 (book order) and return a public URL. | Free | Studio |
| `merge_chapters_subtitle` | Merge chapters' word-level subtitles into ONE SRT or VTT file with continuous timestamps (book order) and return a public URL. | Free | Studio |
| `export_wav` | Export rendered Audio Studio audio as WAV (for editing software). | Free | Studio |
| `generate_audio` | Render TTS audio for a whole project or one chapter. | Spends credits | Studio |
| `generate_lines` | Render audio for one or more specific lines, by line id. | Spends credits | Studio |
| `create_audiobook` | One-call shortcut: create a project, set its voice, estimate the render cost, and -- if affordable and confirm_spend is true -- start generation. | Spends credits: confirms | Studio |
| `get_job` | Poll a long-running job by its job_ref. | Free | All |
| `get_job_result` | Get a finished job's output as a public URL (audio / transcript / file). | Free | All |
| `download_result` | Deprecated alias for get_job_result. | Free | All |
| `get_line_audio` | Get the rendered audio URL(s) for one or more lines, by line id. | Free | Studio |
| `get_chapter_audio` | Get the merged audio file for a whole chapter (the single stitched MP3). | Free | Studio |
| `play_line` | Closure test: return a line's rendered audio as an MCP `audio` content block (base64) plus the URL as text. | Free | Studio |

## Cost and credits

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `estimate_text_to_speech` | Credits to synthesize a piece of text with an optional specific voice and Standard engine mode. | Free | All |
| `estimate_project_generation` | Credits to render a project. | Free | Studio |
| `estimate_edits` | Credits to (re)render only the edited/added lines of a project. | Free | Studio |
| `estimate_book_cost` | Credits for a whole PDF book 'as imported' (OCR + optional normalize/ translate + full TTS). | Free | Studio |
| `check_credits` | Check the caller's balance and whether `required` credits are affordable. | Free | All |
| `get_balance` | Return the caller's current credit balance. | Free | All |

## Documentation

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `search_docs` | Search Moknah's documentation (products, API, MCP, pricing, limits, errors, workflows). | Free | All |
| `read_doc` | Read one documentation page as Markdown, with current prices and limits filled in. | Free | All |
| `list_docs` | List the documentation pages (slug, title, one-line description, type, product, status), optionally filtered. | Free | All |
| `get_product_info` | Everything about one Moknah product: what it does, inputs and outputs, limits, its current prices in credits, and its related documents. | Free | All |
| `get_api_reference` | Reference for a public REST or WebSocket endpoint: parameters, defaults, allowed values, examples, responses and errors. | Free | All |
| `get_pricing_info` | CURRENT public prices read from the live system: credits per unit for each service, text to speech multipliers, the price of buying credits, and the plans with their monthly credits and features. | Free | All |
| `get_usage_limits` | The limits Moknah enforces, read from the code that enforces them: text length, rate limits, concurrency, file sizes, Audio Studio line and chapter limits, and when unused cloned voices are deleted. | Free | All |
| `get_error_help` | What an API, WebSocket or MCP error means, why it happens and how to fix it. | Free | All |
| `get_workflow` | Step-by-step instructions for a common Moknah task, with the checks that confirm each step worked. | Free | All |

## Feedback and support

| Tool | What it does | Credits | Plan |
| --- | --- | --- | --- |
| `send_feedback` | Send the user's feedback (an issue, praise or suggestion, with a 1-5 rating) to the Moknah team. | Free | All |
| `open_feedback_form` | Show the user a small feedback form (1-5 stars + optional comment) that they fill in and send themselves. | Free | All |
| `report_issue` | Report a problem with the Moknah SERVICE to Moknah's engineering team. | Free | All |

Developer reference with conventions, errors and scopes: [MCP for developers](https://moknah.io/docs/md/mcp/overview.md).
