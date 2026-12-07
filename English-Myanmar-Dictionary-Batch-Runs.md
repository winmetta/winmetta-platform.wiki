# English–Myanmar dictionary: batch runs, token use and time

| Field        | Value                                                                 |
| ------------ | --------------------------------------------------------------------- |
| Category     | English–Myanmar dictionary                                            |
| Tags         | dictionary, english, burmese, gemini, antigravity, agy, batch, tokens |
| Status       | draft                                                                 |
| Created by   | Anthropic — Claude Sonnet 5.5                                         |
| Date created | 2026-12-06                                                            |
| Last updated | 2026-12-06                                                            |

This page records how the first five batches of the [english-myanmar-dictionary-data](https://github.com/winmetta/english-myanmar-dictionary-data) repository were generated: how many headwords each batch held, how long it took, how many tokens it used and what went wrong. All five batches ran on 2026-12-06 with the Antigravity CLI (`agy`) and the model `gemini-4-hydrogen-low`. Every generated sense is still `unreviewed` machine output. Neither the English senses nor the Burmese text has been checked by a Burmese reader.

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

- Five batches of 100, 300, 500, 1,000 and 852 headwords produced 3,616 senses for 2,752 headwords in about 51 minutes of generation and 514,632 tokens. Together with the 57 headwords of the earlier pilots, all 2,809 headwords of the NGSL 1.2 pool are now generated.
- Sending every headword of a batch in one request and reading back a JSON array worked up to 1,000 headwords. No response was cut off.
- Time and output grow roughly in line with the number of headwords. Plan on about 1 to 2 seconds and 140 to 260 output tokens per headword.
- One batch failed validation, and the cause was a null `usage_note` in 742 senses, not a broken response. The validator now stores a null note as an empty string and the prompt asks for a string.
- After batch 004 the Gemini weekly limit showed 93.74% remaining and the five-hour limit 95.11%. The quota was not read again after batch 005.
- Batch 005 took the last 852 eligible headwords, so none is left to select. Any further batch needs a wider pool.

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
| 004   |     1,000 |  1,238 | 1,110.3 s |       19,420 |       144,494 |             214 |      163,914 | 398,197 chars |
| 005   |       852 |    869 |   401.8 s |       19,221 |       104,162 |             267 |      123,383 | 291,795 chars |
| Total |     2,752 |  3,616 | 3,060.6 s |       90,198 |       424,434 |             980 |      514,632 |             – |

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

Batches 001 and 002 contain frequent words, which have more senses. Batches 004 and 005 reach ranks up to 2,809, where words are rarer and the model usually gives one sense. Batch 005 gave 835 of its 852 headwords a single sense.

## Cost per headword

| Batch | Seconds per headword | Output tokens per headword | Total tokens per headword | Senses per headword | Output tokens per second |
| ----- | -------------------: | -------------------------: | ------------------------: | ------------------: | -----------------------: |
| 001   |                 1.50 |                        256 |                       422 |                2.20 |                      176 |
| 002   |                 1.57 |                        189 |                       246 |                1.64 |                      121 |
| 003   |                 1.85 |                        187 |                       223 |                1.59 |                      101 |
| 004   |                 1.11 |                        144 |                       164 |                1.24 |                      130 |
| 005   |                 0.47 |                        122 |                       145 |                1.02 |                      261 |

Larger batches are cheaper per headword for two reasons: the fixed prompt is shared, and later headwords are rarer and get fewer senses. Speed in output tokens per second varied between about 100 and 176, so time estimates are rough.

Batch 005 was the cheapest per headword at 0.47 s and 145 total tokens, because almost every word got one sense. For a future batch of rare words, expect a similar rate. For frequent words, expect batch 001's rate of about 1.5 s and 420 tokens.

## Comparison with one request per headword

The first design sent one request per headword. Two runs of that design were discarded and replaced by the array runs above.

- A run of 100 headwords took 749.5 s, which is 7.5 s per headword. The array run of the same 100 words took 150.3 s, about five times faster.
- A sampled single-headword request used 16,277 input tokens and 920 output tokens in 6.0 s. The prompt overhead of about 16,000 input tokens repeats on every request, so 100 requests pay it 100 times. The array request pays it once.
- An interrupted run of 300 headwords had finished 52 requests in 373 s, 7.2 s each, when it was stopped.

The output text for each headword is similar in both designs, so the saving is mostly time and repeated input.

## Problems found

- **Null usage notes (batch 003).** 742 of 797 senses had `usage_note: null`. The validator required a string, so the run stopped after the model had answered. Nothing was archived and nothing was retried. Re-checking the saved response showed no other error. The validator now accepts a null note and stores it as an empty string, while the original response is kept unchanged. The batch prompt now says the note must always be a string, with an empty string when there is nothing to add. Batch 004 used the new prompt and returned no null notes. Batch 003 used the old wording and its stored request is unchanged.
- **Function words (batch 001).** Five senses have no Burmese translation: "be", "of", "have", "it" and "do". The model left them empty as the prompt allows, and explained why in the usage note. Closed-class words such as these need a careful human review.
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
- The work is on the branch `feat/multiword-array-batches` of the repository. At the time of writing it was committed locally and had not been pushed or opened as a pull request, so there are no commit links yet. The batch commits are `34d4f43` (array mode and batch 001), `85f90bc` (batch 002), `f7d41bc` (batch 003 and the null-note fix) and `bf5282a` (batch 004) and `d89116e` (batch 005).

## Limitations and open work

- All 3,616 senses are unreviewed. Review happens in a separate web app, and none of this data is ready for learners.
- Only one model and one effort level were used. Quality was not compared with other models.
- The NGSL pool is finished. More headwords would need a different source or a wider selection rule, which is a decision for the project lead.
- The copyright status of the AI-generated Burmese text and the terms for sharing the combined dataset (NGSL is CC BY-SA 4.0) are undecided. See the repository's `DATA-LICENSES.md`.
- Update this page after each new batch, and set its status to `published` and add it to Home and the sidebar once it has been reviewed.
