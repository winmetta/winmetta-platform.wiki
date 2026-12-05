# Pāḷi–Myanmar Dictionary Research

| Field        | Value                                            |
| ------------ | ------------------------------------------------ |
| Category     | Pāḷi dictionary                                  |
| Tags         | pali, dictionary, burmese, f008, sqlite, dataset |
| Status       | published                                        |
| Created by   | Google — Gemini 4 Hydrogen                       |
| Date created | 2026-11-26                                       |
| Last updated | 2026-12-01                                       |

Comprehensive research and forensic audit of Pāḷi–Myanmar (ပါဠိ-မြန်မာ) and Theravāda Buddhist reference dictionaries for building Win Metta's Pāḷi–Myanmar dictionary mini app and the standalone open-data repository [`winmetta/pali-myanmar-dictionaries`](https://github.com/winmetta/pali-myanmar-dictionaries). Covers the Dhamma Library folder [`f008`](https://app.winmetta.org/my/dhamma-library/folders/f008/) PDF audit, an exhaustive inspection of `6.2 GB` of downloaded open-source databases and corpora across 10 upstream ecosystems, source-book identification, cross-dataset deduplication proofs, schema design, Unicode/transliteration rules, and large-file distribution choices.

## Table of contents

- [Dhamma Library folder f008 audit](#dhamma-library-folder-f008-audit)
- [Downloaded upstream files inventory](#downloaded-upstream-files-inventory)
- [Forensic cross-dataset findings](#forensic-cross-dataset-findings)
- [Complete catalog of identified source books and book groups](#complete-catalog-of-identified-source-books-and-book-groups)
- [Tipiṭaka Abhidhān 29-book coverage analysis](#tipiṭaka-abhidhān-29-book-coverage-analysis)
- [Schema design for per-source and master databases](#schema-design-for-per-source-and-master-databases)
- [Unicode normalization, Pāḷi transliteration, and deduplication rules](#unicode-normalization-pāḷi-transliteration-and-deduplication-rules)
- [Large-file hosting comparison](#large-file-hosting-comparison)
- [Architecture options for winmetta-platform](#architecture-options-for-winmetta-platform)

---

## Dhamma Library folder f008 audit

Folder `f008` (`၈။ ပါဠိမြန်မာ အဘိဓာန်`) on [app.winmetta.org](https://app.winmetta.org/my/dhamma-library/folders/f008/) holds **30 PDFs** totaling **26,467 pages**. In the `winmetta-platform` text-only extraction survey (`2026-11-24`), **0 pages** had usable Myanmar Unicode text in the `book-search` index:

- **24,603 pages (28 PDFs) — `too_little_text`:** Scanned image-only PDFs with no embedded text layer:
  - 23 PDFs of _တိပိဋက ပါဠိ-မြန်မာ အဘိဓာန်_ (Vols. 1–21, including parts 4(1)–4(3); note the complete printed series released through 2023 spans **25 volumes bound as 29 books**, adding parts 14(1)–14(3) and Vols. 22–25)
  - 3 PDFs of _ပါဠိပဒ ပိဋကကျမ်းညွန်း_ (Vols. 1–3)
  - 1 PDF of _ဝိသုဒ္ဓါရုံအဘိဓာန် ၂_ (456 pages)
  - 1 PDF of _ပိဋကတ်သုံးပုံသရုပ်စုံအဘိဓာန် (ဓမ္မဗိမာန်အဖွဲ့)_ (1,033 pages)
- **1,864 pages (2 PDFs) — `legacy_font`:** Embedded text layer uses legacy non-Unicode glyph encodings:
  - _၂၇။ ပါဠိမြန်မာအဘိဓာန် (ဦးဟုတ်စိန်)_ (1,208 pages)
  - _၃၀။ သုတေသနသရုပ်ပြအဘိဓာန် (အရှင်ဩဘာသာဘိဝံသ)_ (656 pages)

### Mapping `f008` books to external open-source digitizations

After the second-round web crawl (`2026-11-26` / `2026-11-27`), **27 of the 30 `f008` PDFs** have complete external digitizations, **1 (`#28`)** has partial external digitization (`~6,778` entries), and **only 3 (`#24–26`)** remain un-digitized externally:

| Books in `f008` (PDF count) | Digitized externally? | Best Upstream Source(s) & Notes |
| --- | --- | --- |
| **1–23. တိပိဋက ပါဠိ-မြန်မာ အဘိဓာန်** (23 PDFs in `f008`; 29 books in full 25-vol series) | **Yes (all 29 books)** | Proofed text for 24 of 29 books in [`pndaza/Tipitaka_Pali_Android`](https://github.com/pndaza/Tipitaka_Pali_Android) (`tipitaka_pali.db`, `book=1`); page index for all 29 books in [`pndaza/tipitaka_abidan_cross_platform`](https://github.com/pndaza/tipitaka_abidan_cross_platform); 2026 OCR + `pdf_page` for all 29 books (including missing `14c, 20, 21, 24, 25`) in [`bthar-mx/tipitaka-abhidhana`](https://github.com/bthar-mx/tipitaka-abhidhana). |
| **24–26. ပါဠိပဒ ပိဋကကျမ်းညွန်း** (Vols. 1–3, 3 PDFs) | **Not found** | Exhaustive Pāḷi word-to-Tipiṭaka concordance. Not yet digitized in open-source SQLite/JSON. _(Note: [`pndaza/Pitaka_Guide`](https://github.com/pndaza/Pitaka_Guide) is a different 3-volume work, ဆရာတော် ဦးသီဟဗလ's ပိဋကလမ်းညွှန်.)_ |
| **27. ပါဠိမြန်မာအဘိဓာန် (ဦးဟုတ်စိန်)** (1 PDF) | **Yes** | Complete `60,782`-entry Unicode HTML edition (with English & botanical glosses) in `pndaza/Tipitaka_Pali_Android` (`tipitaka_pali.db`, `book=2`); also in `pndaza/pali-myanmar-dictionary` (`book=2`), `pndaza/tipitaka.app` (`my-u-hoke-sein.db`), and `bksubhuti/Tipitaka-Pali-Projector` (`pm3`). |
| **28. ဝိသုဒ္ဓါရုံအဘိဓာန် ၂** (1 PDF) | **Partial (~6,778 entries)** | Extracted from `♦ဝိ` / `♦ဝိသုဒ္ဓါရုံ` (`3,135` tagged) and matching untagged (`3,643`) segments inside `my-android.db` from [`pndaza/tipitaka.app`](https://github.com/pndaza/tipitaka.app). |
| **29. ပိဋကတ်သုံးပုံသရုပ်စုံအဘိဓာန် (ဓမ္မဗိမာန်အဖွဲ့)** (1 PDF) | **Yes** | Complete `6,984`-entry Unicode database with canonical citations in [`pndaza/pitaka-sarupa`](https://github.com/pndaza/pitaka-sarupa) (`pitaka_sarupa.db`). |
| **30. သုတေသနသရုပ်ပြအဘိဓာန် (အရှင်ဩဘာသာဘိဝံသ)** (1 PDF) | **Yes** | Complete `2,269`-entry Unicode database in [`pndaza/tupya-abidan`](https://github.com/pndaza/tupya-abidan) (`tupya.db`). |

Beyond `f008`, the upstream crawl also recovered **five additional Burmese/Pāḷi reference books**: **ဓာတွတ္ထပန်းကုံး** (အရှင်ကုမာရ), **ပါဠိဓာတ်အဘိဓာန်** (ပါဠိပါမောက္ခ ဆရာဉာဏ်), **ပါဠိအဘိဓာန်ချုပ်** (လယ်တီပဏ္ဍိတ ဦးမောင်ကြီး, 1914), **ပိဋကဝတ္ထုလမ်းညွှန်** (Ven. Indobhāsa), **ပိဋကလမ်းညွှန် အတွဲ ၁–၃** (ဆရာတော် ဦးသီဟဗလ), and **ဦးဟုတ်စိန် အများသုံး မြန်မာ-အင်္ဂလိပ်-ပါဠိ အဘိဓာန်** (ဦးဟုတ်စိန်).

---

## Downloaded upstream files inventory

All raw upstream files (`6.2 GB` uncompressed) were downloaded and verified locally (stored in the gitignored `.cache/pali-dictionary/` folder of [`winmetta/pali-myanmar-dictionaries`](https://github.com/winmetta/pali-myanmar-dictionaries)):

| Upstream Group / File | Uncompressed Size | Format & Key Tables | Rows | Encoding / Script | Stated License |
| --- | --- | --- | --- | --- | --- |
| **`pndaza` (`github.com/pndaza/*`)** | | | | | _No `LICENSE` file in repos; Win Metta 2026-11-26 public-domain decision_ |
| `pndaza/tipitaka_pali.db` _(from `Tipitaka_Pali_Android` GDrive)_ | 581.9 MB | SQLite: `dictionary (word, definition, book)`, `books (185)`, `pages (58,713)`, `words (923,701)` | `399,012` dict rows (`books 1–8`) | Myanmar headwords + Unicode HTML | None stated |
| `pndaza/pmd_drive.db` _(from `pali-myanmar-dictionary` GDrive)_ | 101.8 MB | SQLite: `define (_id, zword, uword, content, book)` | `232,294` (`books 1–4`) | `uword` Unicode, `content` Zawgyi | None stated |
| `pndaza/abidan_new.db` _(`tipitaka_abidan_cross_platform`)_ | 20.2 MB | SQLite: `books (29)`, `words (id, word, book_id, page_number)` | `221,154` | Myanmar Unicode (page index only) | None stated |
| `pndaza/abidan_old.db` _(`Tipitaka_Abidan`)_ | 29.0 MB | SQLite: `books (27)`, `words` | `210,017` | Myanmar Unicode (older index, lacks `14b` & `25`) | None stated |
| `pndaza/tupya.db` & `tupya_words.db` _(`tupya-abidan`)_ | 3.3 MB / 3.2 MB | SQLite: `topic (id, name, detail)` / `words (word, detail)` | `2,269` | Myanmar Unicode | None stated |
| `pndaza/sarupa.db` _(`pitaka-sarupa`)_ | 7.8 MB | SQLite: `topic (id, name, detail, reference)` | `6,984` | Myanmar Unicode | None stated |
| `pndaza/pitaka_sarupa_android.db` _(`pitaka_sarupa_android`)_ | 8.4 MB | SQLite: `sarupa (_id, wordlist_zg, wordlist_uni, content, reference)` | `6,984` | `wordlist_uni` Unicode, `content` Zawgyi | None stated |
| `pndaza/vatthuguide.db` _(`Vatthu_Guide`)_ | 4.4 MB | SQLite: `vatthuguide (_id, item, item_uni, content, bref)` | `3,005` | `item_uni` Unicode, `content` Zawgyi | None stated |
| `pndaza/pitakaguide.db` + `pitaka_guide_topic.csv` _(`Pitaka_Guide`)_ | 3.0 MB + 1.4 MB | SQLite: `indexes (_id, name, name_uni, volume, page)`, `tags (13)`, `index_tag (10,241)` | `18,398` | `name_uni` Unicode, `tags` Zawgyi | None stated |
| `pndaza/mep.db` _(`mep_dictionary`)_ | 7.6 MB | SQLite: `definition (id, my, eng, pli, page_number)` | `71,427` | Myanmar Unicode + English | None stated |
| `pndaza/palinlp2/*` _(`PaliNLP2`)_ | 300 KB | XML / `.txt` / `.in` grammar & sandhi rules | — | Roman Pāḷi | GPL / LGPL (`LICENSE` 18 KB) |
| **`pndaza/tipitaka.app` (`static/dicts/*.db`)** | | | | | _No `LICENSE` file_ |
| `tipitaka-app/my-u-hoke-sein.db` | 10.1 MB | SQLite: `dictionary (word, meaning)` | `53,020` (`50,532` unique) | **Sinhala** headwords, Unicode Burmese `meaning` | None stated |
| `tipitaka-app/my-23-vol.db` | 53.8 MB | SQLite: `dictionary (word, meaning)` | `157,158` (`153,415` unique) | **Sinhala** headwords, Unicode Burmese `meaning` | None stated |
| `tipitaka-app/my-android.db` | 36.5 MB | SQLite: `dictionary (word, meaning)` | `115,357` (`115,271` unique) | **Sinhala** headwords, Unicode Burmese `meaning` with `♦` tags | None stated |
| **`bthar-mx/tipitaka-abhidhana`** | | | | | |
| `bthar-mx/ocr/<29 books>/articles.jsonl` + `docs/*.tsv` | 422.0 MB | 29 JSONL files + 7 TSV audit files | `221,764` (`208,358` with body) | Myanmar Unicode (unproofed 2026 OCR) + IAST | Code: MIT; added structure/romanization: **CC BY-SA 4.0** (IEBH / BTHAR) |
| **`bksubhuti/Tipitaka-Pali-Projector` & `tipitaka-pali-reader`** | | | | | |
| `tipitaka-pali-projector/pm1..pm4.js` | 71.4 MB | 4 JS object files (`pm1`, `pm2`, `pm3`, `pm4`) | `153,527` / `153,527` / `58,095` / `1,882` | Roman headwords, Zawgyi definitions | GPL / mixed open source |
| `tipitaka-pali-reader/tipitaka_pali.db` _(TPR GDrive `.7z`)_ | 614.1 MB | SQLite: `dictionary (480,181)`, `dictionary_books (11)`, `dpd (72,441)`, `dpr_breakup (823,805)`, `dpr_stem (310,956)`, `dpd_inflections_to_headwords (942,951)` | `480,181` dict rows | Roman headwords, Unicode HTML definitions | Mixed (see TPR `read.md`: CC NC / PD / permission) |
| **`rcy/pali-data`** | | | | | |
| `rcy-pali-data/dict_words_1.csv` & `dict_words_2.csv` | 133.1 MB | CSV (`dict-books.csv` + 2 word CSVs) | `504,414` total (`377,187` Myanmar across `B, K, O, R`) | Roman headwords, Zawgyi definitions | Unknown in repo README |
| **`tipitakapali/tipitakapali.org` (`db-v2` release)** | | | | | |
| `tipitakapali-org/dictionaries.db` | 677.7 MB | SQLite: `dict_entries (1,549,211)`, `dict_synonyms (2,330,465)`, `dict_inflections (80,210)` | `1,549,211` (`source_id=3` has `221,675` Abhidhān rows) | Roman headwords, zlib-compressed Unicode HTML | Mixed upstream (DPD, PTS, Abhidhān, Sinhala, MW Sanskrit) |
| `tipitakapali-org/bold_definitions.db` | 200.2 MB | SQLite: `bold_definitions`, `chapter_links (1,651)` | `387,006` | Roman Pāḷi HTML | CST4 / VRI derived |
| `tipitakapali-org/translation_my_nissaya.db` | 71.4 MB | SQLite: `chapter_trans_pack (1,518)` | `121` books, `165,259` paras, `563,157` sentences | Myanmar Unicode word-by-word Nissaya | Derived from `pndaza` Nissaya apps |
| `tipitakapali-org/translation_my.db` | 66.3 MB | SQLite: `chapter_trans_pack (2,692)` | `216` books, `463,808` paras, `1,221,975` sentences | Myanmar Unicode Tipiṭaka translations | Derived from `pndaza` Tipitaka-Myanmar |
| **`digitalpalidictionary/dpd-db` (`v0.4.20261124`)** | | | | | |
| `dpd/dpd.db` | 2,339.3 MB | SQLite: `dpd_headwords (89,860)`, `lookup (1,283,649)`, `dpd_roots (753)`, `bold_definitions (369,147)`, `sutta_info (5,116)` | `89,860` headwords, `1.28M` lookups | Roman Pāḷi → English | Freely available, **non-commercial** |
| **Hugging Face Datasets (`DatarrX`, `freococo`, `kalixlouiis`)** | | | | | |
| `datarrx/data.jsonl` | 183.8 MB | JSONL (`word`, `part_of_speech`, `etymology`, `definition`, LLM fields) | `306,063` | Myanmar headwords, Myanmar + **English** definitions | MIT declared on card (derived from `pndaza/tipitaka-pali`) |
| `datarrx/tipitaka-dataset.jsonl` | 357.5 MB | JSONL (`id`, `category`, `paragraph_no`, `content`, `metadata`) | `462,504` | Myanmar-script Pāḷi Canon paragraphs | MIT |
| `freococo/pali-words-myanmar-script.jsonl` | 14.7 MB | JSONL (`word_id`, `pali_word`) | `220,252` | Myanmar Unicode Pāḷi headwords | **CC0 1.0** |
| `freococo/vinaya_pitaka_pali_myanmar_parallel_FINAL.jsonl` | 25.3 MB | JSONL (`basket`, `book_pali`, `book_mm`, `pali`, `myanmar`...) | `3,335` | Parallel Pāḷi–Burmese Vinaya paragraphs | Custom / Hugging Face card |
| `freococo/tipitaka_myanmar_translation_books.jsonl` | 470.6 MB | JSONL (`id`, `book_id`, `book_name`, `text`...) | `194,730` | Burmese Tipiṭaka translation paragraphs | Custom / Hugging Face card |
| `kalixlouiis/pali-myanmar-parallel-corpus-1k.csv` | 202 KB | CSV (`my_mm`, `pali_my`, `romanized`, `usage_context`) | `1,216` | Parallel Burmese & Pāḷi conversational/canonical phrases | Hugging Face card |

---

## Forensic cross-dataset findings

### 1. Why `DatarrX/pali-myanmar-dictionary-corpus` (`306,063` rows) must NOT be imported

Comparing `datarrx/data.jsonl` against `pndaza/tipitaka_pali.db` and `tipitaka-pali-reader/tipitaka_pali.db` revealed how `DatarrX` was constructed:

- In `pndaza/tipitaka-pali` (`lib/services/dao/dict_dao.dart`) and `tipitaka-pali-reader` (`dictionary_books`), `dictionary` stores multiple distinct books keyed by integer `book` / `book_id`:

| `book` ID | Book Title in `DictionaryDao` / `dictionary_books` | Rows in `pndaza/tipitaka_pali.db` | Rows in `tpr/tipitaka_pali.db` | Rows in `pmd_drive.db` | Language |
| --- | --- | --- | --- | --- | --- |
| `1` | တိပိဋက ပါဠိ-မြန်မာ အဘိဓာန် | `201,757` | `184,617` | `158,542` | Pāḷi → Burmese |
| `2` | ဦးဟုတ်စိန် ပါဠိ-မြန်မာအဘိဓာန် | `60,782` | `60,782` | `60,774` | Pāḷi → Burmese (+ English gloss) |
| `3` | ဓာတွတ္ထပန်းကုံး | `11,086` | `11,086` | `11,085` | Pāḷi → Burmese |
| `4` | ပါဠိဓာတ်အဘိဓာန် | `1,894` | `1,894` | `1,893` | Pāḷi root → Burmese |
| `5` | PTS Pali-English Dictionary | `14,054` | `14,054` | `0` | Pāḷi → **English only** |
| `6` | Concise Pali-English Dictionary (Buddhadatta) | `20,128` | `20,128` | `0` | Pāḷi → **English only** |
| `7` | Pali-English Dictionary (Childers / VRI) | `13,501` | `13,501` | `0` | Pāḷi → **English only** |
| `8` | MEP (`pndaza_tp`) / PEU (`tpr`) | `75,810` (MEP) | `168,347` (PEU) | `0` | Burmese→Eng→Pāḷi / Pāḷi→English |

- Summing `books 1..7` in `tpr/tipitaka_pali.db` gives `184,617 + 60,782 + 11,086 + 1,894 + 14,054 + 20,128 + 13,501 = 306,062` rows (matching `DatarrX`'s `306,063` rows, off by 1 header/split row).
- Inspecting `စက္က` in `datarrx/data.jsonl` confirms it contains 9 rows: 2 from `book=1`, 1 from `book=2`, 3 from `book=3`, 1 from `book=4`, **1 English PTS entry (`book=5`: `Vedic cakra...`)**, and **1 English Concise entry (`book=6`: `cakka/nt./a wheel...`)** — all with `book` erased and HTML tags stripped into raw whitespace-heavy text.
- **Conclusion:** Exclude `datarrx/data.jsonl` completely and extract directly from `pndaza/tipitaka_pali.db` (`books 1–4`), where every entry retains its `book` ID and structured HTML (`<p class="word">`, `<span class="gender">`, `<div class="viggaha">`, `<div class="definition">`, `<p class="reference">`).

### 2. Uncovering two unique dictionaries inside `tipitaka-app/my-android.db`

In `pndaza/tipitaka.app` (`scripts/dict-client.js`), `my-android.db` (`115,357` rows) is credited to the _"Pali Myanmar Dictionary Android App"_ (Merit Sharer). Parsing its `♦<tag>` delimiters across all `115,357` rows uncovered **four distinct source layers**:

1. **`♦မြ` (`78,071` segments; plus 2 typos `♦မြျ`, `♦မြဗာရာဏသိသာမန္တ`):** An abridged compilation merging shortened _တိပိဋက ပါဠိ-မြန်မာ အဘိဓာန်_ senses with verbatim _ဓာတွတ္ထပန်းကုံး_ (`book=3`) and _ပါဠိဓာတ်အဘိဓာန်_ (`book=4`) entries. Completely superseded by `pndaza/tipitaka_pali.db` `books 1, 3, 4`.
2. **`♦စိန်` (`49,219` segments):** _ဦးဟုတ်စိန် ပါဠိ-မြန်မာအဘိဓာန်_ (without the English gloss lines). Superseded by `pndaza/tipitaka_pali.db` `book=2` (`60,782` rows).
3. **`♦ချုပ်` (`13,744` segments + `1` typo `♦ချုပ` = `13,745` entries):** **ပါဠိအဘိဓာန်ချုပ်** (_Pāḷi Abhidhān Chok_, 1914) by **လယ်တီပဏ္ဍိတ ဦးမောင်ကြီး** (Ledi Paṇḍita U Maung Gyi). Covers all Pāḷi initials (`अ` through `ह` / `အ` through `ဟ`, e.g., `အ`: 2,244, `သ`: 1,930, `က`: 1,050, `ပ`: 1,047, `ဝ`: 984). **Unique to `my-android.db`.**
4. **`♦ဝိ` (`3,134` segments) + `♦ဝိသုဒ္ဓါရုံ` (`1` segment on `අජ්ඣාරුළ්හ`) + `3,643` untagged rows (`~6,778` entries total):** **ဝိသုဒ္ဓါရုံ ပိဋကအဘိဓာန်** (_Mahāvisuddhārāma Piṭaka Dictionary_). The single un-abbreviated tag `♦ဝိသုဒ္ဓါရုံ` proves `♦ဝိ` stands for ဝိသုဒ္ဓါရုံ (not _viggaha_). Tagged `♦ဝိ` rows cover vowel initials (`အ`: 2,313, `ဥ`: 742, `ဦ`: 27, `အာ`: 2), while the `3,643` untagged rows (`က`: 985, `ဂ`: 414, `စ`: 245, `ဇ`: 237, `အာ`: 228, `ပ`: 216...) follow the exact same Visuddhārāma punctuation template (`ထီ၊ အာ-ကရ+တိ။ အာကရီယတေ... (၁) ... (၂) ...`) where the compiler omitted the trailing `♦ဝိ` marker. **Unique to `my-android.db`.**

### 3. Explaining row-count differences across `Tipiṭaka Abhidhān` copies

- **`pndaza/tipitaka_pali.db` (`book=1`: `201,757` rows) vs. `tpr/tipitaka_pali.db` (`book_id=1`: `184,617` rows):** Counting distinct `definition` HTML payloads in `pndaza/tipitaka_pali.db` `book=1` yields exactly `184,617` unique definitions (`201,757 - 184,617 = 17,140` duplicate rows). Those `17,140` extra rows are **unstacked or alternate-vowel lookup aliases** (e.g., `word = 'ကကဏ္ဋကပဉဟ'` pointing to `<p class="word">ကကဏ္ဋကပဉှ</p>`), added so Myanmar mobile keyboards typing unstacked consonants could still find stacked headwords.
- **`tipitakapali-org/dictionaries.db` (`source_id=3`: `221,675` rows):** Contains the `182,659` `tpr` definitions plus **`38,873` stub rows** (`<span class="seeBookInfo">မူရင်းတိပိဋကပါဠိ-မြန်မာအဘိဓာန်၌ ကြည့်ပါ။ File: 02.pdf ... pages: 867 | PDF pages: 885</span>`) generated from `abidan_new.db` where text was missing.
- **`tipitaka-pali-projector/pm1` & `pm2` (`153,527` entries each) and `rcy-pali-data` (`B` & `K`, `157,271` rows each):** Both split the older 19-volume _Tipiṭaka Abhidhān_ into two parallel files: `pm2`/`K` holds only headword + POS + viggaha (in Roman + Zawgyi), while `pm1`/`B` holds the full Zawgyi definition. Both are superseded by `pndaza/tipitaka_pali.db`.

---

## Complete catalog of identified source books and book groups

All extracted sources map cleanly into **11 standalone book / book-group databases** (Categories A–C), plus supporting morphological and canonical corpora (Category D):

### Category A — Core Pāḷi → Burmese Lexicons (6 Sources)

1. **`tipitaka-abhidhana` — တိပိဋက ပါဠိ-မြန်မာ အဘိဓာန်** _(Book group: 25 volumes bound as 29 books, 1964–2023)_
   - **Compilers:** Union of Burma Buddha Sāsana Council & Department for the Promotion and Propagation of the Sāsana, Ministry of Religious Affairs (5 monastic scholar boards including မစိုးရိမ်တိုက်).
   - **Primary inputs:** `pndaza/tipitaka_pali.db` (`book=1`), `pndaza/abidan_new.db`, and `bthar-mx/ocr/*/articles.jsonl`.
   - **Structure:** Headword, homonym number (`ဧ ၁`, `ဧ ၂`), POS (`(ပု)`, `(ထီ)`, `(န)`, `(တိ)`, `(ကြိ)`, `(ဗျ)`), `[viggaha / etymology]`, hierarchical Burmese senses `(၁)/(က)`, canonical & grammatical citations, `volume_code` (`01`–`25`, `4a–c`, `14, 14b, 14c`), `printed_page` (from `တိပိ၊<vol>၊<page>` and `abidan_new.db`), and `pdf_page`.
2. **`u-hoke-sein` — ဦးဟုတ်စိန် ပဒတ္ထမဉ္ဇူသာ ပါဠိ-မြန်မာ အဘိဓာန်** _(Book: 4-part lexicon, 1954–1959)_
   - **Author:** တရားလွှတ်တော်ရှေ့နေကြီး ဦးဟုတ်စိန် (U Hoke Sein, B.A. Hons., B.L.).
   - **Primary inputs:** `pndaza/tipitaka_pali.db` (`book=2`: `60,782` rows, `58,144` unique headwords), enriched with compound hyphenation (`အဗဒ္ဓ-မုခ`) from `pm3_Pali_Myanmar_Dictionary_@U_Hau_Sein_2018.js`.
   - **Structure:** Headword, POS (`(ပ)`, `(န)`, `(ဣ)`, `(တိ)`), kicca/root formula (`(အ√ဗန္ဓ်+တ)`), concise Burmese meanings, botanical/scientific Latin names (`Calotropis Gigantea`), and English glosses. No printed page numbers in upstream digitizations.
3. **`pali-abhidhana-chok` — ပါဠိအဘိဓာန်ချုပ်** _(Book: 1 volume, 1914)_
   - **Author:** လယ်တီပဏ္ဍိတ ဦးမောင်ကြီး (Ledi Paṇḍita U Maung Gyi).
   - **Primary input:** `tipitaka-app/my-android.db` (`13,745` segments tagged `♦ချုပ်` / `♦ချုပ`; Sinhala headwords transliterated to Myanmar Unicode).
   - **Structure:** Headword, POS (`(ပ)`, `(န)`, `(ဣ)`, `(၃)` for _ti-liṅga_), numbered Burmese senses (`၁-... ၂-...`), inline Pāḷi synonyms/viggaha.
4. **`dhatuattha-pankone` — ဓာတွတ္ထပန်းကုံး** _(Book: 1 volume)_
   - **Author:** အရှင်ကုမာရ (Ashin Kumāra).
   - **Primary input:** `pndaza/tipitaka_pali.db` (`book=3`: `11,086` rows, `9,553` unique headwords).
   - **Structure:** Headword, gender (`၊ ပု ၊`), dhātu + suffix (`<p class="root">[√စက+ဩရ]</p>`), Pāḷi derivation sentence with classical grammar citations (`မောဂ်-၇၊ ၁၇၃`, `နီတိဓာ`, `ဓာန်ဋီ`, `ဓာတွတ္ထ`), and Burmese glosses.
5. **`visuddharama-abhidhana` — ဝိသုဒ္ဓါရုံ ပိဋကအဘိဓာန်** _(Book: partial coverage, ~6,778 entries)_
   - **Compilers:** မဟာဝိသုဒ္ဓါရုံဆရာတော်ဘုရားကြီး / မဟာဝိသုဒ္ဓါရုံဂဏဝါစကအဖွဲ့.
   - **Primary input:** `tipitaka-app/my-android.db` (`3,135` `♦ဝိ`/`♦ဝိသုဒ္ဓါရုံ` segments + `3,643` template-verified untagged segments; Sinhala headwords transliterated to Myanmar Unicode).
   - **Structure:** Headword, POS (`ပု`, `ထီ`, `တိ`), derivation, numbered Burmese senses `(၁)... (၂)...`, and canonical citations (`ဝိ, မဟာဝဂ္ဂ-ဘောသဇ္ဇက္ခန္ဓက`, `အံ-၄,၁,၁,၇`).
6. **`pali-dhatu-abhidhana` — ပါဠိဓာတ်အဘိဓာန်** _(Book: 1 volume)_
   - **Author:** မဟာပညာဗလ ပါဠိပါမောက္ခ ဆရာဉာဏ် (Prof. Sayā Ñāṇ).
   - **Primary input:** `pndaza/tipitaka_pali.db` (`book=4`: `1,894` rows, `1,882` unique Pāḷi roots).
   - **Structure:** Pāḷi dhātu root (`စက`), verb conjugation class / _gaṇa_ (`ဘူ`, `စု`, `ဒိ`...), Pāḷi locative meaning terms (`တိတ္တိ ပဋိဃာတ ပရိဝိတက္က ဒိတ္တီသု`), Burmese root meanings (`ရောင့်ရဲခြင်း, ထိပါးညှဉ်းဆဲခြင်း...`), conjugated 3rd-person singular examples (`စကတိ`), and classical root-lexicon citations (`ဝါစပ္ပတိ`).

### Category B — Topical, Story & Concordance Reference Books (4 Sources)

1. **`sutethana-thayokpya` — သုတေသနသရုပ်ပြအဘိဓာန်** _(Book: 1 volume, `f008` #30)_
   - **Author:** ဖျာပုံတိုက်သစ်ဆရာတော် အရှင်ဩဘာသာဘိဝံသ.
   - **Primary input:** `pndaza/tupya.db` (`2,269` Unicode rows).
   - **Structure:** Enumerated Burmese/Pāḷi topic title (`ကံ ၃-ပါး`, `ကံ ၅-ပါး`) and numbered Burmese exposition.
2. **`pitaka-thayokson` — ပိဋကတ်သုံးပုံ သရုပ်စုံအဘိဓာန်** _(Book: 1 volume, `f008` #29)_
   - **Compilers:** စိန်ရတနာဆရာတော် ဘဒ္ဒန္တသာသနဝရ, ဦးထွန်းဦး, ဦးနိုင်ထွန်းရီး နှင့် ဓမ္မဗိမာန်အဖွဲ့.
   - **Primary input:** `pndaza/sarupa.db` (`6,984` Unicode rows).
   - **Structure:** Enumerated canonical topic title (`ကကုသန္ဓဘုရားရှင်၏ ဓမ္မာဘိသမယ ၃ ကြိမ်`), numbered points, and paired Pāḷi + Burmese Tipiṭaka citations (`(အပ၊၂။၃၇၁။) (အပ၊မြန်၊၂။၃၇၀။)`).
3. **`pitaka-vatthu-lamnyun` — ပိဋကဝတ္ထုလမ်းညွှန်** _(Book: 1 volume)_
   - **Source:** `pndaza/vatthuguide.db` (`3,005` rows; digitized via Ven. Indobhāsa's `Pitaka Guide`).
   - **Structure:** Story/Jātaka title (`item_uni`: `အကတညုဇာတက`, `အကပ္ပိယမံသဝတ္ထု`), Burmese narrative summary (`content` in Zawgyi → convert to Unicode), and canonical citation (`bref`: `(ဇာ၊ဋ္ဌ၊၁၊၄၀၀)`).
4. **`pitaka-lamnyun` — ပိဋကလမ်းညွှန်** _(Book group: 3 volumes)_
   - **Author:** ဆရာတော် ဦးသီဟဗလ (Sayadaw U Sīhabala).
   - **Primary inputs:** `pndaza/pitakaguide.db` (`18,398` rows) + `pndaza/pitaka_guide_topic.csv`.
   - **Structure:** Pāḷi phrase / sutta / topic (`name_uni`: `က သဒ္ဒေါ အပ္ပတ္ထော`, `ကကစူပမသုတ်`), `volume` (`1..3`), `page` (`1..702`), and 13 topical `tags` (`သုတ္တန်`, `ဇာတက`, `ဝတ္ထု`, `ဂါထာ`, `ထေရ-ထေရီ`, etc.). Index-only (no prose definition).

### Category C — Reverse Lexicon (Burmese → English → Pāḷi)

1. **`u-hoke-sein-mep` — ဦးဟုတ်စိန် အများသုံး မြန်မာ-အင်္ဂလိပ်-ပါဠိ အဘိဓာန်** _(Book: 1 volume)_
   - **Author:** ဦးဟုတ်စိန် (U Hoke Sein).
   - **Primary inputs:** `pndaza/mep.db` (`71,427` Unicode rows with `page_number` `1..1064`), cross-checked with `pndaza/tipitaka_pali.db` `book=8` (`75,810` rows without page numbers).
   - **Structure:** Burmese headword (`က (၁)`), English gloss (`a saddle frame`), Pāḷi equivalents with gender (`ပလျာဏ.သန္ဓာရ (ပ)`), and `page_number`.

### Category D — Auxiliary Corpora & Lemmatizers (Kept Separate from Core Lexicon Rows)

- **Word-by-word Myanmar Nissaya (`tipitakapali-org/translation_my_nissaya.db`):** `121` books, `165,259` paragraphs, `563,157` sentences of `Pāḷi_word: Burmese_gloss` pairs (e.g., `မဟေသိနော: မြတ်သောသီလ... | ယဿ(သမ္ဗုဒ္ဓဿ): အကြင်မြတ်စွာဘုရား၏။`). Ideal for contextual usage examples when an inflected word is queried.
- **Permissive Pāḷi Lemmatizer & Sandhi Tables:** `dpr_stem` (`310,956` rows) and `dpr_breakup` (`823,805` rows) in `tipitaka-pali-reader/tipitaka_pali.db`, `pndaza/palinlp2/`, and `freococo/pali-words-myanmar-script.jsonl` (`220,252` unique Myanmar-script Pāḷi words, CC0 1.0).
- **Digital Pāḷi Dictionary (`dpd/dpd.db`, `v0.4.20261124`):** `89,860` English-defined headwords and `1,283,649` `lookup` rows (inflections + compound deconstructor). Non-commercial license — useful as a local reference or strictly separated non-commercial add-on, not merged into permissive/public-domain builds.

---

## Tipiṭaka Abhidhān 29-book coverage analysis

Cross-joining `pndaza/abidan_new.db` (`221,154` index entries across 29 books), `pndaza/tipitaka_pali.db` (`book=1`), and `bthar-mx/ocr/*/articles.jsonl` (`221,764` entries) shows exact book-by-book coverage across the entire 25-volume (29-book) dictionary:

| Book Code | Volume Title | Headword Range | `abidan_new` Index | `pndaza_tp` Real Entries | `pndaza_tp` Stubs | `bthar-mx` Total (with OCR Body) | Primary Source Strategy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `01` | အတွဲ ၁ | အ – အနီဠက | 8,150 | 8,036 | 0 | 8,150 (7,663) | `pndaza` proofed + `bthar` gap/page |
| `02` | အတွဲ ၂ | အနု – အဗ္ဘောက္ကိရဏ | 7,189 | 6,994 | 0 | 7,189 (6,725) | `pndaza` proofed + `bthar` gap/page |
| `03` | အတွဲ ၃ | အဗျဂ္ဂ – အဠာရပမှ | 11,726 | 11,523 | 0 | 11,726 (11,123) | `pndaza` proofed + `bthar` gap/page |
| `4a` | အတွဲ ၄-အပိုင်း ၁ | အာ – ဥတြာသေယျုံ | 7,524 | 7,356 | 0 | 7,524 (6,912) | `pndaza` proofed + `bthar` gap/page |
| `4b` | အတွဲ ၄-အပိုင်း ၂ | ဥဒ – ဥဠုရာဇ | 6,655 | 6,346 | 0 | 6,655 (6,460) | `pndaza` proofed + `bthar` gap/page |
| `4c` | အတွဲ ၄-အပိုင်း ၃ | ဦ – ဩဠုမ္ပိက | 5,230 | 4,043 | 3,078 | 5,230 (4,860) | `pndaza` proofed + `bthar` OCR for ~1.2k missing |
| `05` | အတွဲ ၅ | က – ကိလေဒေတွာ | 8,015 | 7,782 | 0 | 8,015 (7,507) | `pndaza` proofed + `bthar` gap/page |
| `06` | အတွဲ ၆ | ကိလေသ – ငကာရ | 11,429 | 11,271 | 0 | 11,429 (10,544) | `pndaza` proofed + `bthar` gap/page |
| `07` | အတွဲ ၇ | စ – ဆိဒ္ဒေယျုံ | 6,877 | 6,749 | 0 | 6,877 (6,416) | `pndaza` proofed + `bthar` gap/page |
| `08` | အတွဲ ၈ | ဆိဒ္ဒ – ဏျပစ္စယတ္ထ | 6,448 | 6,331 | 0 | 6,448 (5,955) | `pndaza` proofed + `bthar` gap/page |
| `09` | အတွဲ ၉ | တ – ထောမေဿာမိ | 6,805 | 6,721 | 0 | 6,805 (6,293) | `pndaza` proofed + `bthar` gap/page |
| `10` | အတွဲ ၁၀ | ဒ – ဒွေဠှကပုစ္ဆာ | 7,366 | 7,170 | 0 | 7,366 (6,697) | `pndaza` proofed + `bthar` gap/page |
| `11` | အတွဲ ၁၁ | ဓ – နိက္ခာမေသုံ | 5,663 | 5,611 | 0 | 5,663 (5,287) | `pndaza` proofed + `bthar` gap/page |
| `12` | အတွဲ ၁၂ | နိက္ခိတ္တ – နှာရုသုတ္တနိဗန္ဓန | 7,022 | 6,881 | 0 | 7,022 (6,802) | `pndaza` proofed + `bthar` gap/page |
| `13` | အတွဲ ၁၃ | ပ – ပဋိဗြူဟန | 7,279 | 6,823 | 0 | 7,279 (6,519) | `pndaza` proofed + `bthar` gap/page |
| `14` | အတွဲ ၁၄-အပိုင်း ၁ | ပဋိဘံသု – ပမဇ္ဇေယျ | 5,219 | 5,199 | 0 | 5,806 (5,621) | `pndaza` proofed + `bthar` 587 index additions |
| `14b` | အတွဲ ၁၄-အပိုင်း ၂ | ပမတ္တ – ပလ္လောမ | 6,942 | 5,844 | 0 | 6,942 (6,887) | `pndaza` proofed + `bthar` OCR for ~1.1k missing |
| **`14c`** | **အတွဲ ၁၄-အပိုင်း ၃** | **ပဝ – ပ္လုတ** | **10,390** | **8** | **0** | **10,390 (9,606)** | **`bthar-mx` OCR (`9,606` entries)** |
| `15` | အတွဲ ၁၅ | ဖ – ဘောဝါဒီ | 9,342 | 9,435 | 0 | 9,342 (8,756) | `pndaza` proofed + `bthar` gap/page |
| `16` | အတွဲ ၁၆ | မ – မှိတပုဗ္ဗ | 10,394 | 10,228 | 0 | 10,394 (9,672) | `pndaza` proofed + `bthar` gap/page |
| `17` | အတွဲ ၁၇ | ယ – ရောဟိသ | 6,520 | 6,436 | 0 | 6,520 (6,117) | `pndaza` proofed + `bthar` gap/page |
| `18` | အတွဲ ၁၈ | လ – ဝဠာဝါရထ | 7,829 | 7,752 | 0 | 7,829 (7,252) | `pndaza` proofed + `bthar` gap/page |
| `19` | အတွဲ ၁၉ | ဝါ – ဝိဝေကောဓိမုတ္တိ | 9,251 | 9,102 | 0 | 9,251 (8,928) | `pndaza` proofed + `bthar` gap/page |
| **`20`** | **အတွဲ ၂၀** | **ဝိဝေကာနိသံသ – သံဝေါဟာရ** | **7,366** | **0** | **7,005** | **7,372 (7,124)** | **`bthar-mx` OCR (`7,124` entries)** |
| **`21`** | **အတွဲ ၂၁** | **သံသ – သန္နာဟယာမသေ** | **8,129** | **0** | **7,889** | **8,130 (7,921)** | **`bthar-mx` OCR (`7,921` entries)** |
| `22` | အတွဲ ၂၂ | သန္နိကဋ္ဌ – သမ္ဘောန္တိ | 8,078 | 7,121 | 938 | 8,085 (7,829) | `pndaza` proofed + `bthar` OCR for ~960 missing |
| `23` | အတွဲ ၂၃ | သမ္မ – သိဟလ | 7,182 | 6,336 | 0 | 7,188 (7,074) | `pndaza` proofed + `bthar` OCR for ~850 missing |
| **`24`** | **အတွဲ ၂၄** | **သီကတိ – သူသူ** | **7,088** | **0** | **0** | **7,091 (6,872)** | **`bthar-mx` OCR (`6,872` entries)** |
| **`25`** | **အတွဲ ၂၅** | **သော – ဠကာရ** | **4,046** | **0** | **0** | **4,046 (3,891)** | **`bthar-mx` OCR (`3,891` entries)** |

---

## Schema design for per-source and master databases

Both the standalone per-source SQLite databases (`<source_id>.db`) and the compiled master database (`pali-myanmar-master.db`) share one relational + FTS5 schema in [`winmetta/pali-myanmar-dictionaries`](https://github.com/winmetta/pali-myanmar-dictionaries/blob/main/docs/implementation-plan.md):

1. **`sources`:** `source_id`, `title_my`, `title_pali_en`, `author_my`, `pub_year`, `entry_kind` (`lexicon` \| `dhatu_root` \| `topical` \| `story` \| `index_only` \| `reverse_my_pli`), `volume_count`, `license_id`, `license_note`, `upstream_url`, `priority_rank`.
2. **`source_volumes`:** `source_id`, `volume_code` (`01..25`, `4a–c`, `14, 14b, 14c`), `volume_number`, `part_number`, `title_my`, `headword_range`, `pdf_page_offset`.
3. **`entries`:**
   - **Keys:** `headword` (canonical Myanmar Unicode), `headword_norm` (loose/unstacked prefix key), `headword_iast` (Roman IAST Pāḷi), `homonym_no`.
   - **Lexical columns:** `pos`, `etymology`, `root_pali`, `definition_text`, `senses_json`, `english_gloss`.
   - **Provenance & quality:** `source_id`, `volume_code`, `printed_page`, `printed_page_end`, `pdf_page`, `citations_json`, `extra_json` (book-specific fields such as _gaṇa_ conjugation classes in `pali-dhatu-abhidhana`, hyphenated compounds in `u-hoke-sein`, enumeration counts in `sutethana-thayokpya`, or topical tags in `pitaka-lamnyun`), `quality` (`proofed` vs. `ocr` — surfaced in UI with a read-only `"Read by OCR"` badge where appropriate), `license_id`, and `content_hash` (`UNIQUE(source_id, content_hash)`).
4. **`entries_fts`:** SQLite FTS5 virtual table (`tokenize='unicode61 remove_diacritics 0 categories ''L* N* Co M*'''`) indexing `headword`, `headword_norm`, `headword_iast`, and `definition_text`.
5. **`pali_lemmatizer` (in `master.db`):** maps inflected Myanmar-script Pāḷi forms and sandhi compounds to canonical dictionary headwords using permissive stem/breakup tables (`dpr_stem`, `dpr_breakup`, `palinlp2`).

Each `<source_id>` is also exported as a deterministic UTF-8 JSON Lines file (`<source_id>.jsonl`) expanding `senses`, `citations`, and `extra` as native JSON structures for non-SQLite consumers.

---

## Unicode normalization, Pāḷi transliteration, and deduplication rules

1. **Encoding & script conversion:**
   - Convert legacy Zawgyi text (`vatthuguide.db`, `pitakaguide.db` tags, `pm3` compound hyphens) with `@winmetta/myanmar-convert`, then assert zero residual Zawgyi sequences (`U+1060`–`U+1097`, visual `U+1031` order).
   - Transliterate Sinhala-script Pāḷi headwords in `my-android.db` (`♦ချုပ်` and `♦ဝိ`) and Roman Pāḷi headwords into Myanmar Unicode following strict Pāḷi stacking rules: virama `္` (`U+1039`) for geminate/homorganic clusters, _kinzi_ `င်္` (`U+1004 U+103A U+1039`) where Myanmar Pāḷi orthography writes velar nasals (verified against the `221,154` headwords of `abidan_new.db` and `freococo/pali-words-myanmar-script.jsonl`), contextual tall `ါ` (`U+102B`) after unclustered `ခ, ဂ, င, ဒ, ပ, ဝ`, and `ဉာ` (`U+1009 U+102C`) vs. `ည` (`U+100A`).
   - Strip zero-width characters (`U+200B`, present in `pndaza` page spans like `၁၃၃+\u200b၁၃၄`) and enforce canonical syllable code-point storage order.
2. **Loose search normalization (`headword_norm`):**
   - Fold `ါ` → `ာ` and syllable-initial `ဉ`/`ဥ` (note NFC already normalizes decomposed `ဥ`+`ီ` `U+1025 U+102E` to `ဦ` `U+1026`), strip hyphens/spaces, and flatten consonant stacks (`U+1039` → unstacked sequence) so learners typing unstacked `ပဉဟ` still match `ပဉှ`.
3. **Two-level deduplication:**
   - **Within each `source_id`:** collapse exact and alias duplicates (such as the `17,140` unstacked alias rows in `pndaza/tipitaka_pali.db` `book=1`) onto a single canonical entry row.
   - **Across `source_id` books:** preserve every distinct book's entry in `pali-myanmar-master.db` so looking up `စက္က` returns attributed definitions from _တိပိဋက အဘိဓာန်_ (`တိပိ၊၇၊၂၁`), _ဦးဟုတ်စိန်_, _ပါဠိအဘိဓာန်ချုပ်_, _ဓာတွတ္ထပန်းကုံး_, _ဝိသုဒ္ဓါရုံ_, and _ပါဠိဓာတ်အဘိဓာန်_ side by side without data loss.

---

## Large-file hosting comparison

Compiled SQLite `.db` and `.jsonl` artifacts live in [`winmetta/pali-myanmar-dictionaries`](https://github.com/winmetta/pali-myanmar-dictionaries). Plain Git rejects files over `100 MiB` and bloats clone history on binary rebuilds, so four distribution backends were evaluated:

| Backend | Free Limits & Billing Behavior | Reliability for Public App Builders & CI | Verdict |
| --- | --- | --- | --- |
| **GitHub Releases (`.db.zst` / `.jsonl.zst`)** | **100% free, unmetered bandwidth & storage** on public repositories; up to **2 GiB per asset**, unlimited assets per release. | Direct, immutable versioned HTTPS URLs (`releases/download/v0.1.0/...`); works with plain `curl -fLO`; keeps `git clone` `< 1 MB`; native SHA-256 verification. | **Selected Primary** |
| **Git LFS** | Metered against the **repository owner's** monthly pool (`10 GiB/month` free storage & bandwidth on GitHub Free; `250 GiB` on Team). | Public clones and external CI jobs drain Win Metta's monthly bandwidth quota; once exhausted under a `\$0` budget, GitHub blocks all LFS downloads (`This repository is over its data quota`) until next month. | **Rejected** |
| **Google Drive** | Shared Google Workspace storage; undocumented ~24-hour per-file download rate-limit lockouts on popular files. | Files `>100 MB` serve an HTML virus-scan confirmation interstitial (`uuid=` token) that breaks `curl`/`wget` scripts; no immutable version tags. | **Rejected as primary** |
| **Hugging Face Datasets** | Free public dataset hosting (`300 GB+`, `50 GB/file`), built-in Parquet/SQL browser viewer. | Convenient secondary mirror for Python/NLP researchers (`datasets.load_dataset`) over the `.jsonl` exports. | **Optional Secondary Mirror** |

---

## Architecture options for winmetta-platform

`winmetta-platform` already provides `@winmetta/search-text` (Unicode normalization and Burmese syllable tokenization) and `@winmetta/myanmar-convert` (Zawgyi detection and conversion):

1. **Read-only SQLite FTS5 + Lambda API (same pattern as [`apps/book-search`](https://github.com/winmetta/winmetta-platform/blob/main/docs/book-search.md)):**
   - Downloads the versioned `pali-myanmar-master.db.zst` release asset from `winmetta/pali-myanmar-dictionaries` at build/setup time (just as local dev fetches book-search indexes into `.cache/`).
   - Serves instant prefix autocomplete (`headword` / `headword_norm` / `headword_iast`), lemmatized inflected-word lookup (`pali_lemmatizer`), Burmese full-text definition search (`entries_fts`), source-book filter pills, and direct deep links from `တိပိ၊<vol>၊<page>` citations into Dhamma Library `f008` PDF pages — without shipping a 100+ MB bundle to mobile browsers.
2. **Sharded static JSON / client-side subset (optional offline/lightweight mode):**
   - Because each book is also built standalone in `winmetta/pali-myanmar-dictionaries`, lightweight clients can shard headwords by initial Myanmar syllable or ship a compact single-book DB (`pali-abhidhana-chok.db` or `u-hoke-sein.db`, `<10 MB` compressed).
