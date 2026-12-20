# FAQ

## Is this open source?

No — it is **source-available**. The Open Source Definition (§6, *No
Discrimination Against Fields of Endeavor*) forbids conditions on how a work may
be used, and §3.2 is such a condition. That is deliberate: the condition is the
entire contribution. The broad freedoms are real (use, modify, redistribute,
sell, train), and the single restriction is narrow and self-updating.

## Why not just ban all AI training, like the MIT Non-AI License?

Banning everything is easier to state but harder to defend and it punishes
everyone who is trying to build open models. `OMTL-1.0` says: **use it, but the
model you build has to be open.** That is a copyleft condition on a field of
endeavour, not a blanket prohibition — and it rewards the behaviour you want
instead of merely forbidding the behaviour you don't.

## Why not name a specific company?

Names go stale; subsidiaries, contractors and hosted APIs route around them;
and naming a party is exactly what OSD §5 (no discrimination against persons or
groups) prohibits. A property test — is the model open? — is durable, applies
equally to every lab, and cannot be gamed by re-branding.

## Is my model an Open Model?

It is, if it satisfies both of these:

1. **Rule 1.8, Open Model** — you can use, study, change and share it for any
   purpose, and you make available the code to build and run it, the weights,
   and clear information about the training data, under terms that do not
   restrict those freedoms for any person or any kind of use;
2. **Rule 3.2** — no terms of service, acceptable-use policy or technical
   block that restricts any of the above freedoms for any person or use, and
   the condition is passed on to whoever receives the model.

Weights alone are not enough. Weights plus an acceptable-use policy that bans
some categories of use are not enough. A hosted API is not an Open Model.

## Do I have to publish my own corpus if I train on yours?

No. You must publish the *information* about your training data required by
OSAID (provenance, scope, characteristics, consent) — not the data itself — and
you must identify this work and include a copy of the license with your model.

## What about evaluation and benchmarks?

Evaluation, benchmarking, scoring and probing count as "Training Use" (§1.6(d)),
because a benchmark score is a capability transfer. If you want a closed model
evaluated against the work, the Licensor must grant that separately in writing.
Benchmarks published under `OMTL-1.0` are usable by open models, and by closed
models only if they become OMTL-Conformant Releases.

## Can I use a coding assistant on OMTL code?

Yes (§3.5) — read, explain, modify, even let it build temporary embeddings —
provided the provider does not train on the work. If it does, the provider is in
breach, not you.

## What if someone ignores the license?

Their license terminates automatically (§4.1) and their use becomes copyright
infringement. A first breach is curable within 30 days by stopping and deleting
every resulting model, weight set, index and dataset; a deliberate breach is not
curable. Section 3.4 also reserves text-and-data-mining rights, which under
Article 4(3) of the EU DSM Directive is the clearest statutory hook in the EU.

## What if my upstream code is MIT or Apache-2.0?

MIT/BSD: use `ADDENDUM.md`. Apache-2.0: the addendum works for *your own*
contributions; you cannot add restrictions to Apache-2.0 code you received.
CC BY / CC BY-SA and GPL: an addendum is not permitted — use the standalone
`LICENSE` only for material you own outright.

## Can I relicense my own work later?

Yes. You keep your copyright. The version applied to a given release stays
available to everyone who received it, and this license includes no "or later
version" right, so you stay in control of future versions.

## Who enforces it, and how?

The copyright holder, by direct notice (§4.2) and then by a claim for breach of
condition plus infringement. §3.1(d) and §3.2(c)-(d) exist so that a model card
carrying the required notice makes breach visible and provable. Canary strings
or watermarks can support proof of use — do not poison data, which creates
liability of your own.

## Is this legal advice?

No. Enforceability differs by jurisdiction. Get counsel if you are relying on it
commercially.
