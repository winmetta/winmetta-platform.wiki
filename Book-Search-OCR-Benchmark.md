# Book search OCR benchmark

| Field        | Value                                                                          |
| ------------ | ------------------------------------------------------------------------------ |
| Category     | Book search                                                                    |
| Tags         | ocr, burmese, pali, tesseract, google-cloud-vision, gemini, benchmark, pricing |
| Status       | published                                                                      |
| Created by   | Anthropic — Claude Opus 5.5                                                    |
| Date created | 2026-11-22                                                                     |
| Last updated | 2026-11-22                                                                     |

This page compares OCR engines for Burmese and Pāḷi pages in [book search](https://github.com/winmetta/winmetta-platform/blob/f497ccc5592f05eb5075daa45ea219eab813f3db/docs/book-search.md). It covers local Tesseract (the current engine), Google Cloud Vision, Gemini 3.1 Flash-Lite and Gemini 3.5 Flash-Lite through Vertex AI, and two command-line AI agents. The aim is to choose a default engine and a fallback. All runs took place on 2026-11-22. The scores are provisional: no Burmese reader has proofread the reference transcriptions yet.

[Burmese OCR review · Win Metta.pdf](https://github.com/user-attachments/files/35264653/Burmese.OCR.review.Win.Metta.pdf)

## Table of contents

- [Summary](#summary)
- [What was tested](#what-was-tested)
- [How pages were scored](#how-pages-were-scored)
- [Results by page group](#results-by-page-group)
- [Results by page](#results-by-page)
- [What the errors look like](#what-the-errors-look-like)
- [Search results](#search-results)
- [English and romanized Pāḷi pages](#english-and-romanized-pāḷi-pages)
- [Speed](#speed)
- [Cost](#cost)
- [Recommendation](#recommendation)
- [Limitations and open work](#limitations-and-open-work)

## Summary

- **Cloud Vision had the lowest error rate:** 3.7% across eight hard Burmese pages, compared with 38.6% for Tesseract.
- **Gemini Flash-Lite** came in at 6.6% (3.5) and 7.5% (3.1). Both did better than Cloud Vision on the hardest legacy-font page, where Cloud Vision put the text in the wrong reading order.
- **3.5 vs 3.1:** most of the gap between the two Gemini models comes from one page, where 3.1 left out a whole line. On the other seven pages the two are about equal.
- **Cost:** at list price, 3.5 Flash-Lite costs about USD 2.33 per 1,000 pages, compared with about USD 1.45 for 3.1 Flash-Lite and USD 1.50 for Cloud Vision.
- **Proposal:** use Cloud Vision as the default engine and Gemini 3.5 Flash-Lite as the fallback for pages where Cloud Vision gets the layout wrong. The decision is still open until a reader proofreads the references.

## What was tested

The sample is 20 pages from five books in the Azure pilot. The eight Burmese pages that have reference transcriptions were chosen as hard cases: in each Burmese group, the two pages where Tesseract was least confident, plus two pages that showed spelling and punctuation differences in the pilot. They do not estimate accuracy across the whole library.

| Group                                      | Pages |                 With a reference |
| ------------------------------------------ | ----: | -------------------------------: |
| Legacy-font Burmese (verse and prose)      |     6 |                                2 |
| Noisy scanned Burmese                      |     6 |                                3 |
| Burmese with Pāḷi terms and quotations     |     3 |                                3 |
| English with romanized Pāḷi and diacritics |     4 | compared with the PDF text layer |
| Blank control page                         |     1 |                              n/a |

Every engine read the same 300 DPI grayscale PNG images, checked against their SHA-256 hashes.

| Engine                       | Settings                                                                                                                                                                                                                   |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tesseract 5.5.4              | `mya+eng` from pinned `tessdata_best`, page segmentation mode 3, the current indexer ([`ocr.ts`](https://github.com/winmetta/winmetta-platform/blob/f497ccc5592f05eb5075daa45ea219eab813f3db/apps/book-search/src/ocr.ts)) |
| Google Cloud Vision          | `DOCUMENT_TEXT_DETECTION`, automatic language detection, no hints                                                                                                                                                          |
| Gemini 3.1 Flash-Lite        | Vertex AI global endpoint, minimal thinking, a prompt asking for a verbatim Unicode transcription in reading order                                                                                                         |
| Gemini 3.5 Flash-Lite        | Same prompt and settings as 3.1; run on the eight pages with references only                                                                                                                                               |
| Claude Haiku 5.5, GPT-6 Luna | Run through their command-line agents on the eight pages with references, for comparison only                                                                                                                              |

Each engine sent one request per page, with no retries. Every request succeeded.

## How pages were scored

The score is the character error rate (CER): the smallest number of character edits that turns the engine's output into the reference, divided by the number of characters in the reference. Both texts are normalized to Unicode NFC and all whitespace is removed. Spelling, diacritics, digits, punctuation and the order of the text all count. A page whose lines come out in the wrong order scores badly even when every word is right.

The eight references were transcribed by an AI directly from the page images, without looking at any OCR output. They have not been proofread by a Burmese reader. Archaic verse, stacked Pāḷi letters, names and punctuation are the least certain parts.

## Results by page group

Character error rate, lower is better. These are pooled rates: total edits divided by total reference characters in the group.

| Group                         | Characters | Tesseract | Cloud Vision | Gemini 3.1 Flash-Lite | Gemini 3.5 Flash-Lite | Haiku 5.5 CLI | GPT-6 Luna CLI |
| ----------------------------- | ---------: | --------: | -----------: | --------------------: | --------------------: | ------------: | -------------: |
| Legacy-font Burmese (2 pages) |      1,518 |    44.33% |       15.02% |                 9.49% |             **9.42%** |        14.10% |         38.21% |
| Scanned Burmese (3 pages)     |      4,514 |    39.30% |    **3.43%** |                 8.26% |                 9.19% |         6.29% |         47.47% |
| Burmese/Pāḷi (3 pages)        |      5,130 |    36.26% |    **0.60%** |                 6.16% |                 3.43% |         1.73% |         40.25% |
| **All eight pages**           |     11,162 |    38.59% |    **3.71%** |                 7.46% |                 6.58% |         5.26% |         42.90% |

## Results by page

| Page                             | Tesseract | Cloud Vision | Gemini 3.1 Flash-Lite | Gemini 3.5 Flash-Lite |
| -------------------------------- | --------: | -----------: | --------------------: | --------------------: |
| Legacy-font Burmese, PDF page 8  |    56.22% |       38.76% |             **8.85%** |                 9.81% |
| Legacy-font Burmese, PDF page 22 |    39.82% |    **6.00%** |                 9.73% |                 9.27% |
| Scanned Burmese, PDF page 2      |    31.78% |    **2.41%** |                 6.17% |                 6.48% |
| Scanned Burmese, PDF page 7      |    31.04% |    **2.09%** |                 8.25% |                 9.09% |
| Scanned Burmese, PDF page 21     |    55.02% |    **5.81%** |                10.11% |                11.69% |
| Burmese/Pāḷi, PDF page 29        |    50.58% |    **0.68%** |                 3.73% |                 3.60% |
| Burmese/Pāḷi, PDF page 35        |    19.09% |    **0.88%** |                 4.61% |                 3.86% |
| Burmese/Pāḷi, PDF page 64        |    39.18% |    **0.34%** |                 9.06% |                 2.99% |

## What the errors look like

- **Cloud Vision gets two-column layouts in the wrong order.** Legacy-font page 8 is a glossary: each row has a headword on the left and its definition on the right. Cloud Vision listed several headwords before their definitions, and placed the page header after the fourth headword. Every word can still be found by search, but the error rate counts the order. Rearranging Cloud Vision's lines into print order brought its rate down from 38.76% to 6.46%, and removing a stray watermark word brought it to 4.78%. Both Gemini models kept each headword with its definition.
- **Gemini 3.1 Flash-Lite can leave out a line.** On Burmese/Pāḷi page 64, it skipped a line of about 106 characters, starting ဘာမျှအကျိုးမရှိ၊ ယောဂီအချင်းချင်း. None of the words on a skipped line can be found by search, which is worse than scattered spelling errors. Gemini 3.5 Flash-Lite kept the line. Without this page, 3.1 had slightly fewer errors than 3.5 (645 vs 672).
- **Tesseract adds stray Latin letters to Burmese text.** Across the 15 Burmese pages, Tesseract's output contained 1,242 ASCII letters and Cloud Vision's 99. Some of these are real Latin text on the page, such as an ebook credit. On Burmese/Pāḷi page 35, Cloud Vision read မိစ္ဆာဒိဋ္ဌိ and ဗုဒ္ဓဘာသိတ cleanly where Tesseract did not.
- **Engines spell one legacy character differently.** On scanned page 2, Tesseract output သြဝါဒ and Cloud Vision ဩဝါဒ. Each query spelling found its page only with the engine that used the same spelling. Search should treat these two spellings as the same, whichever engine is chosen.
- **The blank control page produced no text** from Tesseract, Cloud Vision or Gemini 3.1 Flash-Lite. The other engines were not run on it.

## Search results

Two copies of the five pilot books' search index (285 physical pages each) were built: one with the 16 selected OCR pages read by Tesseract, the other with them read by Cloud Vision. All other pages were the same. Both indexes passed SQLite integrity checks, and every result linked to the correct physical page.

| Measure                                                        | Tesseract index | Cloud Vision index |
| -------------------------------------------------------------- | --------------: | -----------------: |
| Existing golden queries with the expected page in the top five |           14/15 |              13/15 |
| Golden queries that target the changed OCR pages               |             4/4 |                3/4 |
| Three queries written from the page images                     |             1/3 |                1/3 |

The one query Cloud Vision missed is the spelling difference on scanned page 2, described above. The golden queries were taken from text that Tesseract had indexed, which favours Tesseract. A fair comparison needs queries written by readers. No Gemini index has been built yet.

## English and romanized Pāḷi pages

On four English pages with romanized Pāḷi, each engine's output was compared with the PDF's own text layer (8,700 characters). This measures how closely the output matches the text layer, not true accuracy. Book search already uses the text layer on these pages.

| Engine                | Edits |  Rate |
| --------------------- | ----: | ----: |
| Tesseract             |    97 | 1.11% |
| Cloud Vision          |    95 | 1.09% |
| Gemini 3.1 Flash-Lite |   129 | 1.48% |

## Speed

Median time per request on the eight pages with references:

| Engine                | Median |
| --------------------- | -----: |
| Cloud Vision          |  1.9 s |
| Gemini 3.1 Flash-Lite |  4.1 s |
| Gemini 3.5 Flash-Lite |  4.2 s |
| Haiku 5.5 CLI         | 15.2 s |
| GPT-6 Luna CLI        | 22.3 s |

On all 20 pages, Tesseract took a median of 3.5 s per page on a local machine, with four pages in parallel. The cloud and agent times include the network round trip, and the agent times include starting the agent. None of these figures measures throughput for the whole library.

## Cost

List prices in USD, checked on 2026-11-22. The Gemini figures per 1,000 pages come from the actual token counts on the eight pages with references: about 1,200 input tokens per page, and 769 output tokens per page for 3.1 vs 790 for 3.5. Neither model used thinking tokens at the minimal setting. Output tokens make up about three quarters of the Gemini cost.

|                                     | Cloud Vision                                            | Gemini 3.1 Flash-Lite                 | Gemini 3.5 Flash-Lite                 |
| ----------------------------------- | ------------------------------------------------------- | ------------------------------------- | ------------------------------------- |
| Price                               | 1.50 per 1,000 pages, first 1,000 pages each month free | 0.25 input, 1.50 output per 1M tokens | 0.30 input, 2.50 output per 1M tokens |
| Per 1,000 pages                     | 1.50                                                    | about 1.45                            | about 2.33                            |
| Per 1,000 pages, batch (half price) | n/a                                                     | about 0.73                            | about 1.17                            |

These are estimates, not billed charges. The Gemini prices are from [Google's Gemini API pricing page](https://aistudio.google.com/docs/pricing). Google's Vertex AI pricing page did not load when checked, but [third-party price trackers](https://www.requesty.ai/models/vertex/gemini-3.5-flash-lite) list the same prices for the Vertex global endpoint. Cloud Vision prices are from [Cloud Vision pricing](https://cloud.google.com/vision/pricing). Third-party sources also report that Gemini 3.1 Flash-Lite shuts down on 2027-05-07, with 3.5 Flash-Lite as its replacement ([BenchLM](https://benchlm.ai/google/api-pricing)). Google has not confirmed this on its own pages.

## Recommendation

- **Default engine: Cloud Vision.** It had the lowest error rate on seven of the eight pages and is about as cheap as the Gemini models.
- **Fallback: Gemini 3.5 Flash-Lite**, for pages where Cloud Vision gets the reading order wrong, such as two-column glossaries and verse. Compared with 3.1 Flash-Lite, it costs about USD 0.90 more per 1,000 pages, did not skip a line in this sample, and is the model reported to replace 3.1.
- **Search normalization:** treat သြ and ဩ as the same in search, whichever engine is chosen.

## Limitations and open work

- **A Burmese reader needs to proofread the eight reference transcriptions.** Once that is done, score every engine again with the same script. Until then, the differences between Gemini 3.1, Gemini 3.5 and Haiku are within the uncertainty of the references.
- **The sample is small and chosen for difficulty:** eight scored pages from three books. It does not estimate accuracy across the whole library.
- **The rules for using the fallback are still open:** for example, Cloud Vision's confidence, layout signals, or always using it for some books.
- **No index has been built from Gemini output yet.** Compare indexes using queries written by readers, not only the golden queries.
- **Gemini 3.5 Flash-Lite was run only on the eight pages with references.** The other twelve pages and the English and Pāḷi comparison are still to run.
