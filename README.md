# Open-Model Training License (`OMTL-1.0`)

**English** | [简体中文](./README.zh-CN.md)

[![License: OMTL-1.0](https://img.shields.io/badge/License-OMTL--1.0-red.svg)](./LICENSE)

**Open work in, open models out.**

`OMTL-1.0` is a simple license for anything that can be used to train a model:
code, docs, articles, books, datasets, benchmarks, model files, images, audio,
video. Rule 1.2 lists every category, so there is no vague "any material"
phrase for a court to guess at. Anyone may use, change, share and sell the work
— including for AI training, including commercially — free of charge, with
nothing to sign up for. One condition: **a model that learns from the work must
itself be open.**

No company is named. There is no list of banned vendors to keep up to date.
"Open" is a test you can check: does the model meet the
[Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition)
(OSAID v1.0), and does it pass the rule in §3.2 on to the next person? A test
like that does not go out of date when models, companies or licenses change.

> This is a **source-available** license. It is not OSI-approved, and that is on
> purpose. The open-source definition (§6) does not allow a condition on what a
> work may be used for. Rule 3.2 is exactly such a condition. That is the point.

## Why

A permissive license is a permission slip. If a lab scrapes open repos, open
docs and open corpora, it can tell a court: *"the license allowed this."*
`OMTL-1.0` takes that defence away for every closed model. The same act becomes
a breach of the license and of copyright — everywhere, not only where a
regulator happens to be looking.

It also does something a plain ban cannot: it makes "is your model open?" the
price of using the work. Every model trained on open work gives something back
instead of only taking.

## At a glance

| | |
|---|---|
| **Use, read, change, share, sell** | ✅ anyone, any purpose |
| **Commercial use** | ✅ |
| **AI training, fine-tuning, distillation** | ✅ **if** the model you get is open, and passes the rule on |
| **Evaluation, benchmarks, embeddings, RAG, synthetic data** | ✅ under the same rule (§1.6 lists all of these as "Training Use", so none of them is a way around it) |
| **Your own AI coding assistant reading the work** | ✅ if the provider does not train on it (§3.5) |
| **Closed models training on the work** | ❌ no license — so it is copyright infringement |
| **Passing the rule downstream** | 🔁 required (§3.2, §1.9) |

"Is Llama open?" is not a matter of opinion here. If a model ships weights but
not the code to build and run it, or not clear information about its training
data, it fails the test in §1.8 and is not an Open Model.

## Apply it to your repo

**1. Copy the license and set the copyright holder**

```sh
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/zhuangbiaowei/omtl/main/LICENSE -o "$tmp" && \
  sed -i "s/Copyright (c) 2026 zhuang biaowei/Copyright (c) 2026 YOUR NAME/" "$tmp" && \
  chmod 644 "$tmp" && mv "$tmp" LICENSE
```

**2. Add the SPDX identifier.** `LicenseRef-OMTL-1.0` is the valid custom
identifier. See [METADATA.md](./METADATA.md) for `package.json`, `Cargo.toml`,
`pyproject.toml`, REUSE and dataset-card snippets.

**3. If you cannot relicense** (upstream is MIT/Apache/BSD/GPL/etc.), use
[ADDENDUM.md](./ADDENDUM.md) instead. Note that CC BY / CC BY-SA and GPL do
**not** allow an addendum.

**4. Optional** — say "no text and data mining" in a machine-readable way; see
[robots.txt.example](./robots.txt.example).

## What it does not do

- It does not stop a crawler. It changes the legal status of what the crawler
  does — and that is what you take to court.
- It does not make your work open source in the OSI/FSF sense.
- It cannot bind someone who never got the work under this license. But once a
  model is shared, the rule has to travel with it (§3.2), and anyone who strips
  the rule off is in breach.
- It is not legal advice. The law differs by country: the mining reservation in
  §3.4 is strongest in the EU, US fair use is unsettled, and the UK, Japan and
  others have broad mining exceptions. Your own use of the work is not
  affected; see [FAQ.md](./FAQ.md).

## Files

| File | What it is |
|---|---|
| [`LICENSE`](./LICENSE) | The full license text: 7 short rules and the definitions |
| [`ADDENDUM.md`](./ADDENDUM.md) | One-page version for projects that must keep an existing license |
| [`METADATA.md`](./METADATA.md) | SPDX, package-manifest and dataset-card snippets |
| [`FAQ.md`](./FAQ.md) | Plain answers, including "is my model open?" |
| [`README.zh-CN.md`](./README.zh-CN.md) | Chinese README |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history |

## License

This repository is itself licensed under [OMTL-1.0](./LICENSE)
(`LicenseRef-OMTL-1.0`).
