# Dev Store Signing Keys (`keys/`)

- **Public key files (`*.pub`)** may be stored here for operator reference (64 lowercase
  hex characters encoding the 32-byte Ed25519 verifying key).
- **Private signing keys (`*.secret`, `*.key`, `*.sec`)** are git-ignored by `.gitignore`
  and **MUST NEVER** be committed to version control.
- To bootstrap trust in `oms-store`, operators independently configure
  `TrustedStoreRoot { trust_root_id, public_key_hex, root_path }` in their local host
  configuration outside any project repository.
