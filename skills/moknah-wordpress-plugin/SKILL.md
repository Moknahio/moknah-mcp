---
name: moknah-wordpress-plugin
description: Adding spoken audio with word-by-word highlighting to a website's articles with Moknah Article to Speech (ATS) - the WordPress plugin, the Article to Speech callback API (POST https://api.moknah.io/process-text) for any other site or CMS, the company API key and its voice type, signed callbacks and how to verify them, idempotency and regeneration, Article Studio and Update Live, verification and troubleshooting. Use when someone wants a "listen to this article" player, audio for blog or news posts, help with the Moknah WordPress plugin, or is building or debugging an Article to Speech callback.
---

# Moknah Article to Speech and the WordPress plugin

Article to Speech (ATS) reads a site's articles aloud and highlights each word
as it is spoken. One service, two ways in, one place to manage results:

| Part | What it is |
| --- | --- |
| WordPress plugin | Install it, paste the company API key, and posts get a spoken version. Voices per post; listening analytics inside WordPress. |
| Article to Speech API | Send article text to one endpoint; the MP3 and the SRT file arrive at your callback URL. For custom sites, CMSs and apps. |
| Article Studio | Dashboard page listing your company's generated articles: edit the transcript, change the voice, regenerate, press **Update Live**. |

The plugin and the API are clients of the same service and follow the same
rules and limits.

## Requirements (both routes)

- A Moknah **company** with the Article to Speech service. Request it in the
  dashboard (**Request Company**) or from the Article to Speech page of the site.
- The **company API key** - not a dashboard key from **API**, **Manage API
  Keys**. It has one voice type, Standard or Advanced, chosen when it is
  generated, and works only with voices of that type.
- Article Studio is a plan feature. Plans and rates:
  https://moknah.io/docs/md/pricing/index.md. Never quote a price or limit from
  memory; limits are at https://moknah.io/docs/md/limits/index.md.

## WordPress route

The documented steps are only these:

