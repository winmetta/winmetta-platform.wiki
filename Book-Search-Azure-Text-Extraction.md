# Book search text-only extraction on Azure

| Field        | Value                                                    |
| ------------ | -------------------------------------------------------- |
| Category     | Book search                                              |
| Tags         | azure, vm, backfill, text-layer, runbook, dhamma-library |
| Status       | published                                                |
| Created by   | Anthropic — Claude Sonnet 5.5                            |
| Date created | 2026-11-24                                               |
| Last updated | 2026-11-24                                               |

This page records how the whole Dhamma Library was read for text on a temporary Azure VM, so the run can be repeated. The run only extracts text from the PDFs' own text layers. It does no OCR: pages without a usable text layer are counted and left for later. The results are in [Book search library text-layer survey](Book-Search-Library-Text-Layer-Survey). The design is in `docs/book-search.md` in the [winmetta-platform](https://github.com/winmetta/winmetta-platform) repository, under "Azure backfill pilot".

Subscription, tenant and network details are not on this page. They are in the private operations repository.

## Table of contents

- [Summary](#summary)
- [Before you start](#before-you-start)
- [Step 1: prepare the code](#step-1-prepare-the-code)
- [Step 2: create the VM](#step-2-create-the-vm)
- [Step 3: run the extraction](#step-3-run-the-extraction)
- [Step 4: watch it](#step-4-watch-it)
- [Step 5: fetch the results](#step-5-fetch-the-results)
- [Step 6: stop paying](#step-6-stop-paying)
- [The runner script](#the-runner-script)
- [Cost and time](#cost-and-time)
- [Problems met](#problems-met)

## Summary

- **What ran:** `npm run book-search:backfill -- --ocr never --workers 8`, then `npm run book-search:build -- --allow-incomplete` on one VM. Workers are parallel book downloads. Extraction is light because it only calls `pdftotext`.
- **Where:** an Ubuntu 24.04 VM in the `westus2` region, size `Standard_D4as_v7` (4 cores, 16 GiB), with a 256 GiB standard SSD, in its own resource group.
- **How long:** the backfill took 21 minutes. The whole job, from creating the VM to the finished index, took about 25 minutes.
- **Result:** 3,009 books and 865,454 pages read. 74,984 pages (8.7%) had a usable text layer and went into a 366 MiB index. The rest need OCR.

## Before you start

1. **Check the Azure account.** Run `az account show` and confirm that the tenant and subscription are the Win Metta ones listed in the private operations repository (`docs/services-and-subscriptions.md`). Stop if they differ.
2. **Check the credit.** The subscription uses the Azure nonprofit sponsorship credit. Check the balance and expiry in the private repository's notes before a run. A run like this costs a few dollars.
3. **Get approval.** Creating cloud resources needs the maintainer's approval first.
4. **Check the VM size is available.** Some sizes are blocked for the subscription in a region. `Standard_D4as_v5` was, in `westus2`. Check with:

```bash
az vm list-skus -l westus2 --size Standard_D4as_v7 --query '[0].restrictions'
```

An empty list `[]` means the size can be used.

## Step 1: prepare the code

The backfill needs the `--ocr` option. If it is not yet in the repository's default branch, apply it as a patch on top of a fixed commit, so the run records exactly which code it used.

- Pick the commit (`REVISION`) and keep the patch file (`PATCH_FILE`) with the run's notes.
- The change adds `--ocr auto|never` to `apps/book-search/src/backfill.ts` (default `never`) and records the reason a page needs OCR in the progress file.
- Run the book-search tests locally before using the patch: `npx vitest run apps/book-search`.

## Step 2: create the VM

Create a separate resource group so everything can be removed at once. Replace the placeholders with your own values.

```bash
az group create -n <resource-group> -l westus2 --tags purpose=book-search-text-only
```

Make a key pair for this run only:

```bash
ssh-keygen -t ed25519 -N '' -f ./vm-key
```

Create the VM with no inbound rules, then allow SSH only from your own address:

```bash
az vm create -g <resource-group> -n <vm-name> --image Ubuntu2404 \
  --size Standard_D4as_v7 --os-disk-size-gb 256 --storage-sku StandardSSD_LRS \
  --admin-username azureuser --ssh-key-values ./vm-key.pub \
  --public-ip-sku Standard --nsg-rule NONE
```

```bash
az network nsg rule create -g <resource-group> --nsg-name <vm-name>NSG -n ssh-my-ip \
  --priority 100 --access Allow --protocol Tcp --destination-port-ranges 22 \
  --source-address-prefixes <your-public-ip>/32
```

The disk must hold all the PDFs (about 114 GiB) plus the records and the index. A 256 GiB disk left about 190 GiB spare.

## Step 3: run the extraction

Copy the runner script and the patch to the VM and start the script in the background, so it keeps going if your connection drops:

```bash
scp -i ./vm-key runner.sh textonly.patch azureuser@<vm-address>:~/
```

```bash
ssh -i ./vm-key azureuser@<vm-address> \
  'REVISION=<commit> PATCH_FILE=$HOME/textonly.patch WORKERS=8 nohup ./runner.sh > run.log 2>&1 < /dev/null &'
```

The script installs the tools, checks out the code, runs the backfill, builds the index and packs the results into `~/textonly-results.tar.gz`. It prints `DONE` at the end.

## Step 4: watch it

Each finished book adds one line to `backfill-progress.jsonl`. Books are processed from the smallest file to the largest, so the early count goes up quickly and the last books are slow.

```bash
ssh -i ./vm-key azureuser@<vm-address> \
  'cd book-search-work; wc -l backfill-progress.jsonl; du -sh pdfs; tail -1 ../run.log'
```

The job is done when `~/textonly-results.tar.gz` exists. Rerunning the script is safe: finished pages are not redone.

## Step 5: fetch the results

```bash
scp -i ./vm-key azureuser@<vm-address>:textonly-results.tar.gz .
tar -xzf textonly-results.tar.gz
```

The archive has the per-page records (`state/`), the index and its checksum (`dist/`), the progress file, the tool versions and the run time. The progress file gives, for each book, its page count, how many pages were read from text, how many need OCR and why. The survey and book lists were made from it.

## Step 6: stop paying

Once the results are saved locally, deallocate the VM. This stops the compute charge and can be undone:

```bash
az vm deallocate -g <resource-group> -n <vm-name>
```

A stopped VM still costs a few cents a day for its disk. When nothing more is needed from it, delete the whole resource group. Deleting cannot be undone, so confirm with the maintainer first.

```bash
az group delete -n <resource-group>
```

## The runner script

```bash
#!/usr/bin/env bash
# Text-only extraction of the whole Dhamma Library on a temporary Ubuntu VM.
# Needs REVISION (a winmetta-platform commit) and PATCH_FILE (a diff to apply on top).
set -euo pipefail

prepare_tools() {
    export DEBIAN_FRONTEND=noninteractive
    sudo apt-get -o DPkg::Lock::Timeout=180 update -qq
    sudo apt-get -o DPkg::Lock::Timeout=180 install -y -qq git curl poppler-utils tesseract-ocr
    if [[ ! -x "${HOME}/.local/bin/mise" ]]; then
        curl --retry 4 -fsSL https://mise.run | sh
    fi
    export PATH="${HOME}/.local/bin:${PATH}"
}

prepare_checkout() {
    local checkout="$1"
    if [[ ! -d "${checkout}/.git" ]]; then
        git clone --quiet https://github.com/winmetta/winmetta-platform.git "${checkout}"
    fi
    cd "${checkout}"
    git checkout --quiet --detach "${REVISION:?}"
    if [[ -f apps/book-search/src/ocr-mode.ts ]]; then :; else git apply "${PATCH_FILE:?}"; fi
    mise trust
    mise install
    mise exec -- npm ci --workspace @winmetta/book-search --no-audit --no-fund
}

main() {
    export BOOK_SEARCH_WORK_DIR="${HOME}/book-search-work"
    mkdir -p "${BOOK_SEARCH_WORK_DIR}"
    prepare_tools
    prepare_checkout "${HOME}/winmetta-platform"
    {
        printf 'Revision: '
        git rev-parse HEAD
        mise exec -- node --version
        pdftotext -v
    } >"${BOOK_SEARCH_WORK_DIR}/versions.txt" 2>&1
    SECONDS=0
    # Exit status 2 means some books need attention; the build still runs.
    mise exec -- npm run book-search:backfill -- --ocr never --workers "${WORKERS:-8}" || true
    printf '%s\n' "${SECONDS}" >"${BOOK_SEARCH_WORK_DIR}/backfill-seconds.txt"
    mise exec -- npm run book-search:build -- --allow-incomplete --version azure-textonly
    tar -C "${BOOK_SEARCH_WORK_DIR}" -czf "${HOME}/textonly-results.tar.gz" \
        state dist backfill-progress.jsonl versions.txt backfill-seconds.txt
    printf 'DONE\n'
}

main "$@"
```

## Cost and time

| Item                                                                    | Estimate               |
| ----------------------------------------------------------------------- | ---------------------- |
| VM, `Standard_D4as_v7`, about 1 hour at USD 0.182 per hour              | about USD 0.20         |
| 256 GiB standard SSD, prorated by the day                               | about USD 0.65 per day |
| Downloading the library from the CDN (about 114 GiB at USD 0.01 per GB) | about USD 1.20         |
| **Total**                                                               | **under USD 3**        |

These are list-price estimates, not invoiced charges. Azure applies the sponsorship credit automatically.

## Problems met

- **`Standard_D4as_v5` was not available** for the subscription in `westus2`, so the run used `Standard_D4as_v7`.
- **Pages left unrecorded are not an error.** With `--ocr never`, a page with no usable text is counted as needing OCR and not saved. A scan-only book therefore has no page records, and the build skips it. Use `--allow-incomplete` so books that are only partly text are still built.
- **Two commands need the work folder set.** If you run the build on another machine, set `BOOK_SEARCH_WORK_DIR` the same way as for the backfill, or the build reads the wrong records.
