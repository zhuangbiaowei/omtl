# Metadata snippets

The valid custom SPDX identifier is **`LicenseRef-OMTL-1.0`**. Do not put bare
`OMTL-1.0` in fields that validate SPDX expressions — it is not a registered
SPDX license ID.

## package.json (npm / Node)

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

## Cargo.toml (Rust)

```toml
license-file = "LICENSE"
```

Remove any `license = "..."` key: Cargo treats `license` and `license-file` as
mutually exclusive.

## pyproject.toml (Python, PEP 639)

```toml
license = "LicenseRef-OMTL-1.0"
license-files = ["LICENSE"]
```

## REUSE / per-file headers

```
SPDX-FileCopyrightText: 2026 Your Name
SPDX-License-Identifier: LicenseRef-OMTL-1.0
```

## Dataset card (Hugging Face `README.md` front matter)

```yaml
---
license: other
license_name: OMTL-1.0
license_link: https://github.com/zhuangbiaowei/omtl/blob/main/LICENSE
extra_gated_prompt: >-
  This dataset is licensed under OMTL-1.0. Models trained on it must be released
  as OMTL-Conformant Releases (open weights, code, data information, and
  pass-through of the condition).
---
```

## Benchmark / evaluation metadata

```yaml
license: LicenseRef-OMTL-1.0
training_use:
  allowed: true
  condition: resulting Model must be an Open Model (OSAID v1.0 + Annex A) and
    an OMTL-Conformant Release
tdm_reservation: true
```

## Package managers with no custom-license field

- **Go**: no license field; the `LICENSE` file in the module root governs.
- **RubyGems**: `spec.license = "OMTL-1.0"` is accepted as a free-form string.
- **GitHub**: the license is detected as `Other` / custom; that is expected.

## Mixing with other licenses

If a repository contains files under different licenses, put the OMTL-1.0 text
in `LICENSE` and record exceptions in `LICENSES/` (REUSE layout) or in a
`NOTICE` file. Do not strip upstream MIT / Apache-2.0 / BSD / GPL notices.
