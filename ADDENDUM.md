# OMTL-1.0 Addendum

A one-clause addendum for projects that must keep an existing license
(MIT, Apache-2.0, BSD) and cannot relicense.

Put the text below in `ADDENDUM.md`, and add this line to `LICENSE` (or the
README):

> Additional condition: this work is licensed subject to the **OMTL-1.0 Addendum**
> in `ADDENDUM.md`, which prevails over any conflicting terms of the license above.

## Text of the addendum

```
OMTL-1.0 ADDENDUM (Openness Condition), Version 1.0
SPDX-License-Identifier: LicenseRef-OMTL-1.0

This addendum adds one rule to the license this work already has (the "Base
License"). It can be attached to any material that can be used to train a
model: source code, documentation, books, papers, datasets, benchmarks, model
files, images, audio, video. Where the two disagree, this addendum wins. Words
have the meaning given in the Open-Model Training License (OMTL-1.0); the
material covered ("the work") is listed in rule 1.2 of OMTL-1.0; "Open Model"
is the test in rule 1.8 of OMTL-1.0.

1. The rule. You may use the work for any purpose, including Training Use, as
   long as every Resulting Model:
   (a) is an Open Model, and
   (b) is released so that this rule also binds the people who get it from
       you and every Model built from it, and
   (c) comes with the work's name and where to find it, and a copy of this
       addendum.

   If you do not do this, you have no license for that Training Use.

2. No dodging. Do not do through another company, a service, a renamed Model,
   or a Model's output, what clause 1 forbids.

3. Text and data mining. All rights to mine the work for text and data are
   reserved, including under Article 4(3) of EU Directive 2019/790 and
   section 29A of the UK Copyright, Designs and Patents Act 1988.

4. Your own AI assistant. You may use a general-purpose AI assistant to read,
   explain or change the work for your own allowed purpose, as long as its
   provider does not make Training Use of the work.

5. If someone breaks the rules. The license ends at once. A first breach can
   be fixed within thirty (30) days of written notice by stopping, deleting
   every Resulting Model, weight set, embedding store, index and dataset made
   from the work, and saying so in writing. A deliberate breach cannot be
   fixed.

6. Everything else. The Base License still applies to the work, including for
   every use that is not Training Use.
```

## Which Base License works

| Base License | Compatible? | Note |
|---|---|---|
| MIT / BSD-2 / BSD-3 / ISC | Yes | Most common case. |
| Apache-2.0 | Yes | Apache §4 permits additions, but you may not add further restrictions to **A**pache-licensed **A**pache code you received — only to your own contributions. |
| MPL-2.0 | Partly | MPL is file-level copyleft; add the addendum only where you hold copyright. |
| CC BY 4.0 / CC BY-SA 4.0 | **No** | CC licenses prohibit additional restrictions (§2(a)(5)(C)). Use OMTL-1.0 as a standalone license derived from CC BY 4.0 instead — it includes the same attribution grant. |
| GPL-2.0 / GPL-3.0 | **No** | GPL forbids further restrictions on recipients (§7 / §10). Do not attempt. |

For CC-licensed content, use the standalone `LICENSE` in this repository rather
than an addendum.
