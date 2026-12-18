---
name: moknah-voice-settings
description: What every Moknah voice parameter does - voice_id, temperature, similarity, speed, expressiveness, mode (emotion / quality / studio), language, prerecording, the Advanced engine - how the server/user/project/line cascade resolves, and which settings to use for Standard Arabic, dialects, non-Arabic and poetry. Use when choosing or tuning voice settings, or when rendered audio sounds wrong.
---

# Moknah voice settings

## The cascade

Settings resolve from the most general to the most specific:

```
server default  <  user default  <  project  <  line
```

A `null` at any level means **inherit from the level above**. Set the project
voice once; override individual lines only by exception. Do not stamp the same
value onto 200 lines - that is what the project level is for.

- `set_project_voice` - the book's default voice and settings
- `set_line_voice_settings` - one line's override
- `update_lines` - batch overrides, up to 200 lines in a single call

## The parameters

### `voice_id`
Which voice speaks. Must come from `list_voices` - never invent an id, and only
voices the user actually has access to will work. Premium voices add a
percentage fee on top of the per-character rate, so the same text costs more.

### `language`
The content language as an ISO 639-1 code (`"ar"`, `"en"`...). Optional. It is
not sent to the voice - it decides which `prerecording` modes are allowed. Set
it on the project (`create_project` / `set_project_voice`; `get_project`
returns it as `tts_language`), on a line, or in `text_to_speech` settings.

### `prerecording` - the text pre-processing pipeline
This is the highest-impact setting for Arabic. It selects how the text is
prepared *before* synthesis.

| Value | Mode | Use for |
|---|---|---|
| `1` | Normal | Dialects, all non-Arabic languages |
| `2` | Arabic Tashkeel | Standard Arabic (fusha) only - applies contextual diacritics |
| `3` | AI-poet | Poetry and metered verse |

Modes `2` and `3` exist **only for Arabic**: the content `language` must be
`"ar"`. Any other language with `2` or `3` is rejected (`INVALID_INPUT`); if
no language is set anywhere, `2` / `3` imply `"ar"`. Set `language="ar"`
explicitly for Arabic. Changing a project's language with
`set_project_voice(language=...)` resets its Tashkeel / AI Poet mode to Basic
when the new language does not offer it (reported as `prerecording_reset`).

`prerecording: 2` markedly improves fusha pronunciation because Arabic script is
ambiguous without diacritics (`كُتب` vs `كَتب`). **Never use it on dialects or
non-Arabic text** - it will impose fusha diacritics on words that do not take
them and the output gets worse, not better. Tashkeel and AI Poet are priced
differently from Basic - use the estimate tools for the exact cost.

### `mode` - which Standard-engine model renders the line
Standard-engine voices take a `mode`. It replaces the old `emotions_mode` flag,
which is **deprecated - never set it**; the mode decides the model.

| `mode` | Credits | What it is | Tags |
|---|---|---|---|
| `emotion` (default) | x1 | Fast, expressive; emotion tags and dialects | `[...]` |
| `quality` | x2 | Richer, more natural emotions and dialects | `[...]` |
| `studio` | x2 | Clean, consistent studio narration | SSML `<...>`, sparingly |

Always mention the x2 cost before choosing `quality` or `studio`.

The expressive modes (`emotion`, `quality`) sound **markedly better for dialects
and for dialogue**. But every generation comes out slightly different, so they
carry a real stability cost.

**The deciding question is how many voices the production uses:**

- **Dialogue / multi-voice -> `emotion`** (or `quality` if the user wants top
  quality). Utterances are short and the voice keeps changing, so variation
  between lines reads as natural performance.
- **Long single-narrator read ("one man show") -> consider `studio`**, even for
  dialect. Across hundreds of consecutive lines in one voice, the expressive
  modes' variation can turn into an audible inconsistency the listener notices.
  Offer `studio` for stability and say it costs x2; if the user prefers x1,
  stay on `emotion` and keep `temperature` low.

This supersedes any blanket "dialects always use the expressive modes" rule: for
dialect content they still help, but most clearly when more than one voice is
speaking.

Other consequences:
- Tag syntax flips: `emotion` / `quality` -> `[happy]`; `studio` -> SSML `<...>`.
  Mixing them makes the tags get read aloud as literal text.
- `speed` and `expressiveness` only apply in `studio`; `emotion` and `quality`
  ignore them. `temperature` and `similarity` apply in every mode.
- In `emotion` / `quality`, end every line with `[break_0.5]`.
- Every line is capped at **1,500 characters** in every mode.

### Advanced engine voices (only when `list_voices` shows them)

Every voice in `list_voices` has an `engine`. Most are `standard`, and
everything above applies to them. If the account shows voices with
`engine='advanced'`:

- They are **still in testing**. Say so, expect results to vary, and render
  one sample line before using them anywhere else.
- They can deliver better dialects and emotional acting than the Standard
  engine - suggest them when that matters most. Keep Standard for long,
  consistency-critical narration unless the user picks Advanced.
