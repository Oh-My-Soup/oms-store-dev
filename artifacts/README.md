# Artifacts

Module archives listed in [store-index.json](../store-index.json). `oms-next store publish-dev` writes them here. Do not edit them by hand: a changed archive no longer matches its signed SHA-256 digest and will not install.

Module IDs contain a slash, so `oms/tool-files` is stored as:

```text
artifacts/oms/tool-files/0.1.0/x86_64-unknown-linux-gnu/oms/tool-files-0.1.0-x86_64-unknown-linux-gnu.tar.gz
```

Each archive holds `oms-module.toml` and the module binary under `bin/`. The installer rejects archives that contain links, device files, absolute paths, `..` or reserved names such as `.git`.
