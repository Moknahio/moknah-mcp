---
name: moknah-dialogue-and-pacing
description: Produce natural dialogue and pacing in Moknah - detect speakers, cast a voice per character, merge consecutive same-speaker lines, keep emotion continuous across lines with free-form emotion tags, and place [break_X] pauses at speaker changes, sentence ends and scene beats. Use when the text contains dialogue or emotional scenes, when choosing emotion tags, or when rendered audio sounds choppy, rushed, emotionally inconsistent, or abruptly cut between voices.
---

# Dialogue and pacing in Moknah

The single biggest quality difference between amateur and professional Moknah
output is **line structure and pause placement**. Voice choice matters less than
this.

## Why line structure decides quality

Each line is rendered as its own TTS request. Every render starts prosody from
scratch: fresh intonation contour, fresh energy, fresh breath. So:

- Splitting one speaker's continuous speech across several lines produces audible
  restarts - the pitch resets mid-thought and the delivery sounds stitched.
- Two adjacent lines with *different* voices butt straight up against each other
  with no gap, so the switch sounds like an edit error rather than a reply.

Both are fixed at the text/segmentation layer, before you spend a single credit.

## Rule 1 - Merge consecutive lines from the same speaker

If two or more consecutive lines belong to the same speaker, **combine them into
one line.** Let the voice run continuously through the whole utterance.

Do this at cleaning time, before `create_project` / `add_line`, or fix it after
with `update_lines`.

```
BAD  (3 lines, same speaker - 3 prosody resets)
  line 1: "ما زلت أذكر ذلك اليوم."
  line 2: "كانت السماء صافية."
  line 3: "ولم يكن أحد يتوقع ما سيحدث."

GOOD (1 line, one continuous delivery)
  line 1: "ما زلت أذكر ذلك اليوم. كانت السماء صافية. ولم يكن أحد يتوقع ما سيحدث."
```

Stop merging when you hit any of these ceilings:

| Limit | Value |
|---|---|
| Characters per line (every mode) | 1,500 |
| Lines per chapter | 200 |
| Breaks per line | 20 |
| Total pause per line | 30 s |

Never merge across a speaker change. Never merge across a scene break.

When merging, keep every **intended dramatic pause** by writing it as a
`[break_X]` inside the merged text, so the pause survives without a new line:

```
line 1: "لا أعرف... [break_1.2] ربما كنتَ محقًّا منذ البداية."
```

Do not assume that repeating the same emotion tag on each line keeps the
performance continuous. The line split itself changes the result: each new
line can restart tone, energy, breathing and delivery, even with an identical
tag. Merging is what keeps a continuous utterance continuous.

## Rule 2 - Keep emotion continuous across lines

Do not treat each line as an independent emotional unit. Read the emotional
state from the context and the lines before it, then tag each line for where
the character *is now* in that arc.

- If a character is angry, the anger carries into the next line unless there is
  a dramatic reason for it to change.
- Lower intensity does not mean the emotion is gone. Anger can cool into
  `[restrained anger]` or `[controlled anger]`; it does not snap back to a
  neutral read.
- Judge how the emotion **develops gradually** across the scene, not only the
  emotion each sentence asks for on its own.
- Do not change the tag between consecutive lines unless the required delivery
  really changes.

```
BAD  (each line judged alone - the anger vanishes)
  line 1: "[angry] كيف تجرؤ على قول هذا؟"
  line 2: "[calm] سأغادر الآن."

GOOD (the anger persists, just held down)
  line 1: "[angry] كيف تجرؤ على قول هذا؟"
  line 2: "[restrained anger] سأغادر الآن."
```

## Rule 3 - Always break on a speaker change

When the voice changes, insert a pause at the **end of the outgoing speaker's
line**. Without it the two voices collide and the listener misses the handoff.

**Apply this by default, without being asked.** It is standard house behaviour,
not an option to raise with the user. Every speaker change gets a pause unless
the user has asked otherwise.

```
line 1 (Voice A): "هل انتهيت من العمل؟ [break_0.5]"
line 2 (Voice B): "لم أبدأ بعد."
```

Use **0.4-0.7 s**. Fast exchanges sit at the low end; a considered reply or a
change of tone sits at the high end.

### The one exception - deliberate interruption

Drop the pause only when the user wants the next voice to **cut the current
speaker off**: an argument, an interjection, someone talking over someone else,
overlapping urgency. Then the two lines butt straight together with no gap and
the abruptness is the point.

Never remove the pause on your own judgement - only when the user asks for that
effect.

## Rule 4 - Pause at sentence ends and beats

Punctuation gives a small natural pause on its own. Add an explicit `[break_X]`
only where you want the listener to *feel* the gap - the end of a thought, a
paragraph, a scene, a chapter opening.

