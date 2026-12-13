# Deferred project work

These are future project decisions, preserved independently of the original
chat or task database. Live ownership, blockers and actual operational authority
remain separate. Recording an item does not authorize implementation or cleanup.

## Capture history and retention

Historical task: `bead-wd-778i`. Agent-estimated necessity: **5/10** (2026-12-13
CET). The user explicitly requested transferring deferred TODO work, including
this optional decision, into the owning repository.

Goal: decide whether and how to retain multiple encrypted captures of one host.
The owner has selected no retention count, version/naming scheme, history limit
or automatic cleanup. The current scanner creates fresh captures atomically
without replacing an existing file; keep that behavior until a policy is chosen.
This decision is separate from the desired/scanned Markdown comparison feature.

Acceptance for the future decision:

- Document the selected capture identity/naming, retention/history limits and
  whether cleanup remains manual or needs a separately approved implementation.
- Preserve whole-file Vault encryption of actual host data, the external Vault
  credential source, existing defaults and prior captures. Keep host identities,
  keys, hashes and connection data out of public plaintext documentation.
- If a later implementation permits replacement or deletion, first define exact
  selection/preservation rules and meaningful repeatable checks. No overwrite,
  deletion, capture run or host operation is authorized by this transfer.
