---
name: moknah-dubbing
description: Moknah Audio/Video Dub, the one-step dubbing job in the moknah.io web app - a video or audio file is transcribed, translated and voiced again in another language. Covers accepted files and size, the steps in the web app, how long it takes, how credits are charged, and its limits. Use when a user wants to dub a video or audio file into another language in the Moknah web app, or asks how Moknah dubbing works, what it costs or why a dubbing job failed.
---

# Moknah Audio/Video Dub

Audio/Video Dub takes a video or audio file and returns it spoken in another
language. The speech is transcribed, translated and voiced again in the
target language. It is a single job: upload, choose the languages, download
the result.

## Web app only

There is no public API endpoint or MCP tool for Audio/Video Dub. It is used
in the moknah.io web app. Do not offer to run it through the API or MCP; tell
the user the steps below.

## Input and output

| | |
| --- | --- |
| Video | MP4, MOV, AVI or MKV |
| Audio | MP3 or WAV |
| Size | Up to 100 MB |
| Choices | The language spoken in the file, and the language to dub it into |
| Output | The dubbed file, downloaded from the job list |

The language spoken in the file and the language to dub into must be
different.

## Before it starts

- Audio/Video Dub is open to every signed-in user; no particular plan is
  needed.
- The credit balance must be at least the job's cost. Otherwise the job is
  refused with an "Insufficient credits" message; the user tops up, then
  starts again.

## Dub a file

1. Open **Audio/Video Dub** and click **New Dubbing Job**.
2. Upload the file.
3. Choose the language spoken in the file and the language to dub it into.
4. Name the job, check the cost in the summary and click **Start Dubbing**.
5. Download the dubbed file from the list when it is ready. A notification
   is sent when it is done.

## How long it takes

Usually two to five times the length of the file.

## Credits

Dubbing is charged per second of media. The cost is shown in the summary
before the job starts, and credits are taken only when the dubbed file is
delivered: a failed job is not charged.

Never quote a rate or a credit amount from memory. The current rate is in
https://moknah.io/docs/md/pricing/index.md and plan limits are in
https://moknah.io/docs/md/limits/index.md.

## Get a good result

- Clear speech with little background music gives the best dub.
- Files larger than 100 MB are refused. Split a long video first.

## Something else?

- Subtitles instead of a new voice track: Speech to Text, which can also
  translate the subtitles and burn them onto the video
  (https://moknah.io/docs/md/products/speech-to-text.md).
- Only the words translated: Translation
  (https://moknah.io/docs/md/products/translation.md).

## Verify before you say it is done

- The job shows as finished in the Audio/Video Dub list and the dubbed file
  downloads.
- You told the user the cost came from the summary shown before the job
  started, not from memory.
- You did not claim an API or MCP route for this tool.

## More

- Full page: https://moknah.io/docs/md/products/dubbing.md
- Everything: https://moknah.io/llms.txt
