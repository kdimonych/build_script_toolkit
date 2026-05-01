# build_script_toolkit

Small Rust crates for `build.rs` scripts, maintained as a single workspace.

## Crates

- [`build_log`](build_log/README.md): colored logging macros for build scripts
- [`build_script_directives`](build_script_directives/README.md): a macro for emitting `cargo:` directives
- [`memory_x_tools`](memory_x_tools/README.md): helpers for copying `memory.x` and related build assets

## Workspace layout

This repository is a Cargo workspace so the crates can be versioned, checked, and published together while still being consumed independently from crates.io.

## Example

The crates are intended to be used from `build.rs` files, for example to emit Cargo directives, log build steps, and copy linker assets such as `memory.x`.

## Publishing

See `PUBLISHING.md` for the crates.io checklist, validation commands, and release sequence.
