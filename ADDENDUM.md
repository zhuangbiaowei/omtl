# OMTL-1.0 Addendum

A one-clause addendum for projects that must stay under an existing license
(MIT, Apache-2.0, BSD, MPL-2.0, CC BY 4.0, CC BY-SA 4.0) and cannot relicense.

Put this text in `ADDENDUM.md`, cite it from `LICENSE`, and add the line below to
`LICENSE` (or `README`):

> Additional condition: this work is licensed subject to the **OMTL-1.0 Addendum**
> in `ADDENDUM.md`, which prevails over any conflicting terms of the license above.

## Text of the addendum

```
OMTL-1.0 ADDENDUM (Openness Condition), Version 1.0
SPDX-License-Identifier: LicenseRef-OMTL-1.0

This addendum applies to the Work, supplementing the license under which the
Work is otherwise distributed (the "Base License"). Where this addendum
conflicts with the Base License, this addendum prevails. Capitalised terms have
the meanings given to them in the Open-Model Training License (OMTL-1.0).

1. Openness Condition. The Base License and any right granted under this
   addendum are granted on the condition that:

   (a) any Training Use of the Work (including by way of training, fine-tuning,
       distillation, evaluation, benchmarking, embeddings, retrieval indexes or
       synthetic-data generation) produces a Resulting Model that is an Open
       Model at the time of the act, measured by the Open Source AI Definition
       v1.0 and the Minimum Openness Test in Annex A of OMTL-1.0; and

   (b) every Resulting Model is released as an OMTL-Conformant Release, so that
       this condition binds its recipients and every downstream Model; and

   (c) the Work is identified by name and canonical location, and a copy of
       this addendum is included, with any Resulting Model's distribution.

   If clause 1 is not satisfied, there is no licence for that Training Use.

2. No circumvention. Clause 1 may not be evaded through an affiliate, service
   provider, hosted API, renamed model, or through the use of Outputs of a
   Model for Training Use.

3. Text and data mining reservation. All rights of text and data mining and
   computational analysis are reserved, including under Article 4(3) of
   Directive (EU) 2019/790 and section 29A of the UK CDPA 1988.

4. AI assistants. You may use a general-purpose AI assistant to read, explain
   or modify the Work for your own permitted purpose, provided its provider
   makes no Training Use of the Work.

5. Termination. A breach terminates the licence in the Work as to the breaching
   party. A first breach is curable within thirty (30) days of written notice
   by ceasing the use and deleting every Resulting Model, parameter set,
   embedding store, index and dataset built in breach. A deliberate breach is
   not curable.

6. The Base License otherwise continues to apply to the Work as between the
   parties, including for all uses other than Training Use.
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
