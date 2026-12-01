# BMIT Public Witness Ledger

This **public repository** is reserved exclusively for non-sensitive, cryptographically opaque checkpoint evidence supporting an independent rollback-detection design.

**Status: SETUP ONLY — no trusted checkpoint, signing key, production Owner authorization, or genesis record has been issued.**

## What belongs here
- A monotonically increasing checkpoint sequence and version.
- Randomized, non-reversible, SHA-256-sized commitments; a public commitment must never be a plain hash of an email, phone number, user ID, password, or other guessable identifier.
- A previous-checkpoint digest, detached signatures from separately controlled keys, and a Git commit identifier.
- Minimal proof metadata necessary to compare a separately deployed Cloudflare root. Neither the root nor its private signing key belongs in this repository.

## What is forbidden
No personal data, source code from private projects, production configuration, database dumps, tokens, private keys, recovery codes, OTPs, passwords, certificates, raw customer records, or internal infrastructure details. **Nothing copied from Website OS or Core IAM.**

## Trust limitations
GitHub Git history and branch protection are useful controls, **not an immutable ledger against a GitHub administrator who can change those controls**. To claim independent third-witness assurance, verify branch rules, signed and chained records, separate key custody, current Cloudflare challenge, and a separately anchored high-water mark. An unavailable or inconsistent observer means HOLD.

This repository publishes no Owner permissions. It must never be used as an alternative Owner login path or as a bypass of the existing fail-closed production witness.

## Current release status
- Public evidence repository: **establishment only**
- Live Cloudflare rollback root: **not established**
- Independent GitHub key/custodian: **not established**
- Validated append-only protections: **not established**
- Real signed genesis and monotonic checkpoints: **none**
- Owner production authorization: **HOLD**
