# n8n Production Playbook

Practical patterns for running n8n in production — written from real operational experience hardening a multi-branch payment system.

Most n8n tutorials cover happy-path workflow building. This playbook covers what comes after: rotating secrets, handling silent failures, recovering from database corruption, encrypting backups, and verifying every change byte-by-byte before declaring victory.

If you're operating an n8n installation that handles real money, real customer data, or real operational consequences — this is for you.

---

## Published patterns

| Pattern | What it solves |
|---|---|
| [Snapshot-before-changes](patterns/01_snapshot_before_changes.md) | Recoverable workflow patches via DB snapshot + container restart |
| [Webhook verification and duplicate-safe processing](patterns/05_webhook_signature_verification.md) | Provider-specific signature validation, durable deduplication, reliable retries and reconciliation |


### Planned documentation

The following topics are on the documentation roadmap, not published guides yet:

- Nano-placeholder secrets pattern
- Encrypted offsite backups
- Error trigger workflow
- Payment audit log
- Daily reconciliation
- Read upstream before patching
- Credential rotation across caching layers
- Silent failure detection

---

## Why these patterns

These aren't theoretical. The playbook is informed by production lessons. Reference designs are not claims of a tested deployment:

- **Silent failure** taught by a real customer who paid for an order the kitchen never received
- **Credential rotation** taught by a service key that broke three caching layers after deletion
- **Trailing whitespace** taught by a two-hour debugging session that found one invisible character
- **Encrypted backups** taught by realising the cloud-storage credential and the backup credential were both in the same wallet
- **Database corruption recovery** taught by a SQLite database that corrupted mid-write during a routine update

The "playbook" is the set of habits I'd want any engineer inheriting one of my systems to follow. It's also the set of habits I wish I'd had before I needed them.

---

## How to use this repo

1. **Read the pattern that matches your current problem.** Start with a published pattern and review its prerequisites, examples and verification steps. New reference designs are labelled as such.
2. **Adapt, don't copy-paste.** Every example is sanitized and generic. You'll need to substitute your own workflow IDs, sheet IDs, and service-specific details.
3. **Verify after applying.** Each pattern includes a verification step. Don't skip them. The whole point of the playbook is that "I think I applied it" isn't the same as "I verified it worked."

---

## What this repo is NOT

- **Not a tutorial.** If you're learning n8n from scratch, start with the official docs. This assumes you already build workflows and now need to run them in production.
- **Not the code for any specific client system.** Everything here is sanitized patterns. The original system that taught me these lessons stays private out of respect for the business it serves.
- **Not a finished product.** Production engineering is iterative. New incidents teach new patterns. I'll add them as I learn them.

---

## Contributing

If you're running n8n in production and have a pattern that's saved you from a real incident, open a PR or an issue with the story. I'm interested in the kind of patterns that come from real operational pain, not from theory.

---

## About

I'm Olawale Emmanuel Olaonipekun, the engineer behind Laoni, based in Nigeria. I build and operate production workflow systems — most of them powered by n8n.

[Laoni — professional portfolio](https://laoni.ng/) · [LinkedIn](https://www.linkedin.com/in/olawale-olaonipekun-0505303b4) · [Email](mailto:olawaleemmanuel100@gmail.com)

For a business-facing explanation of choosing and verifying automation projects, see [What should a small business automate first?](https://laoni.ng/insights/what-to-automate-first). For AI-assisted workflows, see [What makes an AI agent reliable enough for a business?](https://laoni.ng/insights/reliable-ai-agents-for-business).

---

*MIT licensed. Use freely. If a pattern saves you from a bad day, that's the only thanks I need.*