- `mode` does not apply. Direct them with `context` (free text, e.g. "a warm
  documentary read in a Levantine dialect" - the strongest control), plus
  optional `setting` (scene / mood), `style` and `pace`.

If no voice shows `engine='advanced'`, the Advanced engine is not available
on this account - never mention or offer it.

### `speed` (`studio` mode only)
Delivery rate. Range `0.7` - `1.2`; `1.0` is natural. Leave at 1.0 unless the
user asks. Small moves (0.95, 1.05) are usually enough - anything past ~1.15
starts to sound clipped.

### `similarity`
How closely the output tracks the reference voice's timbre and identity.
Keep it **high** as the default - that is what makes a voice sound like itself
across a whole book. Lower it only when the voice is a clone made from noisy
source audio, where a high value faithfully reproduces the noise and artefacts
along with the voice.

### `temperature`
An integer **0-100** (default 25). Variability between renders. Lower = more consistent, steadier, more predictable
delivery. Higher = more variation and life, at the cost of consistency.

**Hard ceiling: never go above 75.** Past that the model begins to
**hallucinate** - inventing words, dropping text, mangling phrases. This is not a
"slightly less polished" threshold; it is the point where the output stops being
trustworthy and has to be checked word by word.

- Fusha narration: leave at default. Consistency across hundreds of lines matters
  more than per-line colour.
- Dialect: nudge slightly up - dialect delivery sounds flat when too tightly
  constrained - but stay well below 75.

### `expressiveness` (`studio` mode only)
An integer 0-100. How much prosodic style is applied - emphasis, dynamic range, dramatic contour.

**Keep it at 0. Never raise it on your own initiative.** This parameter is
extremely sensitive - small increases cause hallucination, not merely a livelier
reading.

Raise it only when the user explicitly asks for it, and when they do:

1. **Warn them it risks hallucinated audio.**
2. Render a single sample line and have them check it before applying it anywhere
   else.

If output starts inventing or dropping words, this is the first setting to put
back to 0.

## Settings by scenario

`expressiveness` is `0` in every row - it is never raised except on explicit
user request. `temperature` never exceeds `75` in any row. `speed` and
`expressiveness` only take effect in `studio` (`-` = ignored). The "studio (x2)"
rows are the stability choice: mention the cost, and fall back to `emotion` if
the user prefers x1.

| Scenario | prerecording | mode | temperature | expressiveness | speed |
|---|---|---|---|---|---|
| Fusha, single narrator | 2 (Tashkeel) | `studio` (x2) | default | 0 | 1.0 |
| Fusha, single-paragraph input | 2 | `emotion` | default | - | - |
| Dialect, single narrator | 1 | **`studio`** (x2, stability) | slightly up, < 75 | 0 | 1.0 |
| Dialect, dialogue / multi-voice | 1 | **`emotion`** | slightly up, < 75 | - | - |
| Non-Arabic, single narrator | 1 | `studio` (x2) | default | 0 | 1.0 |
| Non-Arabic, dialogue / multi-voice | 1 | **`emotion`** | default | - | - |
| Poetry / verse | 3 (AI-poet) | `studio` (x2) | default | 0 | 1.0 |

Detect the language from the text itself and apply the matching row - do not ask
the user to specify it if the text makes it obvious. Set `language="ar"` for
every Arabic row (fusha, dialect, poetry) and the matching ISO code otherwise.

## Voice choice by content

- **Fusha book** -> a fusha voice. A dialect voice reading fusha sounds livelier
  and is acceptable if the user prefers it.
- **Dialect book** -> the voice *must* match the dialect. Prime it by opening
  with a strongly dialectal word so the voice settles into the register.
- **Dialogue** -> a distinct voice per character plus a separate narrator voice.
  See the `moknah-dialogue-and-pacing` skill.

## Diagnosing bad output

| Symptom | First thing to change |
|---|---|
| **Invented words, dropped or mangled text (hallucination)** | `temperature` is above 75, or `expressiveness` is above 0. Put both back down - this is the cause almost every time |
| Arabic words mispronounced / wrong vowels | fusha? set `prerecording: 2`. Dialect? make sure it is `1` |
| Tags read aloud as words | `mode` is `studio` but `[...]` tags are in the text |
| Delivery inconsistent between lines in one voice | single-narrator book in `emotion` / `quality` - lower `temperature`, or offer `studio` (x2) |
| Emotion jumps or resets between lines | tags judged line by line - keep them continuous and merge same-speaker lines (dialogue skill) |
| Flat, lifeless dialect narration | raise `temperature` slightly (stay < 75); use `emotion` / `quality`, not `studio` |
| `speed` / `expressiveness` change has no effect | the line is in `emotion` / `quality` - those modes ignore both |
| Voice does not sound like the reference | raise `similarity` |
| Clone reproduces hiss/artefacts | lower `similarity` |
| Choppy, restarting delivery mid-thought | not a settings problem - merge the lines (dialogue skill) |

Change **one** setting at a time and re-render a single line with
`generate_lines`. Do not re-render a chapter to test a hypothesis.

## Cost note

Voice settings are free to change - only rendering costs credits. Iterate on
settings against one short sample line until the user approves, then run the
book. Fixing a setting after a full render costs a full re-render.

## Related Moknah knowledge

For anything outside Audio Studio production (other products, the REST and
WebSocket API, current prices, limits and error codes) use the `moknah-guide` skill,
the MCP tools `search_docs` and `read_doc`, or https://moknah.io/llms.txt.
Never quote a price or a limit from memory: read `get_pricing_info` and
`get_usage_limits`.
