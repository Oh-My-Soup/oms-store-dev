# oms-store-dev

Signed development store of prebuilt tool modules for [OMS](https://github.com/Oh-My-Soup/oms-next). Installing from it adds a tool without rebuilding `oms-next`.

## Layout

```text
store-index.json   Modules, versions, SHA-256 digests and requested permissions
store-index.sig    Ed25519 signature of store-index.json
keys/              Public key for the store
artifacts/         Module archives
```

## Packages

All packages are version 0.1.0 for `x86_64-unknown-linux-gnu`, so they only install on Linux with an x86-64 processor. On macOS and Windows, build the module and publish it to [a store of your own](#development).

| Module | Tools | Requested permissions |
| --- | --- | --- |
| `oms/tool-board` | `beads`, `board` | Read, list and write workspace files (16 MiB write limit) |
| `oms/tool-browser` | `browser`, `browser_evaluate` | Connect to `http://127.0.0.1:9222`, run scripts in pages |
| `oms/tool-dap` | `debug` | Read and list workspace files, run and control debug adapters without network, pass file reads and adapter launch on to a child |
| `oms/tool-desktop` | `desktop`, `desktop_act`, `desktop_observe` | Observe and control the desktop, without network |
| `oms/tool-files` | `list_dir`, `read_file` | Read and list workspace files (512 KiB per read) |
| `oms/tool-lsp` | `lsp` | Read and list workspace files, run a language server without network, pass file reads on to a child |
| `oms/tool-re-disasm` | `disasm` | Read, list and write workspace files (64 MiB write limit) |
| `oms/tool-shell` | `shell` | Read, list and write workspace files (16 MiB write limit), run a POSIX shell without network |
| `oms/tool-ssh` | `ssh` | Run the OpenSSH client with network, connect to the SSH target on port 22 |

A grant does not lift the sandbox. Store modules run without direct access to your files, the network or other programs, and `oms-next` only serves them workspace file reads and listings. Tools that need more, such as `shell`, `lsp` and `ssh`, install but cannot do that work. For `shell`, build it into `oms-next` instead with `oms-next module enable shell --apply`. The packaged `oms/tool-desktop` controls a simulated desktop, not your real one.

## Install a module

Run these from the root of this repo. Set `PROJECT` to the directory where you will use the tool.

```bash
PROJECT="$HOME/src/my-project"
PUBKEY="$(cat keys/dev-root.pub)"

# Approve the permissions the module requests
oms-next store grant \
  --store-root . \
  --pubkey "$PUBKEY" \
  --trust-root oms-store-dev \
  --module oms/tool-files \
  --context "project:$PROJECT"

# Check the signature and digest, then install
oms-next store install oms/tool-files \
  --store-root . \
  --pubkey "$PUBKEY" \
  --trust-root oms-store-dev \
  --context "project:$PROJECT"

# Check the installed files and the grant
oms-next store verify oms/tool-files --context "project:$PROJECT"

# List installed modules
oms-next store profile --context "project:$PROJECT"
```

`oms-next` loads the module the next time you start it in that project. A module cannot replace a built-in tool: if one of its tools has the name of a built-in tool, `oms-next` skips the module and says so. To use the module, leave the built-in tool out with `--tools`, or use a build without it.

The default context is `user`, which only applies when you start `oms-next` in your home directory. Data goes to `$XDG_DATA_HOME/oms-next` or `~/.local/share/oms-next`, on Windows to `%LOCALAPPDATA%\oms-next`. To change that, pass the same `--data-dir` to every command, including `oms-next run` and `oms-next tui`.

The `oms` binary from [oms-engine](https://github.com/Oh-My-Soup/oms-engine) has the same `store grant`, `store install` and `store verify` commands, but `--data-dir` is required, and so is `--context` for `store grant`. Its `store profile` equivalent is `oms profile show`.

## Security

- The signature only proves that the index matches the key you pass. Get the public key from a source you trust, not only from the copy you are checking.
- A grant approves every permission listed for that exact archive, in that one context. A changed archive needs a new grant.
- `install` checks the archive digest before unpacking, then starts the module once in the sandbox to confirm its identity and list its tools.
- Installed files are hashed again each time the module is loaded.
- A module does not start without the sandbox. Linux needs Landlock and seccomp for it. `oms-next doctor` shows what your system supports.
- Keep the data directory outside your projects. It holds the grants, and OMS refuses a project context whose data directory is inside the project.

## Development

Publishing to this store needs its private key, which is not in the repo. To publish to a store of your own, create one in a new directory. Do not run `init-dev` on an existing store: it replaces the index with an empty one.

```bash
STORE="$HOME/my-oms-store"
KEYS="$HOME/my-oms-keys"

oms-next store init-dev \
  --store-dir "$STORE" \
  --key-out "$KEYS/dev-root.secret" \
  --pubkey-out "$KEYS/dev-root.pub" \
  --trust-root my-store
```

Then build a module and publish it. This example expects [oms-tool-files](https://github.com/Oh-My-Soup/oms-tool-files) and the repos it needs next to this one.

```bash
(cd ../oms-tool-files && cargo build --release)

oms-next store publish-dev \
  --store-dir "$STORE" \
  --key-file "$KEYS/dev-root.secret" \
  --trust-root my-store \
  --manifest ../oms-tool-files/oms-module.toml \
  --binary ../oms-tool-files/target/release/oms-tool-files
```

`publish-dev` packages the module, adds it to the index and signs the index again. Publishing the same version and target replaces the earlier entry.

The module is published for the system that `oms-next` runs on, whatever `target_triple` in `oms-module.toml` says. For a binary that you built for another system, add its target, for example `--target aarch64-apple-darwin`. The command fails if the binary is not an executable for that target. On Windows, pass the binary with its `.exe` ending; the entrypoint in the package gets the same ending. WebAssembly modules keep the target of the manifest.

Never commit a private key. See [keys/README.md](keys/README.md).

## License

[MIT](LICENSE)
