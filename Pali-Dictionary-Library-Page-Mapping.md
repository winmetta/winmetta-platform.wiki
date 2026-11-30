# Pāḷi dictionary: library page mapping

<!-- markdownlint-disable MD060 -->

| Field        | Value                                                                |
| ------------ | -------------------------------------------------------------------- |
| Category     | Pāḷi dictionary                                                      |
| Tags         | pali-dictionary, dhamma-library, page-links, tesseract, ocr, burmese |
| Status       | draft                                                                |
| Created by   | Anthropic — Claude Sonnet 5.5                                        |
| Date created | 2026-11-30                                                           |
| Last updated | 2026-11-30                                                           |

This page records how the Pāḷi Dictionary's index entries (the extracted data, called the master data below) are mapped to the book PDFs in the Dhamma Library, so that "Volume 03 · page 374" opens the PDF at the right page. It lists every volume with its offset, the volumes the library lacks, and the method (Tesseract Burmese to read the printed page number, then a spot check by eye) so the work can be repeated for a new volume or a re-scan. The code is [`books.ts`](https://github.com/winmetta/winmetta-platform/blob/main/apps/web/src/lib/pali-dictionary/books.ts) and the repository's own description is the "Index-only entries" section of [`docs/pali-dictionary.md`](https://github.com/winmetta/winmetta-platform/blob/main/docs/pali-dictionary.md).

## Table of contents

- [Summary](#summary)
- [How the dictionary data points at a book](#how-the-dictionary-data-points-at-a-book)
- [Volume mapping](#volume-mapping)
- [Missing volumes](#missing-volumes)
- [How the offsets were found](#how-the-offsets-were-found)
- [Spot check: the hundreds flip](#spot-check-the-hundreds-flip)
- [Pitfalls](#pitfalls)
- [Adding or fixing a volume](#adding-or-fixing-a-volume)
- [Limitations and open work](#limitations-and-open-work)

## Summary

- Two sources have only a volume and a printed page, no definition or a book-based one: `pitaka-lamnyun` (ပိဋကလမ်းညွှန်, 3 volumes, 18,398 entries, all linked) and `tipitaka-abhidhana` (31 volumes, 217,502 entries with a page).
- A link is `<library CDN>/<library file key>#page=<printed page + offset>`. The offset differs per volume because the scans have front matter, and in 7 volumes it changes by two pages inside the volume.
- Of the Abhidhāna entries, 175,088 (80.5%) link, 40,973 (18.8%) are in 6 volumes that are not in the library (14b, 14c, 22 to 25), and 1,441 (0.7%) have no link because their page falls in a stretch where the offset changes or outside the part that was verified.
- A wrong page is worse than none, so a page is linked only when its offset was verified. Verified on 2026-11-30.

## How the dictionary data points at a book

An entry in a dictionary shard (`.cache/pali-dictionary/<version>/s/*.json`, built from the sources) is `{s, d, v, g}`: the source id, the definition (empty for the guide), the **volume code** `v` and the **printed page** `g`. Volume codes are strings: `01` to `25`, plus `4a`, `4b`, `4c`, `14b` and `14c`. The library's own file names number the Abhidhāna files `၀၁` to `၂၃` in order, so the library file number and the dictionary code differ:

- Library files `၀၁` to `၀၃` are volumes 01 to 03.
- Library files `၀၄`, `၀၅`, `၀၆` are volume 4 in three parts, `4a`, `4b`, `4c` (the file names say `၄ (၁)`, `၄ (၂)`, `၄ (၃)`).
- Library files `၀၇` to `၂၃` are volumes 05 to 21. Volume 14 is the file `၁၄ (၁)` only: the library has no `၁၄ (၂)` or `၁၄ (၃)`, which would be `14b` and `14c`.

The library manifest (`apps/web/src/library/manifest.json`) gives each file's key and page count. `books.ts` keeps, per source and volume code, the library key, the offset or `spans`, and the PDF's page count (a link is dropped if the page would be past the end of the PDF). A unit test checks that every key in `books.ts` exists in the manifest. The link is built with the library's `fileUrl` on the CDN address, then `#page=N`, which the PDF viewer opens at the N-th PDF page (counted from 1).

## Volume mapping

Offset is the number to add to the printed page to get the PDF page. A range such as `7–1167 → 8` means printed pages 7 to 1167 use offset 8; printed pages outside the listed ranges are not linked. Read on 2026-11-30. Entries and the last printed page come from the dictionary data (version 0.2.0).

### Abhidhāna (`tipitaka-abhidhana`)

| Dictionary volume | Library file                               | PDF pages | Last printed page in the dictionary | Entries | Offset (printed page → PDF page)                   |
| ----------------- | ------------------------------------------ | --------: | ----------------------------------: | ------: | -------------------------------------------------- |
| 01                | `၀၁။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁ (အ).pdf`          |       914 |                                 785 |   8,150 | one offset: +120                                   |
| 02                | `၀၂။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၂ (အနု).pdf`         |       898 |                                 879 |   7,189 | one offset: +18                                    |
| 03                | `၀၃။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၃ (အဗျဂ္ဂ).pdf`      |      1177 |                                1167 |  11,726 | 7–1167 → 8                                         |
| 4a                | `၀၄။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၄ (၁) (အာ).pdf`     |       863 |                                 818 |   7,524 | one offset: +42                                    |
| 4b                | `၀၅။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၄ (၂) (ဥဒ).pdf`     |       679 |                                 664 |   6,654 | 3–369 → 16; 381–663 → 14                           |
| 4c                | `၀၆။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၄ (၃) (ဦ).pdf`      |       736 |                                 708 |   4,881 | one offset: +27                                    |
| 05                | `၀၇။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၅ (က).pdf`          |       883 |                                 824 |   8,015 | one offset: +54                                    |
| 06                | `၀၈။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၆ (ကိလေသ).pdf`       |      1039 |                                1015 |  11,424 | one offset: +22                                    |
| 07                | `၀၉။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၇ (စ).pdf`          |       863 |                                 788 |   6,875 | 5–551 → 60; 555–779 → 62                           |
| 08                | `၁၀။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၈ (ဆိဒ္ဒ ).pdf`       |       850 |                                 806 |   6,441 | 5–206 → 40; 208–775 → 42                           |
| 09                | `၁၁။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၉ (တ).pdf`          |       893 |                                 837 |   6,804 | one offset: +52                                    |
| 10                | `၁၂။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၀ (ဒ).pdf`         |       981 |                                 930 |   7,360 | one offset: +48                                    |
| 11                | `၁၃။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၁ (ဓ).pdf`         |       769 |                                 688 |   5,662 | one offset: +80                                    |
| 12                | `၁၄။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၂ (နိက္ခိတ္တ ).pdf`    |      1123 |                                1084 |   7,021 | one offset: +37                                    |
| 13                | `၁၅။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၃ (ပ).pdf`         |       896 |                                 865 |   7,279 | one offset: +30                                    |
| 14                | `၁၆။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၄ (၁) (ပဋိဘံသု ).pdf` |       820 |                                 799 |   5,216 | one offset: +21                                    |
| 15                | `၁၇။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၅ (ဖ).pdf`         |       853 |                                 820 |   9,320 | 5–817 → 28                                         |
| 16                | `၁၈။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၆ (မ).pdf`         |       890 |                                 862 |  10,381 | 5–855 → 26                                         |
| 17                | `၁၉။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၇ (ယ).pdf`         |       873 |                                 821 |   6,494 | 5–55 → 22; 61–105 → 20; 115–329 → 18; 341–807 → 16 |
| 18                | `၂၀။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၈ (လ).pdf`         |       888 |                                 870 |   7,817 | 9–219 → 18; 225–867 → 16                           |
| 19                | `၂၁။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၁၉ (ဝါ).pdf`        |       976 |                                 960 |   9,251 | one offset: +17                                    |
| 20                | `၂၂။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၂၀ (ဝိ).pdf`         |       943 |                                 913 |   7,124 | 3–307 → 30; 311–913 → 28                           |
| 21                | `၂၃။ တိပိဋကပါဠိမြန်မာအဘိဓာန် ၂၁ (သံသ).pdf`        |       923 |                                 962 |   7,921 | 7–41 → 28; 47–285 → 26; 289–895 → 24               |
| 14b               | none in the library                        |         – |                                 924 |   6,854 | not mapped                                         |
| 14c               | none in the library                        |         – |                                1077 |   9,606 | not mapped                                         |
| 22                | none in the library                        |         – |                                 894 |   7,287 | not mapped                                         |
| 23                | none in the library                        |         – |                                 745 |   6,463 | not mapped                                         |
| 24                | none in the library                        |         – |                                 681 |   6,872 | not mapped                                         |
| 25                | none in the library                        |         – |                                 432 |   3,891 | not mapped                                         |

### Guide (`pitaka-lamnyun`)

The guide's three volumes each have one steady offset, so all entries link. Volume 03's PDF is the printed page itself (offset 0).

| Guide volume | Library file     | PDF pages | Last printed page | Entries | Offset          |
| ------------ | ---------------- | --------: | ----------------: | ------: | --------------- |
| 01           | `ပိဋကလမ်းညွှန် ၁.pdf` |       779 |               692 |   4,870 | one offset: +20 |
| 02           | `ပိဋကလမ်းညွှန် ၂.pdf` |       738 |               698 |   3,979 | one offset: +14 |
| 03           | `ပိဋကလမ်းညွှန် ၃.pdf` |       703 |               702 |   9,549 | one offset: +0  |

## Missing volumes

The library has 21 numbered Abhidhāna volumes (23 files, as volume 4 is in three parts) but the dictionary data has 31 volumes. Six have no PDF in the library:

| Dictionary volume | Entries | Last printed page | What is missing                                              |
| ----------------- | ------: | ----------------: | ------------------------------------------------------------ |
| 14b               |   6,854 |               924 | the second part of volume 14 (the library has `၁၄ (၁)` only) |
| 14c               |   9,606 |              1077 | the third part of volume 14                                  |
| 22                |   7,287 |               894 | the library stops at volume 21                               |
| 23                |   6,463 |               745 | as above                                                     |
| 24                |   6,872 |               681 | as above                                                     |
| 25                |   3,891 |               432 | as above                                                     |

Together that is 40,973 entries, 18.8% of the Abhidhāna entries with a page. Other findings from the same check:

- Only `pitaka-lamnyun` and `tipitaka-abhidhana` entries carry a volume and a page. The library's other dictionaries and indexes are not mapped here. For the wider audit of the library's dictionary PDFs see [Pāḷi–Myanmar Dictionary Research](Pali-Myanmar-Dictionary-Research).
- Volume 21's library PDF has 923 pages but the dictionary data names printed page 962, so the file may be missing about 40 pages, or the data may carry a wrong page. Its entries past printed page 895 are not linked.
- Volume 08 has no link past printed page 775. The per-volume count of entries without a link is under [Limitations and open work](#limitations-and-open-work).

**TODO:** upload the PDFs for volumes 14b, 14c, 22, 23, 24 and 25 to the Dhamma Library (they have to come from the owners of the scans), then map each with the method below.

## How the offsets were found

The printed page number sits in the middle of the page header, on every page of these books. The method reads that number with Tesseract's Burmese model on a sample of PDF pages, takes the difference from the PDF page number, and checks the result by eye. Everything is done in a scratch folder outside the repository; the PDFs (about 2.4 GB for 10 volumes) are deleted afterwards. The tools are `curl`, `pdfinfo` and `pdftoppm` (poppler), `tesseract`, and Python with Pillow and NumPy (run with `uv run --with pillow --with numpy python script.py`).

### 1. Get the PDF

The file is at `https://dhamma-library.b-cdn.net/` plus the manifest key with each path segment URL-encoded (keys use Burmese digits, so a key typed with Latin digits returns HTTP 404). Download it with `curl -sS -o vol.pdf <url>` and confirm it is whole with `pdfinfo vol.pdf` (a half-downloaded file fails here; delete and download again). `pdfinfo` also gives the real page count, which must match the manifest.

### 2. Install the Burmese model

Download `mya.traineddata` from the `tesseract-ocr/tessdata_fast` repository into a folder of your own and pass it with `--tessdata-dir`; `tesseract --list-langs --tessdata-dir <folder>` must list `mya`. The same model is used for book search, whose cache keeps it in `.cache/book-search/tessdata`. With a custom tessdata folder, use `-c tessedit_create_tsv=1` to get TSV output (the `tsv` config name is not found there).

### 3. Crop the header

Render only the top of one page: `pdftoppm -f P -l P -scale-to-x 700 -scale-to-y -1 -y 0 -H 130 -png vol.pdf crop`. The header's height differs between volumes and within one, so a fixed crop box cuts the number off. Find the band instead:

1. Keep the middle of the page (30% to 70% of the width) and mark pixels darker than 140.
2. Find the first row, from row 5 down, that has ink, and follow the rows below it that have ink: that is the header band.
3. Reject it if it is taller than 60 px or wider than 260 px (a title, a rule or a text line, not a number).
4. Crop it tight, enlarge 3 times, and paste it on a white page with a 30 px margin.

### 4. Read the number

```bash
tesseract band.png - --tessdata-dir <folder> -l mya --psm 7 \
  -c tessedit_char_whitelist=၀၁၂၃၄၅၆၇၈၉
```

`--psm 7` reads one line, and the whitelist keeps only Burmese digits. Accept a result only if it is 1 to 4 digits, then convert to a number. Keep only the stdout: Tesseract writes warnings to stderr, and mixed into a file they broke parsing.

### 5. Sample and take the mode

Read 18 pages spread evenly from 12% to 96% of the PDF first. If the offset (PDF page minus printed number) is the same on all of them, the volume has one offset: use it. If it differs, read about every second PDF page, take the most common offset in each stretch, and treat a change of the mode as a change of offset. Write each stretch as `[first printed page, last printed page, offset]`. Leave the printed pages between two stretches out: the change happened somewhere there, and a link there could be two pages off.

## Spot check: the hundreds flip

OCR is not enough. Tesseract's Burmese model confuses `၄`, `၆` and `၈`, so an offset that looks two pages different in one reading can be an OCR error, not a real change, and a real two-page change can look like noise. The check that settled this is by eye on a number that is easy to read, the hundreds flip: find the PDF page where the printed number goes from `၉၉` to `၁၀၀`.

1. For the offset `o` you found, render the headers of PDF pages `99+o`, `100+o` (and a couple on each side) and put them in one contact sheet, each cell labelled with its PDF page. A strip of the header at 2.5 times size is enough.
2. The header of `99+o` must read `၉၉` and `100+o` must read `၁၀၀`. If `၁၀၀` appears at `98+o` or `102+o`, the offset at that point is off by two.
3. Repeat at other hundreds (200, 300, 500, 700 and so on) and at both sides of every change you recorded. A drift of two pages that appears between two hundreds and stays is real.

Done on 2026-11-30 for the 10 volumes that were mapped in the second batch (volumes 03 at printed 200, 500, 600 and 1100; 4b at 200, 300 and 500; 07 at 200, 500 and 700; 08 at 100, 500 and 700; 15 at 100, 300 and 700; 16 at 300, 500 and 700; 17 at 100, 200, 400 and 700; 18 at 100 and 500; 20 at 200, 500 and 800; 21 at 100, 500 and 800). These checks confirmed that the two-page changes in volumes 4b, 07, 08, 17, 18, 20 and 21 are real and that 03, 15 and 16 have one steady offset. The links were not opened against the live CDN.

## Pitfalls

- **Do not assume how a volume is numbered.** The guide's volumes 1 and 2 were first assumed to restart their numbering and left unlinked; reading them showed one steady offset each (20 and 14).
- **A fixed crop box does not find the number.** The header position varies; use the header-band detector.
- **OCR confuses `၄`, `၆` and `၈`.** Never trust one reading; use the mode of many, then the hundreds flip.
- **The library's file number is not the dictionary's volume code** (volume 4 is three files; volume 14 has one of three).
- **A PDF can be shorter than the data says** (volume 21): clamp by the PDF's page count and ask for the missing pages.
- **Check a download before using it** with `pdfinfo`.
- **Keep the PDFs and scripts out of the repository and out of `/tmp` copies of a checkout**; use a scratch folder and delete it afterwards.

## Adding or fixing a volume

1. Check the library has the file (manifest) and note its page count; map it to the dictionary's volume code as in the second section.
2. Read the offset with steps 1 to 5 above and verify it with the hundreds flip.
3. Add or edit the entry in [`books.ts`](https://github.com/winmetta/winmetta-platform/blob/main/apps/web/src/lib/pali-dictionary/books.ts): the key, `pages`, and `offset` or `spans`.
4. Add a unit test in `books.test.ts` for one page that links and one in a gap that does not.
5. Update the "Index-only entries" section of `docs/pali-dictionary.md` and the table on this page.
6. If the library replaces a PDF (a re-scan, or the missing pages of volume 21 added), redo the check for that volume.

## Limitations and open work

- 1,441 Abhidhāna entries (0.7%) have no link: volume 08 has 419 (past printed page 775 and around the change at 206 to 208), volume 17 has 275, volume 18 has 136, volume 16 has 119, volume 4b has 117, volume 21 has 116, volume 07 has 93, volume 15 has 83, volume 03 has 52, volume 20 has 23 and volume 19 has 8. They are either in a zone where the offset changes or at the start or end of a volume.
- Open: read the exact page of each change in volumes 4b, 07, 08, 17, 18, 20 and 21 (every page of each gap) and close the gaps in `spans`.
- Open: upload volumes 14b, 14c, 22, 23, 24 and 25 to the library and map them.
- Open: find out whether volume 21's PDF is missing pages.
- The offsets describe the library's current files. A replaced PDF can shift them.
