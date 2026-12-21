# Keys

[dev-root.pub](dev-root.pub) is the Ed25519 public key for this store, as 64 hex characters. Pass it to `oms-next store grant` and `oms-next store install` with `--pubkey`.

Never commit a private key. Anyone who has it can sign modules that users of this store will accept. [.gitignore](../.gitignore) excludes `*.secret`, `*.sec` and `*.key` in this directory and `*.pem` everywhere, but check `git status` before you commit.