Recommended starting values, then tune by ear:

| Position | Duration |
|---|---|
| Between sentences, same speaker (only if the text feels rushed) | 0.3 - 0.5 s |
| End of paragraph / thought | 0.6 - 0.8 s |
| Speaker change in dialogue | 0.4 - 0.7 s |
| Scene or section break | 1.0 - 1.5 s |
| After a chapter title, before the body | 1.0 - 1.5 s |
| Dramatic beat (suspense, revelation) | 1.5 - 2.5 s |

Do not put a break after every sentence. Over-paced narration sounds like a
dictation exercise. Breaks are punctuation for the ear - use them where meaning
turns.

For a standalone pause between blocks, put `[break_X]` on its own line.

## Detecting speakers

Scan for these patterns before segmenting:

- Arabic attribution verbs: `قال فلان:` / `قالت` / `أجاب` / `همس` / `صاح`
- Quotation marks: `"..."` `«...»` `„..."`
- The dialogue dash at line start: `- ...`
- Script format: `NAME: line`

Build a **speakers map** (character -> voice) and keep it consistent for the whole
book. Persist it so later chapters cast identically.

## Casting

- One dedicated voice per recurring character, plus a distinct **narrator** voice.
- Adjacent speakers must be clearly distinguishable - do not cast two similar
  voices for two characters who talk to each other.
- Attribution tags (`قال أحمد`) belong to the **narrator**, not the character,
  unless the user asks otherwise.
- Get casting approved before rendering (this is a gate in every production mode).
- Preview with `play_voice_sample` before the user commits.

### Emotions in dialogue

Use `mode: emotion` (or `quality`, x2) for multi-voice dialogue - utterances are
short and the voice keeps changing, so the variation between generations reads as
performance rather than inconsistency. It is a clear quality gain for dialects in
particular.

For a long single-narrator production, even a dialect one, offer `studio` (x2):
over hundreds of consecutive lines in the same voice the expressive modes'
variation can become an audible stability problem. See `moknah-voice-settings`.

## Markup syntax - get this right or tags get read aloud

The tag syntax depends on the line's `mode`:

- `emotion` / `quality` -> square brackets: `[happy]`, `[whispering]`, `[sighs]`
- `studio` -> SSML-style angle brackets `<...>`, used sparingly

**Never mix the two.** In `studio`, `[...]` emotion tags are spoken aloud as text.
(`emotions_mode` is deprecated - set `mode`, never `emotions_mode`.)

`[break_X]` works in both modes. X is seconds, 0.1-10.

### Emotion tags are free-form

Square-bracket tags are **free text**, not a fixed list. Any fitting
description of the vocal performance or emotion works - you are not limited to
the suggestions below or to the ones shown in the Moknah tools.

- Keep a tag short: **one to three words**.
- Write it in natural, precise **English**.
- Never reject or "correct" a tag just because it is not in Moknah's
  suggestions.
- Be specific about intensity and colour rather than reaching for the nearest
  basic emotion.

```
[angry]  [restrained anger]  [light anger]
[fearful confusion]  [deep sadness]  [rising frustration]
```

Common starting points: `[laughing] [happy] [excited] [angry] [shouting] [sad]
[crying] [surprised] [afraid] [calm] [serious] [sarcastic] [curious]
[whispering] [sighs] [exhales] [wheezing] [snorts] [mischievously]
[questioning] [confident] [swallows] [gulps]`

Effects: `[applause] [clapping] [gunshot] [explosion]`

**Emotion and effect tags are experimental and not fully reliable.** Tell the user
that up front, and validate on one sample line before applying them book-wide.

A line containing only tags and no real words is skipped. Tags and breaks are not
billed beyond their character count.

## Checklist before rendering dialogue

1. Consecutive same-speaker lines merged, with intended pauses kept as
   `[break_X]` inside the merged text.
2. Emotion tags follow the scene's arc: no unexplained jumps between
   consecutive lines, lower intensity written as a weaker form, not neutral.
3. A `[break_]` at every speaker change.
4. Beat pauses at paragraph, scene and chapter boundaries only.
5. Speakers map complete; every speaking character cast to a distinct voice.
6. Tag syntax matches the `mode` (`[...]` for emotion / quality, `<...>` for studio).
7. One sample line rendered per voice and approved before the full run.

## Related Moknah knowledge

For anything outside Audio Studio production (other products, the REST and
WebSocket API, current prices, limits and error codes) use the `moknah-guide` skill,
the MCP tools `search_docs` and `read_doc`, or https://moknah.io/llms.txt.
Never quote a price or a limit from memory: read `get_pricing_info` and
`get_usage_limits`.
