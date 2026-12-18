<!-- SPDX-License-Identifier: LicenseRef-BettyFay-Proprietary-1.0 -->

# BettyFay Proprietary License

**Official license repository for the BettyFay.ai project.**  
Maintained by **HIGH ZONE Studio** · Author: **30Bit**

---

## Current License

**BettyFay Proprietary License v1.0**  
→ [`LICENSE`](./LICENSE)

| Field | Value |
|---|---|
| **SPDX identifier** | `LicenseRef-BettyFay-Proprietary-1.0` |
| **Version** | 1.0 |
| **Scope** | Model identity, packaging (`.hzbm`), branding, `bettyfay-server`, GUI |
| **Applies to** | `BettyLLM 1.0` (current release) |
| **Underlying weights** | Apache-2.0 — *not* covered by this license |

---

## Scope — What This License Covers

### ✅ Protected by this license (proprietary)
- The **BettyFay** application and its GUI.
- The **`.hzbm`** packaging format and trailer specification.
- The **`bettyfay-server`** distribution (as a whole).
- **Metadata** and **branding** (BettyLLM, BettyFay, bt-eye, hzbm).
- The model's **identity** and **system prompt** as distributed.

### ⚠️ Not covered — remains Apache-2.0
- The **numerical weights** inside `.hzbm` files, derived from:
  - Qwen3.5-4B *(Apache-2.0)*
  - Qwen3.5-4B-Uncensored-HauhauCS-Aggressive *(Apache-2.0)*

Anyone may extract raw weights and use them under Apache-2.0.
See [`LICENSE`](./LICENSE) §4 for details.

---

## Planned Licenses

| Version | Status | Scope |
|---|---|---|
| **v1.0** | ✅ Active | Identity + packaging only (weights under Apache-2.0) |
| **v2.0** | 🔜 Planned | Full proprietary (original weights included) |

---

## Attribution

This license preserves required attributions:

- **llama.cpp** — MIT License — © 2023-2026 The ggml authors
- **Qwen3.5** — Apache License 2.0 — © The Qwen team, Alibaba Cloud
- **HauhauCS fine-tune** — Apache License 2.0 — © HauhauCS contributors

---

## Contact

**HIGH ZONE Studio** — owner and publisher of this license.  
Author: **30Bit**

For licensing inquiries, please open an issue in this repository.

---

*This repository contains license text only. Source code and model files are
distributed separately. The presence of this license on GitHub serves as a
public, timestamped record of the terms under which BettyFay is offered.*
