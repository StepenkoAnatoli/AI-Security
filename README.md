# AI-Security

Owner-approved A+E security slice (2026-12-30): deterministic policy mediator + security gate cases. Draft/read-only default; writes denied without single-use expiring approval bound to exact call and business.

Prompt injection is **not reliably preventable** (OWASP LLM01:2026); defence is architectural — authorization outside the model. Excessive agency (LLM03:2026) is limited by allowlist, least privilege, amount/action limits, per-business isolation, graduated approval.

Run: `python3 -m unittest discover -s tests -v` (40 gate cases + replay/null baseline).
Licence: Apache-2.0. Stdlib only, no dependencies. Sellable filter: commercial-use licence only, provenance recorded, no copyleft/NC/restricted material, no other-model output as training data.
Later: B security checklists; C screening measured only, never guaranteed; D vulnerability finding refused.
