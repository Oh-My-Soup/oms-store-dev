# Packaged Module Artifacts (`artifacts/`)

Immutable `.tar.gz` bundles produced by `oms_store::package_module_tar_gz` and placed via
`oms_store::write_packaged_artifact_to_store` follow the deterministic layout:

```text
artifacts/<module_id>/<version>/<target_triple>/<module_id>-<version>-<target_triple>.tar.gz
```

Every `.tar.gz` archive MUST satisfy `oms-platform-fs-safe::extract_tar_gz_confined`:
- Regular files and directories only (zero symlinks, hardlinks, FIFOs, or device nodes).
- Strictly relative paths (zero `..`, absolute roots, backslashes, or case-fold collisions).
- Zero reserved OMS/VCS metadata filenames (`.git`, `.oms-meta`, `.oms-grants`, etc.).
- Contains `oms-module.toml` (`0o600`) matching `SignedTargetEntry.manifest_sha256` and
  the declared executable entrypoint binary (`0o700`).
