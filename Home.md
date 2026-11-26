# Home

| Field        | Value                          |
| ------------ | ------------------------------ |
| Category     | Overview                       |
| Tags         | wiki, index, winmetta-platform |
| Status       | published                      |
| Created by   | ALO                            |
| Date created | 2026-11-22                     |
| Last updated | 2026-11-26                     |

Welcome to the winmetta-platform wiki. It holds research notes and findings for the [winmetta-platform](https://github.com/winmetta/winmetta-platform) repository. The repository's own docs remain the reference for how the platform works.

## Table of contents

- [Overview](#overview)
- [Book search](#book-search)
- [Burmese text converter](#burmese-text-converter)

## Overview

- [Home](Home): this page, a directory of every published wiki page.

## Book search

- [Book search OCR benchmark](Book-Search-OCR-Benchmark): compares Tesseract, Google Cloud Vision and Gemini Flash-Lite on hard Burmese and Pāḷi pages, covering error rates, search results, speed and cost, and proposes Cloud Vision as the default engine with Gemini 3.5 Flash-Lite as the fallback.
- [Book search text-only extraction on Azure](Book-Search-Azure-Text-Extraction): how the whole library was read for text on a temporary Azure VM, with the commands, runner script, time and cost.
- [Book search library text-layer survey](Book-Search-Library-Text-Layer-Survey): which books and pages have a usable text layer and which need OCR, by language and folder, with the cost of the remaining OCR.
- [Books with a usable text layer](Book-Search-Library-Books-Text), [Legacy-font and Zawgyi books](Book-Search-Library-Books-Legacy-Zawgyi) and [Scanned books](Book-Search-Library-Books-Scanned): the book-by-book lists.

## Burmese text converter

- [myanmar-tools upstream bug reports](Myanmar-Tools-Upstream-Bug-Reports): two bugs found in Google's myanmar-tools while building the converter package, with a ready-to-file issue text for each and a record of whether they have been reported (not yet, as of 2026-11-26).
