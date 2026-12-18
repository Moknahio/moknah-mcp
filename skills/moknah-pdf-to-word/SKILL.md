---
name: moknah-pdf-to-word
description: Moknah PDF to Word - converting a scanned or digital PDF into an editable Word document (.docx) with OCR in the Moknah web app, for all pages or a page range. Covers input limits, the web steps, per-page charging, OCR quality, and the automatable alternative of importing a PDF (or a page range of it) straight into an Audio Studio project over MCP with create_project. Use when a user wants an editable Word file from a PDF or scan, wants to correct a scanned book's text before narration, or asks an agent to convert a PDF.
---

# Moknah PDF to Word

PDF to Word turns a PDF into an editable Word document (.docx). Every page is
read with OCR, so scanned PDFs work as well as digital ones. OCR recognizes
text in 70 languages.

Source: https://moknah.io/docs/md/products/pdf-to-word.md

Typical uses: making a scanned book editable, extracting text to correct it
before narration, preparing a document for Audio Studio.

## What an agent can and cannot do

- **PDF to Word is web app only.** There is no public API endpoint and no MCP
  tool that returns a Word file. Never offer to convert a PDF to Word, and never
  pretend to run it through the API or MCP.
- Over MCP, `find_capability` with "convert a PDF to Word" returns the web app
  link for this feature. Give the user that link; do not build one yourself.
- If the real goal is audio, an agent can import the PDF into Audio Studio over
  MCP instead (see below). That gives an Audio Studio project, not a Word file.

## Input and output

| | |
| --- | --- |
| Input | One PDF, scanned or digital, up to 50 MB |
| Choice | All pages, or a range of pages |
| Output | A Word document (.docx) |

Live file size limit: https://moknah.io/docs/md/limits/index.md (Upload limits).

## Steps the user takes in the web app

1. Open **PDF to Word** and click **New Conversion**.
2. Select the PDF.
3. Convert the whole document or only a range of pages.
4. Give it a name if they like, then click **Convert to Word**.
5. Download the Word file from the list of conversions.

## Cost

Charged per page converted. Choosing a page range charges for those pages
only. Current rate per page: https://moknah.io/docs/md/pricing/index.md, or the
MCP tool `get_pricing_info`. Never quote a price from memory.

Suggest a page range when the user needs only part of a long PDF.

## OCR quality

OCR quality follows the quality of the scan. Tell the user to review the text
of a poor scan before turning it into audio.

## From PDF to audiobook (the automatable route)

Audio Studio can import a PDF directly and run the same OCR. Over MCP:

- `create_project` with `filename` + `file_base64` of the PDF. It also takes
  `start_page` and `end_page` (1-indexed, inclusive, PDF only) to import only a
  range; OCR is billed per page, so a range pays only for its pages.
- `create_audiobook` also accepts a PDF, but it has no page range option. It
  imports the whole file.
- Any PDF import is billable: the first call (without `confirm_spend`) returns
  an estimate and creates nothing. The OCR line in that estimate is an upper
  bound for every selected page; pages with embedded text are not OCR'd or
  charged. Show it, and re-call with the same file and `confirm_spend: true`
  only on the user's clear yes.
- `estimate_book_cost` prices a whole PDF book (OCR, optional normalization and
  translation, and speech) before anything is created.
- Poll `get_job` until terminal, then check the text with `get_project` and
  `get_chapter`, and fix it with `update_lines`.
- These tools need a plan that includes Audio Studio (`UPGRADE_REQUIRED`
  otherwise: https://moknah.io/docs/md/errors/index.md). The MCP upload has
  its own size cap; if the file is refused as too large, the user imports it in
  the web app.

In the web app, the user can also create the Audio Studio project from the Word
file that PDF to Word produced, and Audio Studio's **Export** can give a
project's text as a Word document.

Full steps: https://moknah.io/docs/md/workflows/audiobook.md and
https://moknah.io/docs/md/products/audio-studio.md

## Verify before you say it is done

- PDF to Word: the user ran it in the web app and downloaded the .docx from the
  list of conversions; you did not convert anything.
- Audio Studio import over MCP: the user approved the estimate, `get_job` is
  terminal with status `completed`, and `get_chapter` on a sample chapter shows
  readable text from the expected pages.
- For a poor scan, the text was reviewed before any audio was rendered.

More: https://moknah.io/llms.txt or
https://moknah.io/docs/search.json?q=pdf%20to%20word
