# Publishing to crates.io

This repository contains three crates published from one Cargo workspace:

1. `build_log`
2. `build_script_directives`
3. `memory_x_tools`

## Requirements

Before publishing, keep these conditions true:

1. Use one workspace version for all three crates.
2. Keep crate metadata complete in every `Cargo.toml`:
   `description`, `license`, `repository`, `homepage`, `readme`, `keywords`, `categories`, and `rust-version`.
3. Ensure every crate has crate-level rustdoc and a local `README.md`.
4. Keep cross-crate dependencies versioned. `memory_x_tools` must depend on published versions of `build_log` and `build_script_directives`, not only local paths.
5. Use unique crate names on crates.io. If one of these names is already taken, rename before the first publish.
6. Log in locally with `cargo login`.
7. Verify the workspace builds and packages cleanly.

## Recommended validation

Run these commands from the workspace root:

```bash
cargo fmt --all --check
cargo check --workspace
cargo package -p build_log --allow-dirty
cargo package -p build_script_directives --allow-dirty
cargo package -p memory_x_tools --allow-dirty --no-verify
```

`cargo package` is important because it verifies the packaged crate contents, manifest metadata, and publishability constraints more strictly than `cargo check`.

For the very first release, `memory_x_tools` cannot pass full verification locally because its packaged form depends on `build_log` and `build_script_directives` being resolvable from crates.io. After publishing those two crates, rerun:

```bash
cargo publish -p memory_x_tools --dry-run
```

## Publish order

`memory_x_tools` depends on the other two crates, so publish in this order:

```bash
cargo publish -p build_log
cargo publish -p build_script_directives
cargo publish -p memory_x_tools
```

If crates.io index propagation is slow, wait a short time before publishing `memory_x_tools`.

## Version bump flow

For a new release:

1. Bump `workspace.package.version` in the workspace root manifest.
2. Re-run the validation commands.
3. Publish in dependency order.
4. Tag the release in git if you want repository tags to match workspace versions.

## docs.rs

Each crate is documented independently on docs.rs:

1. `https://docs.rs/build_log`
2. `https://docs.rs/build_script_directives`
3. `https://docs.rs/memory_x_tools`
