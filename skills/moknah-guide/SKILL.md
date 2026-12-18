---
name: moknah-guide
description: Entry point for working with Moknah (moknah.io), the multilingual AI audio platform - text to speech, audiobooks in Audio Studio, speech to text and subtitles, voice cloning, dubbing, the REST and WebSocket API, and the MCP server. Use for any question about what Moknah offers, how to choose a service, how to call its API, what something costs, or what an error means. Points to the specialized Moknah skills and to the live documentation.
---

# Moknah

Moknah turns text into speech, documents into audiobooks and speech into
subtitles. It is a web app, a developer API and an MCP server.

This skill is an index. It tells you where the facts are; it does not repeat
them. Read the source before you answer.

## Rules

1. Answer from Moknah's documentation, never from memory.
2. Never quote a price, a plan or a limit from memory. They change, and the
   documentation fills them in from the live system.
3. Never invent an endpoint, a parameter, a default, a voice id or a feature.
   If it is not documented, say so.
4. Several tools exist only in the web app (Voice Cloning, Voice Changer,
   Dubbing, the standalone Translation tool, PDF to Word). Do not offer to run
   them through the API or MCP. (Translating a document while importing it
   into an Audio Studio project is available through MCP `create_project`.)
5. Show the cost and get the user's approval before spending credits. Ask
   before deleting anything.

## Where the facts are

| You have | Use |
| --- | --- |
| The Moknah MCP server | `find_capability` (which tool does a job, in what order, at what cost), `search_docs`, then `read_doc`. Shortcuts: `get_product_info`, `get_api_reference`, `get_pricing_info`, `get_usage_limits`, `get_error_help`, `get_workflow`. Resources: `moknah://guide`, `moknah://docs/index`, `moknah://docs/<slug>`. |
| HTTP only | `https://moknah.io/llms.txt` (index), `https://moknah.io/llms-full.txt` (everything), `https://moknah.io/docs/md/<slug>.md` (one page), `https://moknah.io/docs/search.json?q=...` (search). |

Start with the AI agent guide: `moknah://guide`, or
`https://moknah.io/docs/md/getting-started/ai-agents.md`.

## Which document for which question

| Question | Document slug |
| --- | --- |
| What can Moknah do? | `platform/overview` |
| Which service fits this task? | `workflows/choose-a-service` |
| How do I call the API? | `api/overview`, then the endpoint page (`api/tts-generate`, `api/tts-stream`, `api/stt-transcribe`, `api/stt-stream`, `api/voices`, `api/article-to-speech`) |
| How do I connect an assistant? | `mcp/overview`, `mcp/tools` |
| What does it cost? | `pricing/index` (live), or the `get_pricing_info` tool |
| What are the limits? | `limits/index` (live), or the `get_usage_limits` tool |
| What does this error mean? | `errors/index`, or the `get_error_help` tool |
| How do I make an audiobook? | `workflows/audiobook`, then the skill below |
| How do I build a voice agent? | `workflows/realtime-voice-agent` |
| How do I make subtitles? | `workflows/subtitles` |
| How do I add audio to a website's articles? | `workflows/article-audio` |
| Arabic: tashkeel, dialects, languages | `platform/languages` |

## Specialized skills

Load the one skill that matches the task. Each is published at
`https://moknah.io/.well-known/agent-skills/<skill>/SKILL.md`; the full list is
`https://moknah.io/.well-known/agent-skills/index.json`.

One skill per service:

| Skill | Use it when |
| --- | --- |
| `moknah-text-to-speech` | Making speech from text in the web app, the API or MCP |
| `moknah-api` | Integrating the REST and WebSocket API |
| `moknah-speech-to-text` | Transcribing, making, syncing, translating or burning in subtitles |
| `moknah-wordpress-plugin` | Adding spoken audio to a website's articles (WordPress plugin, Article to Speech API) |
| `moknah-voice-cloning` | Creating a voice from recordings (web app only) |
| `moknah-voice-changer` | Making a recording sound like another voice (web app only) |
| `moknah-translation` | Translating text, or a document while importing it into Audio Studio |
| `moknah-pdf-to-word` | Converting a scanned or text PDF into a Word document (web app only) |
| `moknah-dubbing` | Dubbing a video or audio file into another language (web app only) |

For producing audio in Audio Studio. They hold the production craft that the
reference documentation does not:

| Skill | Use it when |
| --- | --- |
| `moknah-audiobook-production` | Turning a book or document into an audiobook, end to end |
| `moknah-text-preparation` | Cleaning, verbalizing and segmenting text before narration |
| `moknah-voice-settings` | Choosing and tuning voice parameters |
| `moknah-dialogue-and-pacing` | Casting speakers, placing pauses, merging lines |
| `moknah-studio-reference` | Looking up the mechanics of a tool, a status code or a limit |

Over MCP every skill is also a resource: `audio-studio://<skill without the
moknah- prefix>`, for example `audio-studio://audiobook-production` or
`audio-studio://text-to-speech`. This guide itself is `audio-studio://moknah`,
and `audio-studio://guide` lists all of them.

## Verify before you say it is done

- REST text to speech: status 200 and an audio content type.
- A background job over MCP: `get_job` is terminal with status `completed`,
  and `get_job_result` returns a URL.
- Article to Speech: the callback arrived with a valid signature and non-null
  file URLs.

If the check has not passed, say what happened instead.
