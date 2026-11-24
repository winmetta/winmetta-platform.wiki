# Book search library text-layer survey

<!-- markdownlint-disable MD060 -->

| Field        | Value                                                        |
| ------------ | ------------------------------------------------------------ |
| Category     | Book search                                                  |
| Tags         | text-layer, ocr, zawgyi, legacy-font, dhamma-library, survey |
| Status       | published                                                    |
| Created by   | Anthropic — Claude Sonnet 5.5                                |
| Date created | 2026-11-24                                                   |
| Last updated | 2026-11-24                                                   |

This page reports which Dhamma Library books can be indexed from the PDF's own text and which need OCR. It is the result of the text-only run described in [Book search text-only extraction on Azure](Book-Search-Azure-Text-Extraction). The full lists are in [Books with a usable text layer](Book-Search-Library-Books-Text), [Legacy-font and Zawgyi books](Book-Search-Library-Books-Legacy-Zawgyi) and [Scanned books](Book-Search-Library-Books-Scanned).

## Table of contents

- [Summary](#summary)
- [How a book is classified](#how-a-book-is-classified)
- [Books by group](#books-by-group)
- [By language](#by-language)
- [By library folder](#by-library-folder)
- [Why pages need OCR](#why-pages-need-ocr)
- [Limitations](#limitations)

## Summary

- **Only 8.7% of the library can be indexed without OCR.** Of 865,454 pages in 3,009 books, 74,984 pages had a usable text layer. The other 790,470 pages need OCR.
- **Almost all of that text is in English books.** Burmese books have usable text on 0.8% of their pages, English books on 24.1%.
- **Most pages have no text layer at all.** 714,476 pages are images with no text. Another 70,301 pages have text in a legacy font and 6,495 have Zawgyi text, which cannot be searched as Unicode.
- **The text-only pass is cheap and quick.** It took 21 minutes on one 4-core Azure VM. The index built from it has 74,984 pages from 359 books (every book with at least one text page).
- **The remaining OCR is the main cost.** At Google Cloud Vision's list price of USD 1.50 per 1,000 pages, the 790,470 pages would cost about USD 1,186. This replaces the earlier estimate of USD 800–1,150, which assumed 15–40% of pages had usable text.

## How a book is classified

The classification uses the indexer's per-page text-layer check (`winmetta-platform/apps/book-search/src/quality.ts`). A page is used as text only if it passes all three checks:

- **Too little text:** fewer than 20 letters. This covers scans, image-only pages and blank pages.
- **Zawgyi:** three or more Zawgyi-only patterns on the page.
- **Legacy font:** three or more private-use characters, or, in a Burmese book, under 10% Myanmar letters with many odd symbols or fewer than three common English words.

A page can fail more than one check. Each book is then placed in one group by the share of its pages that need OCR:

- **All pages have a usable text layer:** no page needs OCR.
- **Under 10% of pages need OCR:** treat as text, with a few pages to OCR later.
- **10–89% of pages need OCR:** a mix.
- **90% or more need OCR:** named by the most common reason: scan or no text layer, legacy font, or Zawgyi.

## Books by group

| Group                                  |     Books |       Pages | Pages with usable text | Pages that need OCR |
| -------------------------------------- | --------: | ----------: | ---------------------: | ------------------: |
| All pages have a usable text layer     |        40 |      11,463 |                 11,463 |                   0 |
| Under 10% of pages need OCR            |       164 |      59,990 |                 58,523 |               1,467 |
| 10–89% of pages need OCR               |        41 |       7,140 |                  4,750 |               2,390 |
| Legacy-font text layer (90%+ of pages) |       386 |      69,025 |                     42 |              68,983 |
| Zawgyi text layer (90%+ of pages)      |        31 |       6,287 |                     48 |               6,239 |
| Scan or no text layer (90%+ of pages)  |     2,347 |     711,549 |                    158 |             711,391 |
| **All books**                          | **3,009** | **865,454** |             **74,984** |         **790,470** |

## By language

| Language | Books |   Pages | Pages with usable text | Share |
| -------- | ----: | ------: | ---------------------: | ----: |
| Burmese  | 2,017 | 572,132 |                  4,351 |  0.8% |
| English  |   992 | 293,322 |                 70,633 | 24.1% |

The language is the one recorded for the book in the library manifest.

## By library folder

| Folder                                     | Books |   Pages | Pages with usable text | Need OCR |
| ------------------------------------------ | ----: | ------: | ---------------------: | -------: |
| ၁၀။ မြန်မာရှား (၁)                         | 1,012 | 299,216 |                  3,016 |  296,200 |
| 14. Rare-Buddhist-Books-2                  |   538 | 148,077 |                  8,365 |  139,712 |
| 13. Rare-Buddhist-Books-1                  |   302 | 105,294 |                 56,775 |   48,519 |
| ၅။ အဋ္ဌကထာ နိဿယ                            |   124 |  55,803 |                      0 |   55,803 |
| ၄။ ပါဠိတော် နိဿယ                           |    78 |  31,089 |                      0 |   31,089 |
| ၁၁။ မြန်မာရှား (၂)                         |   146 |  30,022 |                    250 |   29,772 |
| 17. Roman-Pali                             |   103 |  29,566 |                  4,332 |   25,234 |
| ၉။ ပေမူများ                                |   395 |  28,669 |                  1,375 |   27,294 |
| ၂။ အဋ္ဌကထာ                                 |    63 |  27,575 |                      1 |   27,574 |
| ၈။ ပါဠိမြန်မာ အဘိဓာန်                      |    30 |  26,467 |                      0 |   26,467 |
| ၃။ ဋီကာ                                    |    45 |  20,459 |                      0 |   20,459 |
| ၁။ ပါဠိတော်                                |    42 |  20,054 |                      0 |   20,054 |
| ၇။ ပိဋကတ် မြန်မာပြန်                       |    41 |  17,817 |                      0 |   17,817 |
| ၆။ ဋီကာ နိဿယ                               |    33 |  14,143 |                      0 |   14,143 |
| 15. Pali-Grammar                           |    15 |   3,196 |                    643 |    2,553 |
| 18. Ashin-Kelasa(Arizona)-ရေးပြီးကျမ်းများ |    18 |   2,933 |                    182 |    2,751 |
| 16. JPTS                                   |    21 |   2,854 |                     45 |    2,809 |
| ၁၂။ ပိဋကလမ်းညွှန်                          |     3 |   2,220 |                      0 |    2,220 |

## Why pages need OCR

| Reason                                    |   Pages |
| ----------------------------------------- | ------: |
| Too little text (scan or image-only page) | 714,476 |
| Legacy font                               |  70,301 |
| Zawgyi                                    |   6,495 |

A page can fail more than one check, so the reasons add up to more than the number of pages that need OCR.

## Limitations

- **The check is per page and rule-based.** It was designed to avoid indexing garbage, not to find every wrong page. In a check of the accepted pages, 54 of the 1,347 with Myanmar text (4%), in several books, contained Zawgyi-only glyph code points, below the three-marker limit. A reader should spot-check the accepted Burmese pages before the index is used.
- **English books cannot be checked for legacy fonts.** Text from an old font that extracts as ASCII looks like English, so the check cannot tell it apart.
- **Romanized Pāḷi in Burmese books goes to OCR.** The legacy-font rule sends these pages to OCR, so they are counted as needing OCR even if their text is fine.
- **Page counts come from the PDFs.** Books that failed to download or read would be listed as errors. None occurred in this run.