1. Install the plugin:
   https://wordpress.org/plugins/ats-moknah-article-to-speech
   (source: https://github.com/Moknahio/Moknah-ATS).
2. Paste the company API key.
3. Choose voices per post (or one voice for the whole site).

Analytics per article (impressions, plays, completion rate, listening time,
CSV export) appear inside WordPress. The docs do not describe the plugin's
settings screens in more detail - do not invent menu names or options. For
anything beyond these steps, point the user to the plugin page above.

## API route (any other site)

| Step | Do | Check |
| --- | --- | --- |
| 1 | Get the company key; note its voice type | |
| 2 | `POST https://moknah.io/api/v1/voices/` with that key; pick a voice | `voice_engine` equals the key's type |
| 3 | Build a callback endpoint that accepts a JSON `POST` | It answers `200` to a test request |
| 4 | On publish, `POST https://api.moknah.io/process-text` | `202` |
| 5 | In the callback, verify `response.signature`, then check `audioFile` and `srtFile` are not null | Signature matches, both URLs present |
| 6 | Store both URLs with the article, show a player, use the SRT to highlight words | The article plays on the site |

Request: `Authorization: Bearer YOUR_COMPANY_API_KEY`, JSON body with `text`
(full article, not blank; billed on its length) and `postData`:

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | Article title; `null` accepted |
| `articleId` | yes | Your stable id (e.g. the post id), up to 255 chars. Idempotency key |
| `voiceId` | yes | From the voice list, same voice type as the key |
| `callbackURL` | yes | `http`/`https`, up to 500 chars; latest value stored for the company |
| `preprocessType` | no | `0` (default) as-is; `2` Arabic text preparation, Arabic only, higher rate |
| `language` | no | `auto` (default) or ISO 639-1. With `auto`, `2` applies only to Arabic text |
| `regenerate` | no | `true` forces a new generation for an existing `articleId` |

The `202` body is plain text, not JSON. Do not wait on the HTTP response for
the audio; it arrives at the callback.

## Callbacks and the signature check

Moknah `POST`s to `callbackURL`:

```json
{"articleId": "post-123",
 "response": {"audioFile": "https://...mp3", "srtFile": "https://...srt",
              "signature": "<hex>"}}
```

Signature = HMAC-SHA256 (hex) of the string `articleId|audioFile|srtFile`,
keyed with the SHA-256 hex digest of your API key. For a failed generation the
string is `articleId|null|null`.

```python
import hashlib, hmac
key_hash = hashlib.sha256(API_KEY.encode()).hexdigest()
payload = f"{article_id}|{audio_file}|{srt_file}"
expected = hmac.new(key_hash.encode(), payload.encode(), hashlib.sha256).hexdigest()
is_valid = hmac.compare_digest(expected, signature)
```

A callback with a null `audioFile` or `srtFile` is a failure: do not mark the
article done; send it again with `regenerate` true.

## Rules that keep it correct

- Same `articleId` without `regenerate`: the existing files are delivered to
  the callback again, no new generation, no charge.
- Changed text: send it with `regenerate` true.
- An earlier attempt failed: send the same `articleId` again; no new id needed.
- `409 ALREADY_PROCESSING`: still generating; wait for the callback.
- A backlog can be submitted at once: all are accepted, a few are generated at
  a time, so a batch completes gradually. Stay under the per-IP request rate.

## Updating a published article

Open it in **Article Studio**, edit the transcript or change the voice,
regenerate, then press **Update Live** to send the new version to the site's
callback.

## Credits

Charged per character of `text`, at the rate of the `preprocessType` (`2`
costs more than `0`), with the Advanced engine multiplier for Advanced voices.
Credits are taken only when a generation runs; redelivery is free; failed
generation or delivery is refunded automatically.

## Troubleshooting

| Symptom / code | Cause and fix |
| --- | --- |
| `401 AUTH_FAILED` | Missing header, invalid key, or a dashboard key instead of the company key, or no ATS service |
| `400 INVALID_VOICE_ID` | `voiceId` does not exist; take it from the voice list |
| `400 UNSUPPORTED_VOICE` | Voice is not the key's voice type, or not available now |
| `422 VALIDATION_ERROR` | Missing/blank `text`, bad `postData`, text too short, or `preprocessType` 2 with a non-Arabic language |
| `422 CONTENT_REJECTED` | Refused by the content policy; do not resend the same text |
| `422 PROCESSING_ERROR` | Read the message. "Credit deduction failed" means not enough credits: nothing was charged, ask the user to top up before retrying. Otherwise generation failed, credits were refunded: send again later |
| `422 REFUND_FAILED` | Contact api@moknah.io with the `articleId` |
| `409 ALREADY_PROCESSING` | Wait for the callback |
| `429` (plain text) | Too many requests from this IP; space them out |
| Callback with null URLs | Failure; resend with `regenerate` true |
| Signature mismatch | Key the HMAC with the SHA-256 hex of the key, not the raw key; build the string exactly as above, with `null` for null values |
| Old audio after editing text | Sent without `regenerate` true; or use Article Studio and **Update Live** |

All codes: https://moknah.io/docs/md/errors/index.md

## Verify before you say it is done

- The `process-text` request answered `202`.
- The callback arrived, the signature verified, and `audioFile` and `srtFile`
  are both non-null URLs.
- The article page plays the audio and highlights words from the SRT.
- After **Update Live**, the site shows the new version.

If a check has not passed, say what happened instead.

## Sources

- https://moknah.io/docs/md/products/article-studio.md
- https://moknah.io/docs/md/workflows/article-audio.md
- https://moknah.io/docs/md/api/article-to-speech.md
- https://moknah.io/docs/md/api/voices.md
- Index and search: https://moknah.io/llms.txt,
  https://moknah.io/llms-full.txt,
  https://moknah.io/docs/search.json?q=article+to+speech
