# Changelog

## OMTL-1.0 — 2026-12-20

Initial release.

- `LICENSE`: full text of the Open-Model Training License, version 1.0.
  - §1.6 defines "Training Use" broadly (training, fine-tuning, RLHF/DPO,
    distillation, evaluation, benchmarks, embeddings, RAG indexes, synthetic
    data, dataset assembly).
  - §1.7-1.8 define "Open Model" by reference to OSAID v1.0; §1.8 also states
    the test directly, so the license keeps its meaning if OSAID changes.
  - §1.9 and §3.2 require an OMTL-Conformant Release, so the condition
    travels downstream.
  - §3.4 reserves text-and-data-mining rights (EU DSM Art. 4(3), UK CDPA
    s.29A).
  - §3.5 exempts use of general-purpose AI assistants on the work.
  - §3.7 blocks circumvention via affiliates, hosted APIs and Outputs.
  - §4 provides automatic termination with a 30-day cure for a first breach.
- `ADDENDUM.md`: one-clause version for projects that must keep an existing
  license (MIT/Apache-2.0/BSD).
- `METADATA.md`: SPDX, package-manifest, REUSE and dataset-card snippets.
- `FAQ.md`, `README.md`, `README.zh-CN.md`, `robots.txt.example`.

### Notes

- Source-available, not OSI-approved (OSD §6: no discrimination against fields
  of endeavour).
- No "or later version" clause in 1.0.
- Not legal advice.

## OMTL-1.0 (revision, same version date) — 2026-12-20

- `LICENSE` rewritten in plain English: shorter sentences, no annexes, same
  clause numbering (§1.1-1.10, §2, §3.1-3.7, §4.1-4.5, §5-7) so existing
  cross-references still hold. The openness test is now in §1.8 directly.
- `ADDENDUM.md` text rewritten to match.
- References to Annex A removed from `README.md`, `README.zh-CN.md`,
  `METADATA.md`, `FAQ.md`.
- `README.md`, `README.zh-CN.md` and `FAQ.md` rewritten in plain language:
  shorter sentences, no jargon, same section numbers.
- Rule 1.2 now lists the covered material by category (software, written
  material, data, benchmarks, model material, media, plus a bounded residual:
  anything else in the same repository, package or distribution that carries
  the license). No open-ended wildcard. A new FAQ entry says the same.
