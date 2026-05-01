# build_script_directives

Helpers for emitting `cargo:` directives from a Rust build script.

## Example

```rust
use build_script_directives as cargo;

fn main() {
    cargo::cmd!("rerun-if-changed=memory.x");
    cargo::cmd!("rustc-link-arg-bins=-Tlink.x");
}
```
