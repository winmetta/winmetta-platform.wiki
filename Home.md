# Home

| Field        | Value                          |
| ------------ | ------------------------------ |
| Category     | Overview                       |
| Tags         | wiki, index, winmetta-platform |
| Status       | published                      |
| Created by   | ALO                            |
| Date created | 2026-11-22                     |
| Last updated | 2026-12-08                     |

Welcome to the winmetta-platform wiki. It holds research notes and findings for the [winmetta-platform](https://github.com/winmetta/winmetta-platform) repository. The repository's own docs remain the reference for how the platform works.

## Table of contents

- [Overview](#overview)
- [Book search](#book-search)
- [Burmese text converter](#burmese-text-converter)
- [Pāḷi dictionary](#pāḷi-dictionary)
- [English–Myanmar dictionary](#englishmyanmar-dictionary)

## Overview

- [Home](Home): this page, a directory of every published wiki page.

## Book search

- [Book search OCR benchmark](Book-Search-OCR-Benchmark): compares Tesseract, Google Cloud Vision and Gemini Flash-Lite on hard Burmese and Pāḷi pages, covering error rates, search results, speed and cost, and proposes Cloud Vision as the default engine with Gemini 3.5 Flash-Lite as the fallback.
- [Book search text-only extraction on Azure](Book-Search-Azure-Text-Extraction): how the whole library was read for text on a temporary Azure VM, with the commands, runner script, time and cost.
- [Book search library text-layer survey](Book-Search-Library-Text-Layer-Survey): which books and pages have a usable text layer and which need OCR, by language and folder, with the cost of the remaining OCR.
- [Books with a usable text layer](Book-Search-Library-Books-Text), [Legacy-font and Zawgyi books](Book-Search-Library-Books-Legacy-Zawgyi) and [Scanned books](Book-Search-Library-Books-Scanned): the book-by-book lists.

## Burmese text converter

- [myanmar-tools upstream bug reports](Myanmar-Tools-Upstream-Bug-Reports): two bugs found in Google's myanmar-tools while building the converter package, with a ready-to-file issue text for each and a record of whether they have been reported (not yet, as of 2026-11-26).

## Pāḷi dictionary

- [Pāḷi dictionary: library page mapping](Pali-Dictionary-Library-Page-Mapping): how the dictionary's index entries map to the book PDFs in the Dhamma Library, with every volume's page offset, the six volumes the library lacks (14b, 14c, 22 to 25), and how Tesseract Burmese and a spot check by eye were used to verify the pages.
- [Pāḷi–Myanmar dictionary research](Pali-Myanmar-Dictionary-Research): the audit of the Dhamma Library's dictionary folder `f008` (30 PDFs), an inventory of the open-source dictionary databases downloaded from upstream, cross-dataset findings, the source books identified, schema design for the per-source and master databases, Unicode and transliteration rules, large-file hosting options and architecture options for the mini app.
- [Pāḷi dictionary: go-live runbook](Pali-Dictionary-Go-Live-Runbook): the developer checklist for switching the Pāḷi Dictionary page from sample entries to the real data, checking it, undoing it and moving to a new dataset release.

## English–Myanmar dictionary

- [English–Myanmar dictionary: batch runs](English-Myanmar-Dictionary-Batch-Runs): how the 27 machine-generated batches of the [english-myanmar-dictionary-data](https://github.com/winmetta/english-myanmar-dictionary-data) repository were run with Gemini through `agy`, with time, tokens, problems found, the licence decision (CC BY-SA 4.0) and where the records live.
