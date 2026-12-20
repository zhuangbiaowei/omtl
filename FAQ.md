# FAQ

## Is this open source?

No. It is "source available". The license has one condition on how you may use
the work (rule 3.2), and the official open-source definition (§6) does not
allow conditions like that. We did that on purpose — the condition is the whole
point. Everything else is as free as MIT: use it, change it, share it, sell it,
train on it.

## Why not ban all AI training, like the MIT Non-AI License?

Banning everything is easy to say but hard to defend, and it punishes the
people building open models too. OMTL-1.0 says: **use it, but the model you
build has to be open.** That rewards the behaviour we want instead of only
forbidding what we don't.

## What can I put under this license?

Anything that can be used to train a model. Rule 1.2 lists the categories:
software (source code, object code, scripts, build files, configurations);
written material (documentation, articles, books, papers, notes, prompts,
translations, annotations); data (datasets, corpora, databases, collections,
labels, metadata, training or evaluation data); benchmarks (test sets, tasks,
scoring scripts, results); model material (weights, parameters, checkpoints,
adapters, tokenizers, model cards); media (images, audio, video, 3D assets);
and anything else in the same repository, package or distribution that carries
the license. A part of the work is covered as well as the whole.

The list is written out on purpose. A court reads a list, not a phrase like
"anything that could be used for training".

## Why not name a specific company?

Because names go out of date, and a company can get around a name through a
subsidiary, a contractor or a hosted API. Naming a party is also the one thing
an open-source license is not allowed to do (OSD §5). Asking "is this model
open?" works for every lab, and no rebranding gets around it.

## Is my model an Open Model?

Yes, if it meets both of these:

1. **Rule 1.8** — anyone can use it, study it, change it and share it for any
   purpose; you give them the code to build and run it, the weights, and clear
   information about the training data; and the terms do not take any of that
   away for any person or any kind of use.
2. **Rule 3.2** — no terms of service, policy or technical block that takes
   those freedoms away, and the same rule goes with the model to whoever gets
   it from you.

Weights alone are not enough. Weights plus a policy that bans some uses are not
enough. A hosted API is not an Open Model.

## Do I have to publish my own corpus if I train on yours?

No. You publish *information* about your training data — where it came from,
its scope, its character, how consent was obtained — not the data itself. And
you name this work and include a copy of the license with your model.

## What about evaluation and benchmarks?

Evaluation, benchmarking, scoring and probing count as Training Use (§1.6(d)),
because a benchmark score is a transfer of capability. If you want a closed
model tested against the work, ask the copyright holder in writing. A benchmark
released under OMTL-1.0 may be used by open models; a closed model may use it
only if the model is released as an OMTL-Conformant Release.

## Can I use a coding assistant on OMTL code?

Yes (§3.5): read, explain, change, even temporary embeddings. The one condition
is that the tool's provider does not train on the work. If it does, the
provider is in breach, not you.

## What if someone ignores the license?

Their license ends at once (§4.1), and using the work without a license is
copyright infringement. A first breach can be fixed within 30 days by stopping
and deleting every model, weight set, index and dataset made from the work. A
deliberate breach cannot be fixed. Rule 3.4 also reserves text and data mining
rights — in the EU, Article 4(3) of the DSM Directive is the clearest legal
hook.

## What if my upstream code is MIT or Apache-2.0?

MIT or BSD: use `ADDENDUM.md`. Apache-2.0: the addendum works for *your own*
contributions; you cannot add restrictions to Apache-2.0 code you received.
CC BY / CC BY-SA and GPL do not allow an addendum at all — use the standalone
`LICENSE`, and only for material you own.

## Can I relicense my own work later?

Yes. You keep your copyright. A copy already given to someone stays under the
version they got. This license has no "or later version" clause, so future
versions are yours to decide.

## Who enforces it, and how?

The copyright holder. First a written notice (§4.2), then a claim for breach of
condition and copyright infringement. Rules 3.1(d) and 3.2(c)-(d) exist so that
the notice on a model card makes the breach visible and provable. Canary
strings or watermarks can help prove use. Do not poison data — that creates
liability for you.

## Is this legal advice?

No. It works differently in different countries. Talk to a lawyer if you are
relying on it for business.
