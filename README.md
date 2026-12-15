# adpi-data

The public current-state data feed for **Ad Platform Intelligence**.

This repository is machine-written. The acquisition pipeline on Oracle replaces
the whole branch on every successful run. **Do not edit anything here by hand** —
the next publish overwrites it.

## Where it is read

The human-readable home is **Paid Media Decoded** — <https://paidmediadecoded.com/>.
It explains how these platforms work and publishes feature guides built from
these records at <https://paidmediadecoded.com/features/>.

The feed itself is machine-written and read directly over
`raw.githubusercontent.com`. The **Ad Platform Capability Explorer** —
<https://rajeevg.com/solutions/capability-explorer> — also renders these records.

## What is here

| File | What it is |
| --- | --- |
| [`dataset.json`](https://raw.githubusercontent.com/Rajeev-SG/adpi-data/main/dataset.json) | The current-state v2 export: normalised ad-platform capabilities with provenance. |
| [`dataset.ndjson`](https://raw.githubusercontent.com/Rajeev-SG/adpi-data/main/dataset.ndjson) | The same records, one JSON object per line, for streaming consumers. |
| [`history.json`](https://raw.githubusercontent.com/Rajeev-SG/adpi-data/main/history.json) | The fact-history/changelog: one entry per fact version, with its evidence pointer and when it was first seen, last verified and (if superseded) when it stopped being current. |
| [`history.ndjson`](https://raw.githubusercontent.com/Rajeev-SG/adpi-data/main/history.ndjson) | The same history entries, one JSON object per line, for streaming consumers. |
| [`changes/latest.json`](https://raw.githubusercontent.com/Rajeev-SG/adpi-data/main/changes/latest.json) | Material-only change feed index: the latest ISO week and the week files it points at. |
| `changes/<ISO-week>.json` (for example [`changes/2026-W47.json`](https://raw.githubusercontent.com/Rajeev-SG/adpi-data/main/changes/2026-W47.json)) | One week of material changes only: new, removed, maturity, market, interface and deprecation events, each with an official source URL. |

Each publish is a single commit that replaces the previous one for the
current-state and history files, so those always point at the newest export. The
*history* artifact is how change accumulates: it is derived from the superseded
versions the current-state export drops, so a consumer can see what changed and
where a fact was superseded or retired. The *change feed* accumulates one file
per ISO week under `changes/`; it is the filtered reading of history, with
re-crawl churn removed, and `changes/latest.json` names the week to poll.

History is optional-but-expected: a run that cannot produce it still publishes
the current state, and the run status records whether history was published.
History accrues from first observation only; an empty or short history is an
honest artifact, not a claim that nothing ever changed.

The change feed is optional-but-expected on the same terms. An event ships only
with an official vendor source URL; a week with no events is published as an
empty list, which means "we looked and nothing material happened".

## Coverage and freshness (published, not deferred)

The coverage/gaps and freshness halves of the product are **already delivered on
every publish** as top-level fields of `dataset.json` (#60) — no separate
artifact is needed:

- **`coverage`** — a stated, not implied, manifest: `record_count`, per-`vendor`,
  per-`family` and per-source-class counts, and a `known_gaps` block
  (`unknown_availability`, `unknown_maturity`, `missing_family`). A consumer can
  see why a specific question may be unevidenced instead of reading breadth as
  completeness.
- **`freshness_note`** — the export's own statement that `generated_at` is
  publication time, never evidence freshness.
- **per record** — `last_verified_at` (when the fact was confirmed),
  `last_checked_at` (when the source was last examined) and `reconfirmed` (the
  source was examined after verification and the fact was unchanged).

These ship inside the current-state payload, so they travel with the facts.

## What a record contains

Each capability record carries:

- identity — `id`, `vendor`, `platform`, `name`, `capability_type`;
- behaviour — `control_mode` (`control` / `signal` / `recommendation` /
  `automatic` / `reporting_only` / `not_applicable`) and `maturity`;
- **evidence basis** — `evidence_basis` (`documented` / `account_observed` /
  `vendor_announced` / `unknown`) and **availability** (`supported` /
  `conditional` / `unknown`);
- scope — markets (ISO-3166 alpha-2 countries; regions a vendor names, such
  as `EU` or `EEA`, stay regions and are not expanded into countries),
  objectives, placements, campaign types, prerequisites, exclusions and
  structured `conditions`;
- provenance — source id/URL, a locator pointer, shortened evidence hashes and
  `last_verified_at`.

## Two different times — do not confuse them

- **`generated_at`** (top level) is when this export file was produced.
  Publication time. It says nothing about how current the facts are.
- **`last_verified_at`** (per record) is when that fact was last checked
  against its source. **This is evidence freshness.**

A recently published file can contain facts verified long ago. Read
`last_verified_at` per record; do not use `generated_at` as a freshness claim.
The same honesty applies to `history.json`: its `generated_at` is when the
history export was produced (publication time), not when the underlying facts
were last checked. Use the per-entry `first_seen_at`/`last_verified_at` for the
fact's own timeline. Richer freshness and coverage semantics are tracked
upstream (#60).

## Read it correctly

- **`evidence_basis` is load-bearing.** `documented` means a vendor help page
  states it; `account_observed` would mean it was seen live in a specific
  account. The public documentation pipeline can only produce `documented` or
  `vendor_announced`, with `conditional` or `unknown` availability. Do not read
  `documented` as "available in my account".
- **`availability: supported` requires account observation.** Documentation
  alone can only yield `conditional` (it exists, with conditions the account
  may not meet) or `unknown`. An unqualified "yes" is an account-level claim.
- **Vendors are not equivalent.** A `control_mode` difference is meaningful: a
  hard keyword target, an audience input used by optimisation, and an automatic
  placement are different things. The dataset keeps vendor-native concepts; no
  semantic-equivalence assumption is made across vendors.

## How it is published

Source of truth: [Rajeev-SG/ad-platform-intelligence](https://github.com/Rajeev-SG/ad-platform-intelligence),
specifically `deploy/publish/publish_public_dataset.py`, invoked by the Oracle
run wrapper after a successful acquisition run.

It pushes over SSH with a deploy key scoped to this repository only, so the
credential cannot read or write anything else. **Last-known-good:** a failed run
or a failed publish leaves the previous commit serving unchanged — the pipeline
writes its export atomically and the publisher validates before pushing, so a
broken refresh never replaces good data with bad.

## Licence and attribution

This data is licensed **CC BY-NC 4.0** (Attribution-NonCommercial 4.0
International). The full legal code is in [`LICENSE`](https://raw.githubusercontent.com/Rajeev-SG/adpi-data/main/LICENSE).

You may share and adapt it for non-commercial purposes, provided you credit the
source. Cite **Paid Media Decoded, <https://paidmediadecoded.com/>**, with a
link. For example: "Data: Paid Media Decoded (paidmediadecoded.com), CC BY-NC 4.0."
Commercial use needs permission first.

## What is deliberately not here

Facts and provenance only. No credentials, no tokens, no session or task
identifiers, and no verbatim vendor prose beyond a short stable locator pointer.
The publisher re-checks that contract before every write.
