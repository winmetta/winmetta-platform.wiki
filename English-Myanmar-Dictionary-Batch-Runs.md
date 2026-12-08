# English–Myanmar dictionary: batch runs, token use and time

| Field        | Value                                                                 |
| ------------ | --------------------------------------------------------------------- |
| Category     | English–Myanmar dictionary                                            |
| Tags         | dictionary, english, burmese, gemini, antigravity, agy, batch, tokens |
| Status       | draft                                                                 |
| Created by   | Anthropic — Claude Sonnet 5.5                                         |
| Date created | 2026-12-06                                                            |
| Last updated | 2026-12-07                                                            |

This page records how the 27 batches of the [english-myanmar-dictionary-data](https://github.com/winmetta/english-myanmar-dictionary-data) repository were generated: how many headwords each batch held, how long it took, how many tokens it used and what went wrong. All 27 batches ran on 2026-12-06 and 2026-12-07 with the Antigravity CLI (`agy`) and the model `gemini-4-hydrogen-low`. Every generated sense is still `unreviewed` machine output. Neither the English senses nor the Burmese text has been checked by a Burmese reader.

## Table of contents

- [Summary](#summary)
- [How a batch run works](#how-a-batch-run-works)
- [Results by batch](#results-by-batch)
- [Cost per headword](#cost-per-headword)
- [Comparison with one request per headword](#comparison-with-one-request-per-headword)
- [Problems found](#problems-found)
- [Quota left after the runs](#quota-left-after-the-runs)
- [Where the records live](#where-the-records-live)
- [Limitations and open work](#limitations-and-open-work)

## Summary

- 27 batches produced 28,023 senses for 24,309 headwords in about 242 minutes of generation and 3,970,330 tokens. Batches 001 to 005 emptied the NGSL 1.2 pool of 2,809 headwords together with 57 pilot headwords. Batches 006 to 027 drew from Ornagai headwords with an exact Wiktionary match, in alphabetical order. Both pools are now finished, and the dictionary data holds 28,106 senses in all, all unreviewed.
- Sending every headword of a batch in one request and reading back a JSON array worked up to 1,000 headwords. No response was cut off.
- Time and output grow roughly in line with the number of headwords. Plan on about 1 to 2 seconds and 140 to 260 output tokens per headword.
- Two batches failed validation, and neither response was broken: batch 003 had a null `usage_note` in 742 senses, and batch 017 had one headword with no sense. Both were fixed without a new request (see Problems found).
- After batch 004 the Gemini weekly limit showed 93.74% remaining and the five-hour limit 95.11%. The quota was not read again after batch 005.
- Batch 027 took the last 557 eligible headwords, so none is left to select. Any further batch needs a wider pool, and that is a decision for the project lead.

## How a batch run works

Run every command from the root of the `english-myanmar-dictionary-data` repository. The repository's README has the full reference.

### 1. Check the state and the tools

```bash
python3 -m src.batch_runner status
agy models
```

`status` prints how many NGSL headwords are generated, selected, held by a saved request and still eligible. Nothing is stored as a running total: it recomputes the counts from the files each time. `agy models` lists the available model IDs. `agy` has no `usage` subcommand, so check the remaining quota in the usage view inside an interactive `agy` session before a large run.

### 2. Select the headwords

```bash
python3 -m src.batch_runner select --count 1000 --batch 2026-12-06-004
```

The command takes the first N eligible headwords in NGSL frequency order (the SFI rank). A headword is eligible when it has an exact match in the English Wiktionary headword list and is not archived, not in another selection or batch, and has no saved request under `dist/`. It writes `data/selections/<batch-id>.json` with the NGSL checksum and stops if fewer than N headwords are eligible. Read the selected words before running anything. Use `--run-root PATH` on every command if run directories live outside `dist/`, because the runner cannot see unlisted locations.

### 3. Prepare the batch

```bash
python3 -m src.batch_runner prepare --batch 2026-12-06-004
```

This writes `data/batches/<batch-id>.json` with the headwords, `max_senses` of 3, American English (`en-US`) and `request_mode: headword_array_v1`. It contains no Burmese definitions, and nothing from the older dictionaries is sent to the model. A batch without `request_mode` still runs one request per headword.

### 4. Run it

```bash
python3 -m src.batch_runner run --batch 2026-12-06-004 --model gemini-4-hydrogen-low
```

The runner sends one `agy` request that holds every headword and asks for a JSON array with one object per headword, in input order, each with up to three distinct everyday senses. Every sense has a part of speech, a short English sense, a Burmese translation, a Burmese explanation and an English usage note. The model may return null for a translation or explanation and must then say why in the usage note. The request timeout is one hour. The runner holds a lock so two runs cannot start at once.

### 5. Validate and archive

The runner archives nothing until the whole response passes these checks:

- the response is a JSON array with every requested headword exactly once, in order
- each headword has one to three senses, with no duplicate sense
- the Myanmar text contains Myanmar characters, and a null translation or explanation comes with a usage note
- `usage_note` is a string. A null note from an older batch is stored as an empty string, and the original response is kept unchanged.

When the response passes, the runner writes `data/entries/<batch-id>.jsonl` with one record per sense and saves the full response envelope once as `data/runs/<batch-id>-batch-envelope.json`. Each record holds the exact request, the original response, checksums, the requested model, the index of its headword and sense in the response, and the review status `unreviewed`. The runner then writes `data/runs/<batch-id>-batch-performance.json` and builds a local registry at `dist/batch-runner/<batch-id>/registry.db`. Nothing is published.

### 6. Check, commit and record

```bash
python3 -m src.build_dictionary --data data --output dist/check.db
python3 -m src.batch_runner status
```

The build re-checks every envelope checksum and every record against the original request, and it refuses to overwrite an existing output file. Compare the senses count with the performance record and read the status counts. Then commit the new `data/` files with a Conventional Commits message, and add the batch's numbers to this page. Do not commit the SQLite files in `dist/`.

### If a run is interrupted or rejected

- A saved request with no output means the attempt is uncertain. The runner stops and does not send another request.
- Invalid, truncated or incomplete output is kept for investigation and never retried or split automatically. Batch 003 failed this way on a null usage note. After the validator was changed, the same command was run again and it archived the saved response with no new request.
- Resume with the same batch, model and prompt. The manifest in `dist/batch-runner/<batch-id>/responses/` ties the three together, and the runner refuses a different one.
- Keep the run directory until the archive is verified.

The envelope that `agy` returns carries the duration and the token counts. It does not report the model's context window size, so context use is given here in tokens and not as a share of the window.

## Results by batch

| Batch | Headwords | Senses | Wall time | Input tokens | Output tokens | Thinking tokens | Total tokens | Response size |
| ----- | --------: | -----: | --------: | -----------: | ------------: | --------------: | -----------: | ------------: |
| 001   |       100 |    220 |   150.3 s |       16,578 |        25,585 |             257 |       42,163 |  73,171 chars |
| 002   |       300 |    492 |   471.5 s |       17,186 |        56,648 |              71 |       73,834 | 160,554 chars |
| 003   |       500 |    797 |   926.7 s |       17,793 |        93,545 |             171 |      111,338 | 258,540 chars |
| 004   |     1,000 |  1,238 |  1110.3 s |       19,420 |       144,494 |             214 |      163,914 | 398,197 chars |
| 005   |       852 |    869 |   401.8 s |       19,221 |       104,162 |             267 |      123,383 | 291,795 chars |
| 006   |     1,000 |  1,102 |   498.0 s |       20,575 |       139,091 |             214 |      159,666 | 376,519 chars |
| 007   |     1,000 |  1,137 |   536.3 s |       20,604 |       143,596 |             111 |      164,200 | 396,855 chars |
| 008   |     1,000 |  1,158 |   556.3 s |       20,574 |       149,209 |           9,215 |      169,783 | 379,048 chars |
| 009   |     1,000 |  1,100 |   536.8 s |       20,467 |       135,295 |             186 |      155,762 | 371,277 chars |
| 010   |     1,000 |  1,095 |   563.5 s |       20,550 |       140,505 |             211 |      161,055 | 388,516 chars |
| 011   |     1,000 |  1,102 |   558.3 s |       20,536 |       136,570 |             158 |      157,106 | 379,152 chars |
| 012   |     1,000 |  1,093 |   553.9 s |       20,568 |       133,350 |             164 |      153,918 | 363,938 chars |
| 013   |     1,000 |  1,118 |   552.3 s |       20,504 |       138,850 |             151 |      159,354 | 378,530 chars |
| 014   |     1,000 |  1,265 |   623.5 s |       20,463 |       152,042 |             163 |      172,505 | 419,302 chars |
| 015   |     1,000 |  1,160 |   605.0 s |       20,629 |       145,477 |             155 |      166,106 | 394,812 chars |
| 016   |     1,000 |  1,136 |   577.9 s |       20,668 |       147,945 |             215 |      168,613 | 398,461 chars |
| 017   |     1,000 |  1,042 |   495.1 s |       20,620 |       127,061 |             187 |      147,681 | 345,596 chars |
| 018   |     1,000 |  1,104 |   520.4 s |       20,645 |       135,500 |             131 |      156,145 | 365,977 chars |
| 019   |     1,000 |  1,164 |   519.5 s |       20,582 |       144,221 |             108 |      164,803 | 394,125 chars |
| 020   |     1,000 |  1,090 |   508.4 s |       20,700 |       134,469 |             282 |      155,169 | 366,884 chars |
| 021   |     1,000 |  1,222 |   517.2 s |       20,672 |       139,119 |             218 |      159,791 | 383,749 chars |
| 022   |     1,000 |  1,202 |   529.8 s |       20,547 |       147,549 |             183 |      168,096 | 407,842 chars |
| 023   |     1,000 |  1,072 |   510.4 s |       20,467 |       134,936 |             260 |      155,403 | 376,063 chars |
| 024   |     1,000 |  1,152 |   480.4 s |       20,562 |       135,418 |              87 |      155,980 | 374,590 chars |
| 025   |     1,000 |  1,197 |   470.1 s |       20,560 |       134,048 |              87 |      154,608 | 368,237 chars |
| 026   |     1,000 |  1,066 |   446.0 s |       20,649 |       127,940 |             187 |      148,589 | 349,701 chars |
| 027   |       557 |    630 |   313.2 s |       18,788 |        82,577 |             215 |      101,365 | 221,101 chars |
| Total |    24,309 | 28,023 | 14533.1 s |      541,128 |     3,429,202 |          13,868 |    3,970,330 |             – |

- Each batch was one request and one turn. No cache reads were reported.
- The input stays near 17,000 to 19,000 tokens because the prompt is small and grows only by the headword list. Most of the cost is output.
- Batch 003 took 926.7 s wall time and `agy` reported 923.4 s. The other batches show the same small gap of 2 to 3 seconds.
- The response size is the model's JSON answer. The stored envelope is larger, for example about 574 KB for batch 004.

Sense counts per headword, from the archived records:

| Batch | 1 sense | 2 senses | 3 senses |
| ----- | ------: | -------: | -------: |
| 001   |      14 |       52 |       34 |
| 002   |     133 |      142 |       25 |
| 003   |     241 |      221 |       38 |
| 004   |     776 |      210 |       14 |
| 005   |     835 |       17 |        0 |
| 006   |     905 |       88 |        7 |
| 007   |     867 |      129 |        4 |
| 008   |     856 |      130 |       14 |
| 009   |     902 |       96 |        2 |
| 010   |     905 |       95 |        0 |
| 011   |     898 |      102 |        0 |
| 012   |     909 |       89 |        2 |
| 013   |     887 |      108 |        5 |
| 014   |     758 |      219 |       23 |
| 015   |     853 |      134 |       13 |
| 016   |     870 |      124 |        6 |
| 017   |     956 |       43 |        0 |
| 018   |     902 |       92 |        6 |
| 019   |     842 |      152 |        6 |
| 020   |     912 |       86 |        2 |
| 021   |     796 |      186 |       18 |
| 022   |     806 |      186 |        8 |
| 023   |     932 |       64 |        4 |
| 024   |     852 |      144 |        4 |
| 025   |     807 |      189 |        4 |
| 026   |     935 |       64 |        1 |
| 027   |     486 |       69 |        2 |

Batches 001 and 002 contain frequent words, which have more senses. Batches 004 and 005 reach ranks up to 2,809, where words are rarer and the model usually gives one sense. Batch 005 gave 835 of its 852 headwords a single sense.

## Cost per headword

| Batch | Seconds per headword | Output tokens per headword | Total tokens per headword | Senses per headword | Output tokens per second |
| ----- | -------------------: | -------------------------: | ------------------------: | ------------------: | -----------------------: |
| 001   |                 1.50 |                        256 |                       422 |                2.20 |                      176 |
| 002   |                 1.57 |                        189 |                       246 |                1.64 |                      121 |
| 003   |                 1.85 |                        187 |                       223 |                1.59 |                      101 |
| 004   |                 1.11 |                        144 |                       164 |                1.24 |                      130 |
| 005   |                 0.47 |                        122 |                       145 |                1.02 |                      261 |
| 006   |                 0.50 |                        139 |                       160 |                1.10 |                      281 |
| 007   |                 0.54 |                        144 |                       164 |                1.14 |                      269 |
| 008   |                 0.56 |                        149 |                       170 |                1.16 |                      270 |
| 009   |                 0.54 |                        135 |                       156 |                1.10 |                      253 |
| 010   |                 0.56 |                        141 |                       161 |                1.09 |                      250 |
| 011   |                 0.56 |                        137 |                       157 |                1.10 |                      246 |
| 012   |                 0.55 |                        133 |                       154 |                1.09 |                      242 |
| 013   |                 0.55 |                        139 |                       159 |                1.12 |                      253 |
| 014   |                 0.62 |                        152 |                       173 |                1.26 |                      245 |
| 015   |                 0.61 |                        145 |                       166 |                1.16 |                      242 |
| 016   |                 0.58 |                        148 |                       169 |                1.14 |                      257 |
| 017   |                 0.50 |                        127 |                       148 |                1.04 |                      258 |
| 018   |                 0.52 |                        136 |                       156 |                1.10 |                      262 |
| 019   |                 0.52 |                        144 |                       165 |                1.16 |                      279 |
| 020   |                 0.51 |                        134 |                       155 |                1.09 |                      266 |
| 021   |                 0.52 |                        139 |                       160 |                1.22 |                      271 |
| 022   |                 0.53 |                        148 |                       168 |                1.20 |                      280 |
| 023   |                 0.51 |                        135 |                       155 |                1.07 |                      266 |
| 024   |                 0.48 |                        135 |                       156 |                1.15 |                      284 |
| 025   |                 0.47 |                        134 |                       155 |                1.20 |                      287 |
| 026   |                 0.45 |                        128 |                       149 |                1.07 |                      289 |
| 027   |                 0.56 |                        148 |                       182 |                1.13 |                      266 |

Larger batches are cheaper per headword for two reasons: the fixed prompt is shared, and later headwords are rarer and get fewer senses. Speed in output tokens per second varied between about 100 and 290, so time estimates are rough. A batch of 1,000 headwords took between 446 s and 1,110 s.

Batches of rare words cost about 0.45 to 0.55 s and 145 to 180 total tokens per headword, because almost every word gets one sense. Frequent words cost batch 001's rate of about 1.5 s and 420 tokens. Across all 27 batches, the average was about 0.6 s and 163 total tokens per headword.

## Comparison with one request per headword

The first design sent one request per headword. Two runs of that design were discarded and replaced by the array runs above.

- A run of 100 headwords took 749.5 s, which is 7.5 s per headword. The array run of the same 100 words took 150.3 s, about five times faster.
- A sampled single-headword request used 16,277 input tokens and 920 output tokens in 6.0 s. The prompt overhead of about 16,000 input tokens repeats on every request, so 100 requests pay it 100 times. The array request pays it once.
- An interrupted run of 300 headwords had finished 52 requests in 373 s, 7.2 s each, when it was stopped.

The output text for each headword is similar in both designs, so the saving is mostly time and repeated input.

## Problems found

- **Null usage notes (batch 003).** 742 of 797 senses had `usage_note: null`. The validator required a string, so the run stopped after the model had answered. Nothing was archived and nothing was retried. Re-checking the saved response showed no other error. The validator now accepts a null note and stores it as an empty string, while the original response is kept unchanged. The batch prompt now says the note must always be a string, with an empty string when there is nothing to add. Batch 004 used the new prompt and returned no null notes. Batch 003 used the old wording and its stored request is unchanged.
- **Function words (batch 001).** Five senses have no Burmese translation: "be", "of", "have", "it" and "do". The model left them empty as the prompt allows, and explained why in the usage note. Closed-class words such as these need a careful human review.
- **A headword with no sense (batch 017).** The model returned no English sense and no Burmese text for "kernei", with a note that it is likely a typo for "kernel". The other 999 headwords were valid, but the runner rejects a response with any invalid headword. After inspecting the saved response, "kernei" was recorded in `data/excluded-headwords.json` with the reason, and the same run command archived the other 999 from the saved response with no new request. Selection never picks an excluded headword again, and the registry marks it `excluded`. The same thing may happen with other rare or misspelled Ornagai entries in any future pool.
- **Validation check lagged.** A wait loop used a stale marker file, so the full-dataset build reported with several batches was the previous batch's result. The batch runner still validated every response before archiving. A fresh build over all 27 batches afterwards passed with 28,106 senses, which equals the number of archived records.
- **Slow build and tests (fixed).** The dictionary build grew from a few seconds to about 100 s, and the test suite to 11 to 14 minutes, as batches were added. Profiling showed two causes: every sense row stored a full copy of its batch's response, which made the database 15.4 GB, and the build re-hashed and re-parsed each batch file and response for every sense. Each response is now stored once and parsed once. The build takes 11 s, the database is 492 MB (28,106 senses, 110 stored responses) and the test suite takes about 2 minutes 40 seconds. The `source_provenance` view keeps its old columns.
- **Stale test data.** The tests copied the live `data/` folder, so batches that were only partly generated changed counts and broke the registry fixtures. The tests now copy only the committed baseline files.
- **Output limits.** None was reached at 1,000 headwords and about 144,000 output tokens in one answer. The limit is not known, so a much larger batch could still be cut off. The runner would keep a truncated answer and stop.

## Quota left after the runs

`agy` has no `usage` subcommand and `agy models` lists only model IDs. The remaining quota is shown by the usage view inside the interactive `agy` session. A screenshot of that view taken after batch 004 and before batch 005 showed:

| Group                                                         | Limit     | Remaining | Refreshes in  |
| ------------------------------------------------------------- | --------- | --------: | ------------- |
| Gemini models (Gemini 4 Neon, Carbon, Hydrogen, Orchestrator) | Weekly    |    93.74% | 6 d 18 h 15 m |
| Gemini models                                                 | Five hour |    95.11% | 4 h 15 m      |
| Claude and GPT models (Claude Opus 5.5, Claude Sonnet 5.5)    | Weekly    |   100.00% | not shown     |

The screen showed lines 1 to 17 of 30, so other limits for the Claude and GPT group were not visible. The percentage before the runs was not recorded, so the share the batches used cannot be worked out exactly. The first four used 391,249 tokens, and the Gemini weekly limit still had 93.74% left. Quota percentages do not prove a zero charge, so check the plan and overage settings before a large run.

## Where the records live

- Each batch file, its selection and its senses are in the repository under `data/batches/`, `data/selections/` and `data/entries/`.
- The full response envelope and a performance record for each batch are under `data/runs/`, named `<batch-id>-batch-envelope.json` and `<batch-id>-batch-performance.json`.
- The performance record holds the wall time, the time `agy` reported, the token counts, the request and response sizes and the number of senses.
- The work is on the local branch `feat/excluded-headwords` of the repository. At the time of writing it had not been pushed or opened as a pull request, so there are no commit links yet. Each batch has its own commit, titled `feat: add batch 2026-12-06-NNN`. The code commits are `34d4f43` (array mode and batch 001), `f7d41bc` (null usage notes, with batch 003), `afe8688` (tiered selection) and `fe1ff8e` (excluded headwords). `data/excluded-headwords.json` lists the one excluded headword.

## Limitations and open work

- All 28,023 senses from these batches (28,106 with the earlier pilots) are unreviewed. Review happens in a separate web app, and none of this data is ready for learners.
- Only one model and one effort level were used. Quality was not compared with other models.
- The NGSL and Ornagai pools are finished. More headwords would need the full English Wiktionary list or another source, which is a decision for the project lead. The Ornagai tier included suffixes, phrases and proper nouns, which need a careful review.
- Check the agy quota again. It was last read after batch 004.
- Licensing is decided: the whole dataset is to be released under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) and the code stays MIT. This follows the upstream NGSL and Wiktionary licenses, which are CC BY-SA 4.0. Google does not claim ownership of Gemini output and does not ban sharing it (Gemini API terms effective 2026-03-23, checked 2026-12-07), but the terms bar using the service to build competing models, so re-check them before each release. Still open before publishing: a contributor agreement for reviewers, and board or counsel approval. Human review of the AI-generated words is a separate process and is not a condition of publishing; a release must label the data as unreviewed and AI-generated. Win Metta takes no position on the copyright of machine-generated text; users must work out the rules that apply to them. See `LICENSE-DATA.md` and `DATA-LICENSES.md` in the repository.
- Set this page's status to `published` and add it to Home and the sidebar once it has been reviewed.
