# Public witness repository security policy

This repository has **no secrets** and is never the authoritative identity system.

- Never accept a checkpoint from client-provided Owner ID, epoch, roles, or permission strings alone.
- Two valid signatures do not prove freshness if both histories and all high-water anchors can be rolled back together.
- Inspect actual GitHub branch rules and commit ancestry from the GitHub API; do not rely on a self-reported JSON flag.
- Require fresh Cloudflare nonce/challenge signed by an independently held key.
- The production Owner gate remains deny-only until rollback protection is separately proven.
- Any force push, deletion, unknown ACK, missing proof, token compromise, or disagreement must block rather than reset history.
- Never include real identifiers, client emails, telephone numbers, unkeyed hashes of personal data, credentials or private repository content.
