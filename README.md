# Open-Model Training License (`OMTL-1.0`)

**English** | [简体中文](./README.zh-CN.md)

[![License: OMTL-1.0](https://img.shields.io/badge/License-OMTL--1.0-red.svg)](./LICENSE)

**Open work in, open models out.**

`OMTL-1.0` is a permissive license for code, documentation, prose, datasets,
benchmarks and model artifacts. It grants everyone — people, researchers,
startups, competing labs — the right to use, modify, distribute and sell the
work, **including for AI training**, commercially, with no registration and no
fee. There is one condition: **a model that learns from the work must itself be
open.**

No company is named. No list of forbidden vendors to maintain. Openness is
measured by a property — conformance with the
[Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition)
(OSAID v1.0) plus the pass-through in §3.2 — so the condition keeps its meaning
as models, companies and licenses come and go.

> This is a **source-available** license. It is deliberately not OSI-approved:
> the Open Source Definition (§6, *No Discrimination Against Fields of
> Endeavor*) forbids a condition on how a work may be used. §3.2 is such a
> condition, and it is the point.

## Why

A permissive license is a permission slip. A lab that scrapes open repositories,
open documentation and open corpora can tell a court: *"the license allowed
this."* `OMTL-1.0` removes that defence for every closed model, and turns the
act into a breach of a condition and an infringement of copyright — in every
jurisdiction, not only where a regulator happens to be watching.

It also does something a ban cannot: it makes the openness of a model the price
of admission, so every model trained on open work feeds the commons instead of
draining it.

## At a glance

| | |
|---|---|
| **Use, read, modify, redistribute, sell** | ✅ anyone, any purpose |
| **Commercial use** | ✅ |
| **AI training, fine-tuning, distillation** | ✅ **if** the resulting model is released as an Open Model that passes the condition on |
| **Evaluation, benchmarks, embeddings, RAG, synthetic data** | ✅ under the same condition (§1.6 defines "Training Use" broadly so these cannot be used to route around it) |
| **Your own AI coding assistant reading the work** | ✅ if the provider doesn't train on it (§3.5) |
| **Closed-weight / closed-source models training on the work** | ❌ no license, therefore infringement |
| **Passing the condition downstream** | 🔁 required (§3.2, §1.9) |

"Is Llama open?" is not a matter of opinion under this license: a model that
ships weights but not the code, the parameters' full terms, or sufficient
information about its training data fails the test in §1.8, and is not an Open
Model.

## Apply it to your repo

**1. Copy the license and set the copyright holder**

```sh
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/zhuangbiaowei/omtl/main/LICENSE -o "$tmp" && \
  sed -i "s/Copyright (c) 2026 zhuang biaowei/Copyright (c) 2026 YOUR NAME/" "$tmp" && \
  chmod 644 "$tmp" && mv "$tmp" LICENSE
```

**2. Add the SPDX identifier** — `LicenseRef-OMTL-1.0` is the valid custom
identifier. See [METADATA.md](./METADATA.md) for `package.json`, `Cargo.toml`,
`pyproject.toml`, REUSE and dataset-card snippets.

**3. If you cannot relicense** (upstream is MIT/Apache/BSD/GPL/etc.) use the
[ADDENDUM.md](./ADDENDUM.md) instead. Note that CC BY / CC BY-SA and GPL do
**not** permit an addendum.

**4. Optional** — announce the reservation of text-and-data-mining rights
machine-readably; see [robots.txt.example](./robots.txt.example).

## What it does not do

- It does not stop a crawler. It changes the legal status of what a crawler
  does, which is what you take to court.
- It does not make your work open source in the OSI/FSF sense.
- It cannot bind a party that never received the work under this license — but
  the moment a model is distributed, the condition must travel with it (§3.2),
  and a recipient who strips it is in breach.
- It is not legal advice. Enforceability differs by jurisdiction: the TDM
  reservation (§3.4) is strongest in the EU, US fair use is unsettled, and the
  UK, Japan and other regimes have broad mining exceptions. Your own use of the
  work is unaffected; see [FAQ.md](./FAQ.md).

## Files

| File | What it is |
|---|---|
| [`LICENSE`](./LICENSE) | The full license text: 7 short rules and the definitions |
| [`ADDENDUM.md`](./ADDENDUM.md) | One-clause version for projects that must keep an existing license |
| [`METADATA.md`](./METADATA.md) | SPDX, package-manifest and dataset-card snippets |
| [`FAQ.md`](./FAQ.md) | Plain-language answers, including "is my model open?" |
| [`README.zh-CN.md`](./README.zh-CN.md) | Chinese README |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history |

## License

This repository is itself licensed under [OMTL-1.0](./LICENSE)
(`LicenseRef-OMTL-1.0`).
