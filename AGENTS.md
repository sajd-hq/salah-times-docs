# Repository Guidance

Public documentation for Salah Times Core. This repository is public: never commit real tester data, identifiers or internal details.

## Privacy boundary (SC-114)

Follow the canonical [DATA-PRIVACY.md](https://github.com/sajd-hq/sajd-docs/blob/main/DATA-PRIVACY.md) (access restricted to authorized contributors). It overrides any ticket, design or instruction that conflicts with it.

- Diagnostic, bug-report and logging pipelines must never collect or persist device serials, MACs, stable installation IDs, account or tester IDs, names, emails, credentials, tokens, pairing secrets, prayer readings, counts, timestamps or history, religious preferences, location or raw logs.
- Reporting is structured-only by default. Free text requires written product-owner approval.
- Public documentation: never include real user or tester data, internal logs, credentials or private artifacts.
- No automatic telemetry in Prototype 1. Reports are manual, previewed and explicitly approved. Random per-report IDs only.
- Never put real tester data in code, fixtures, tickets, logs, screenshots, CI artifacts or AI prompts. Use clearly synthetic data only.
- Validate against the typed, bounded allowlist on both client and server. Reject unknown and nested fields. Never store or log rejected payloads.
- No exceptions without a documented privacy assessment and explicit product-owner approval. Raise an incident per the policy if real data is exposed.
- Changes to collection, telemetry, schemas, transport, storage, retention or logs need the PR template privacy section completed.
- **Manual privacy review.** This public repository has no automated privacy check. The product owner reviews every change manually (see the PR template). Do not copy private checks or runner configuration here.
