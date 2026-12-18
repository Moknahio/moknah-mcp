# Prompts and resources

## Prompts

Prompts are ready-made starting points your client can offer you, often from a
`/` menu.

| Prompt | What it does | Arguments |
| --- | --- | --- |
| `get_started_with_moknah` | Find out what Moknah can do for a goal and the first steps to take | `goal` |
| `choose_audio_service` | Pick the right Moknah service for an audio or text task | `need` |
| `narrate_document` | Turn a book or document (PDF, EPUB, Word, TXT, Excel) into a finished audiobook | `filename`, `mode` |
| `set_up_voices` | Pick and apply voices for a project, then estimate the cost to render | `project_id` |
| `review_chapter_qa` | Run AI quality checking on a chapter and walk through fixes | `chapter_id`, `mode` |
| `integrate_text_to_speech` | Integrate Moknah text to speech into an application through the API | `language`, `realtime` |
| `debug_api_error` | Diagnose an error from the Moknah API, a WebSocket stream or an MCP tool | `error`, `endpoint` |

## Resources

Resources are documents your assistant can read. Prices and limits in them are
filled in from the live system when they are read.

| URI | Content |
| --- | --- |
| `moknah://guide` | The AI agent guide. Start here. |
| `moknah://docs/index` | Index of the documentation |
| `moknah://docs/<slug>` | One document, for example `moknah://docs/api/tts-generate` |
| `moknah://docs/pricing`, `moknah://docs/limits`, `moknah://docs/errors` | Current pricing, limits and errors |
| `audio-studio://guide` | Index of every skill below |
| `audio-studio://moknah` | The entry skill (`moknah-guide`): which skill or document to use for what |
| `audio-studio://text-to-speech`, `audio-studio://api`, `audio-studio://speech-to-text`, `audio-studio://wordpress-plugin` | One skill per service |
| `audio-studio://voice-cloning`, `audio-studio://voice-changer`, `audio-studio://translation`, `audio-studio://pdf-to-word`, `audio-studio://dubbing` | Web-app tools: what an assistant can and cannot do for them |
| `audio-studio://audiobook-production` | End-to-end document to audiobook workflow |
| `audio-studio://text-preparation` | Cleaning and segmenting text before narration |
| `audio-studio://voice-settings` | Choosing and tuning voices |
| `audio-studio://dialogue-and-pacing` | Casting speakers, pauses and pacing |
| `audio-studio://studio-reference` | Mechanics of every tool, status and limit |

The same documentation is public on the web: [llms.txt](https://moknah.io/llms.txt).
