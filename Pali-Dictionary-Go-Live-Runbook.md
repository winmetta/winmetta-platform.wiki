# Pāḷi dictionary: go-live runbook

<!-- markdownlint-disable MD060 -->

| Field        | Value                                      |
| ------------ | ------------------------------------------ |
| Category     | Pāḷi dictionary                            |
| Tags         | pali-dictionary, runbook, release, go-live |
| Status       | draft                                      |
| Created by   | Anthropic — Claude Sonnet 5.5              |
| Date created | 2026-12-04                                 |
| Last updated | 2026-12-04                                 |

How a developer switches the Pāḷi Dictionary page (`/<locale>/mini-apps/pali-dictionary/`) from its sample entries to the real data, and how to move it to a new dataset release later. The design is in [`docs/pali-dictionary.md`](https://github.com/winmetta/winmetta-platform/blob/main/docs/pali-dictionary.md) §6; this page is the checklist. The AWS sign-in and the upload commands are in the private operations runbook (§14), not here.

Every step changes production except the checks. Do them in order, and stop at the first check that fails.

## What you are switching

- The page reads **lookup shards**: about 8,800 small JSON files built from the dictionary dataset's master database (v0.2.1: 8,844 shards, 346,848 entries, 293,734 headwords).
- They live in the site's own bucket under `dict-data/<release tag>/`, so the browser fetches them from the same origin as the page (no CORS). A new release gets a new folder, and the site deploy never touches `dict-data/`.
- The switch is one setting, `PUBLIC_PALI_DATA_URL`. When it is empty the page answers from sample entries and shows a "Sample entries" notice. When it names a shard folder, the page does real lookups and the notice disappears.

## Before you start

1. **Pick the release tag** (for example `v0.2.1`) and confirm it exists: `gh release view <tag> --repo winmetta/pali-myanmar-dictionaries`.
2. **Check the pin matches.** `apps/web/package.json` must point `@winmetta/pali-text` at the same release (`releases/download/<tag>/winmetta-pali-text-…tgz`). The page and the shards must use the same headword key version; if they differ, the page shows a key-mismatch error instead of results.
3. **Check the review state.** Production already has `PUBLIC_MINI_APPS=true`, so the page is public. Real data makes it live for visitors. Confirm the Burmese labels are reviewed (the open item in `docs/pali-dictionary.md`), or accept that they go out unreviewed.
4. **Check the tools:** `gh` (signed in), `zstd`, `tar`, `aws` and `curl`.

## Steps

### 1. Upload the shards

Follow the private runbook §14, "Upload the dictionary shards". In short, `scripts/publish-dictionary-shards.sh <tag>` downloads the release's `pali-lookup-shards.tar.zst`, checks it against `SHA256SUMS`, unpacks it and copies it to `dict-data/<tag>/` with a one-year immutable cache. Run it with `--dry-run` first. It only adds files, so it is safe to run again after an interruption.

### 2. Check the files from the public address

Nothing is switched yet, so this is safe:

```bash
tag=v0.2.1
curl -s https://app.winmetta.org/dict-data/$tag/index.json
```

Expect `"v":1`, `"keyVersion":1` and the shard count from the release notes (8,844 for v0.2.1). Then fetch one shard and `sources.json`; both must return 200 with JSON:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://app.winmetta.org/dict-data/$tag/sources.json
```

If `index.json` is missing or the count is lower than the release's, the upload did not finish: run step 1 again.

### 3. Set the variable

Set `PUBLIC_PALI_DATA_URL` in the GitHub `production` environment of `winmetta/winmetta-platform` to the folder, with no trailing slash:

```bash
gh variable set PUBLIC_PALI_DATA_URL --env production --repo winmetta/winmetta-platform \
  --body "https://app.winmetta.org/dict-data/$tag"
```

(Or Settings → Environments → production → Variables.) The page is built with this value, so nothing changes until the next deploy.

### 4. Deploy

Run the **Deploy web** workflow on `main` (Actions → Deploy web → Run workflow, ref `main`), or `gh workflow run deploy-web.yml --repo winmetta/winmetta-platform --ref main`. Wait for it to finish; it rebuilds the site with the new setting and invalidates the CDN.

### 5. Check the live page

1. Open `https://app.winmetta.org/en/mini-apps/pali-dictionary/` in a private window. The "Sample entries" notice must be gone.
2. Look up a few words in Burmese script (for example ပဋိ, ဓမ္မ). Expect one card per dictionary, each with its source and, where known, volume and page.
3. Look up a CC BY-SA OCR entry's word and check that the attribution text and the share-alike terms are shown.
4. In the browser's network tab, the requests go to `/dict-data/<tag>/s/….json` and return 200.
5. Check the "About these sources" list: the two U Hoke Sein dictionaries carry the author's name (release v0.2.1 and later).

## Undo

Clear the variable and deploy again; the page returns to sample entries. The uploaded folder can stay: it does nothing until a build points at it.

```bash
gh variable delete PUBLIC_PALI_DATA_URL --env production --repo winmetta/winmetta-platform
gh workflow run deploy-web.yml --repo winmetta/winmetta-platform --ref main
```

## Moving to a newer dataset release

1. Release the dataset (`pali-myanmar-dictionaries` `AGENTS.md` §3).
2. In `winmetta-platform`, point `apps/web/package.json` and `package-lock.json` at the new tag and open a PR. If the headword key version changed, the PR must say so.
3. Upload the new shards (step 1) and check them (step 2) **before** merging. The old folder keeps serving the old page until the new build goes live, so there is no gap.
4. Set `PUBLIC_PALI_DATA_URL` to the new folder (step 3) and deploy (step 4), then check the page (step 5).
5. Old `dict-data/<tag>/` folders can be deleted later, once no deployed build uses them.

## Troubleshooting

| Symptom                                              | Likely cause                                                                                                                  |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| "Sample entries" notice still shown after the deploy | The variable is empty or has a trailing slash, or the deploy ran before the variable was set. Check it, then deploy again.    |
| Key-mismatch error on the page                       | `@winmetta/pali-text` and the shards are from releases with different key versions. Pin the same release.                     |
| Lookups fail with 403 or 404                         | The upload is incomplete or the folder name differs from the variable. Compare `index.json`'s shard count with the release's. |
| Old answers after a re-upload                        | Files are cached for a year because folders are immutable. Upload to a new folder instead of overwriting.                     |
