# `oms-store-dev` — Local Signed Development Module Store (RFC-0001 v5 §5 / Phases 1–3)

`oms-store-dev` is the local, independently bootstrapped, Ed25519-signed development
module store for **OMS v2 (`oms-next`)**. It lets `oms-engine` authenticate, extract,
zero-capability confined-handshake verify, and activate independently built
`ConfinedNative` (`native_rpc_stdio`) tool modules without rebuilding the engine.

- **Trust Root ID**: `oms-store-dev`
- **Dev Ed25519 Public Key (`keys/dev-root.pub`)**:
  `82c80125402b9f0b49e6a6e56f06e512b804e00af49159aa41f97e81d66ada9f`
- **Publisher ID**: `oms-dev`
- **Target Triple**: `x86_64-unknown-linux-gnu`

---

## Directory Layout

```text
oms-store-dev/
├── README.md            # Store layout, signed package catalog, key hygiene, and CLI/API workflows
├── .gitignore           # Blocks committing private signing keys (`keys/*.secret`, `*.key`, `*.sec`, `*.pem`)
├── keys/                # Ed25519 dev public key(s) & key management instructions
│   ├── README.md
│   └── dev-root.pub
├── artifacts/           # Immutable `.tar.gz` module bundles (SHA-256 addressed in index)
│   ├── README.md
│   └── oms/tool-{board,browser,dap,desktop,files,lsp,re-disasm,shell,ssh}/0.1.0/...
├── store-index.json     # Canonical v1 signed target index (9 ConfinedNative packages)
└── store-index.sig      # Detached 128-char hex Ed25519 signature over `store-index.json`
```

---

## Published Signed Packages (`store-index.json`)

All **9** signed packages below use `trust_class = "confined_native"`,
`transport = "native_rpc_stdio"`, `version = "0.1.0"`, and `target_triple = "x86_64-unknown-linux-gnu"`,
and have passed real Ed25519 index verification, pre-extraction SHA-256 verification,
`openat2` confined archive extraction, zero-capability Linux `Landlock` + `seccomp-BPF`
Protobuf RPC (`Hello` + `tool.list`) handshake verification, and `oms store verify`.

| # | Module ID | Phase | Entrypoint & Discovered Tools | Artifact SHA-256 (`artifact_digest`) | Manifest SHA-256 (`manifest_sha256`) | Requested Capabilities |
|---|-----------|-------|-------------------------------|--------------------------------------|--------------------------------------|------------------------|
| 1 | `oms/tool-files` | Phase 1 | `bin/oms-tool-files`<br>Tools: `list_dir`, `read_file` | `01c2e05a7de94a05dd5f1ce75dc29489fb7704140e04dcd5ce6a5e28d90b4edd` | `795d1fe7170431ae5bf5ca16b284f85da3ecf9bb6723ef7b519cf749581fd2f6` | `fs_read(root="workspace-root", max_read_bytes=524288, list_dir=true, subdirs=true)` |
| 2 | `oms/tool-shell` | Phase 2 | `bin/oms-tool-shell`<br>Tools: `shell` | `869381e1fcbd538fe47e80fd25ca6c7233938b5cac4d092874e3f3a89268f847` | `3d06712d6509305e55fc3d50b0d3293c6f00533e6c6fdd6d217abb3078f6244b` | `process_spawn(["posix-shell"], net=false)`, `fs_read(root="workspace-root", list_dir=true, subdirs=true)`, `fs_write(root="workspace-root", max_write_bytes=16777216)` |
| 3 | `oms/tool-lsp` | Phase 3 | `bin/oms-tool-lsp`<br>Tools: `lsp` | `4f2b1a60613d448fa3fafb3bdb30b876b256ddc03d8f58eb492cfaf272764678` | `9b287311d26835e666df323ac067621daa3ae4980c0934396bfd63b262c28fb2` | `process_spawn(["lsp-server"], net=false)`, `fs_read(root="workspace-root", list_dir=true, subdirs=true)`, `delegate(max_depth=1, [fs_read("workspace-root")])` |
| 4 | `oms/tool-dap` | Phase 3 | `bin/oms-tool-dap`<br>Tools: `debug` | `058520cdc1273e37e7c6127f903cd6918d1323c97942e75432f990b58429d511` | `5bc1ac3b93d6d239f3012a6c8a64a4caf8b24b8fe1d82608a4e6cec4625290ba` | `process_spawn(["dap-adapter", "debug-control"], net=false)`, `fs_read(root="workspace-root", list_dir=true, subdirs=true)`, `delegate(max_depth=1, [fs_read("workspace-root"), process_spawn(["dap-adapter"], net=false)])` |
| 5 | `oms/tool-re-disasm` | Phase 3 | `bin/oms-tool-re-disasm`<br>Tools: `disasm` | `16a28750252f56274cd935fd86e0b3f73ca24ccbd1ad0c13d5e8179426ed1a96` | `293b2de601f3ccefce0dfff8282fc2b6fbb2b03203ee7e0ace28bf1b6cc0058c` | `fs_read(root="workspace-root", list_dir=true, subdirs=true)`, `fs_write(root="workspace-root", max_write_bytes=67108864)` |
| 6 | `oms/tool-ssh` | Phase 3 | `bin/oms-tool-ssh`<br>Tools: `ssh` | `921652b7aa3324fc4f5cd932c657d7a9680206a4dea441966d9f4b43abf48479` | `71b43dc8f7c6b17d9fa39d222a000cb9d9dc40cf8c1d6d0d8f4d3a72cde4cde4` | `process_spawn(["openssh-client"], net=true)`, `network_connect(origin="tcp://ssh-target:22", protocol="tcp", redirect="deny_all")` |
| 7 | `oms/tool-browser` | Phase 3 | `bin/oms-tool-browser`<br>Tools: `browser`, `browser_evaluate` | `7ffc57526024235aed0676726964557bf3ebefbb6ab4682444996a2817e17bbc` | `a8978b6f68c14b88085c626842481af89a00db73674eb75ad91e8501c00df76c` | `network_connect(origin="http://127.0.0.1:9222", protocol="tcp", redirect="same_origin_only")`, `process_spawn(["browser-eval"], net=true)` |
| 8 | `oms/tool-desktop` | Phase 3 | `bin/oms-tool-desktop`<br>Tools: `desktop`, `desktop_act`, `desktop_observe` | `d39eb081fdb18c6d4b897d2b84f1a719734143c965aeff0bfce225c25741116d` | `a2b5d20e4368de66999361a5dddb96252f481bfa11812894b31d0be5249dcf32` | `process_spawn(["desktop-observe", "desktop-act"], net=false)` |
| 9 | `oms/tool-board` | Phase 3 | `bin/oms-tool-board`<br>Tools: `beads`, `board` | `7d2e778a765dc81ba04c57712daec42e2f01bb7105017ef75454801cd5d84956` | `5e0df43b8415e494b56b770a4e14c17d7c8f3ea2f64213564c4d040285d170fb` | `fs_read(root="workspace-root", list_dir=true, subdirs=true)`, `fs_write(root="workspace-root", max_write_bytes=16777216)` |

---

## Security Invariants (RFC-0001 v5 §5.1–§5.3, `R18`, `R21`, `R22`)

1. **Independently Bootstrapped Trust Root**:
   - The store's Ed25519 public key (`64` lowercase hex chars) and `store_trust_root_id`
     (`"oms-store-dev"`) are configured exclusively in the operator's locally trusted
     host configuration — **never** loaded from an untrusted project's `oms.toml` or
     `oms.lock`.
2. **Detached Signature Over Canonical Index Bytes**:
   - `store-index.sig` contains the 128-char lowercase hex Ed25519 signature over the
     exact canonical bytes of `store-index.json`. Modifying even 1 byte of
     `store-index.json` fails signature verification (`StoreError::InvalidSignature`).
3. **Pre-Extraction SHA-256 Digest Verification**:
   - Every `SignedTargetEntry` binds `(store_trust_root_id, publisher_id, module_id,
     version, target_triple, transport, trust_class, artifact_digest, archive_rel_path,
     entrypoint_rel_path, manifest_sha256, requested_capabilities)`.
   - `oms-store` verifies `SHA-256(archive_bytes) == artifact_digest` **before**
     extracting into confined staging (`oms-platform-fs-safe::extract_tar_gz_confined`).
4. **Confined Zero-Capability Handshake (`R18`, `R22`)**:
   - Before publishing an immutable read-only generation (`generations/<digest>/`),
     `oms-store` spawns the staged binary under fail-closed OS confinement
     (`oms-confinement`: Landlock + seccomp-BPF + `NO_NEW_PRIVS` + zero FS paths +
     `allow_network = false` + `allow_subprocess = false`) with a deny-all `HostCapProxy`
     and verifies the Protobuf `Hello` + `tool.list` handshake.
5. **Context-Bound Host Grant Store (`R21`, `B5`)**:
   - `oms.lock` is strictly resolution-only and **never** confers permissions.
   - Activation requires an explicit local grant in `grants.sqlite` (SQLite WAL stored
     strictly outside project repositories) matching the exact cryptographic
     `ModuleIdentity`, `ExecutionContextScope`, and `PolicyEpoch`.

---

## CLI Packaging, Granting, Installation & Verification Workflow

```bash
PUBKEY="$(tr -d '[:space:]' < /home/oms/oms-next/oms-store-dev/keys/dev-root.pub)"

# 1. Publish or update a module package in oms-store-dev (preserves existing verified targets):
oms store publish-dev \
  --store-dir /home/oms/oms-next/oms-store-dev \
  --key-file /home/oms/oms-next/oms-store-dev/keys/dev-root.secret \
  --trust-root oms-store-dev \
  --manifest /home/oms/oms-next/oms-tool-lsp/oms-module.toml \
  --binary /home/oms/oms-next/oms-tool-lsp/target/debug/oms-tool-lsp

# 2. Authenticate target & record an explicit context-bound capability grant (outside repos):
oms store grant \
  --data-dir "$HOME/.local/share/oms" \
  --store-root /home/oms/oms-next/oms-store-dev \
  --pubkey "$PUBKEY" \
  --trust-root oms-store-dev \
  --module oms/tool-lsp \
  --context user

# 3. Verify Ed25519 + SHA-256, extract via openat2, run zero-cap Landlock/seccomp handshake, and activate:
oms store install \
  --data-dir "$HOME/.local/share/oms" \
  --store-root /home/oms/oms-next/oms-store-dev \
  --pubkey "$PUBKEY" \
  --trust-root oms-store-dev \
  --context user \
  oms/tool-lsp

# 4. Re-hash every file in the immutable generation and verify grant + lockfile integrity:
oms store verify --data-dir "$HOME/.local/share/oms" --context user oms/tool-lsp
oms profile show --data-dir "$HOME/.local/share/oms" --context user
```

---

## Packaging & Signing Workflow (`oms-store` Rust API)

```rust
use oms_store::{
    package_module_tar_gz, sign_local_store, write_packaged_artifact_to_store,
    StoreKeypair,
};
use oms_contracts::{ModuleManifest, StoreTrustRootId};
use std::path::Path;

// 1. Load local private Ed25519 signing key (0o600, git-ignored, NEVER commit to git):
let secret_hex = std::fs::read_to_string("/home/oms/oms-next/oms-store-dev/keys/dev-root.secret")?;
let keypair = StoreKeypair::from_secret_hex(&secret_hex)?;

// 2. Package validated `oms-module.toml` + compiled binary into a confined-safe `.tar.gz`:
let manifest = ModuleManifest::from_toml_str(&std::fs::read_to_string("oms-module.toml")?)?;
let binary_bytes = std::fs::read("target/debug/oms-tool-lsp")?;
let packaged = package_module_tar_gz(&manifest, &binary_bytes, &[])?;

// 3. Write artifact into `oms-store-dev/artifacts/...` and sign `store-index.json` + `.sig`:
let store_root = Path::new("/home/oms/oms-next/oms-store-dev");
let trust_root_id = StoreTrustRootId::new("oms-store-dev")?;
let target = write_packaged_artifact_to_store(store_root, &trust_root_id, &packaged)?;

let (_trusted_root, _index, _sig_hex) = sign_local_store(
    store_root,
    trust_root_id,
    &keypair,
    vec![target],
    1_797_627_034,
)?;
```
