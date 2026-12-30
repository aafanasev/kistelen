# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this project is

`kistelen` is a Rust derive macro, `#[derive(Secret)]`, that generates `Debug` with `#[secret]` fields masked, `■■■` by default. It is the Rust counterpart of [sekret](https://github.com/aafanasev/sekret).

A masking failure prints a secret in plaintext. When behaviour is uncertain, prefer the mask or a compile error over the value.

## Commands

```bash
# Run the tests both ways: the regex feature changes which code compiles
# and which compile errors are expected
cargo test
cargo test --all-features

# One test file
cargo test --test generics

# Format and lint, as CI does
cargo fmt --all --check
cargo clippy --all-targets --all-features -- -D warnings

# Minimum supported Rust version: build only, since the tests need newer Rust
cargo +1.71.0 build --all-features
```

## Layout

- **`kistelen/`**: the crate users depend on. It re-exports the macro and holds the runtime formatting types in `__private`, which generated code refers to as `::kistelen::__private`.
- **`kistelen-macros/`**: the derive macro, an implementation detail.
  - `attr.rs` parses `#[secret]` options and validates patterns.
  - `expand.rs` plans how each field is rendered, then generates the `Debug` body.
  - `bounds.rs` collects the trait bounds that rendering needs.
- **`kistelen/tests/`**: behaviour tests, with expected compile errors in `tests/ui/`.
- **`docs/custom-attribute-names.md`**: why the attribute is always spelled `#[secret]`.

## Rules to keep

- Unmasked output matches the standard `Debug` derive, in both `{:?}` and `{:#?}`.
- Only `partial` and `search`/`replacement` read the value, through `Display`. Other masks work on any type and add no trait bound.
- A pattern must match the whole value. Anything else gets the mask.
- A replacement that refers to the whole match, in any spelling (`$0`, `${00}`, `${+0}`), or to a missing group is a compile error.
- Ambiguous or ineffective attributes are compile errors with a clear message. They are never silently ignored.
- Masking never panics while formatting.
- `regex` stays an optional feature that is off by default.
- `DEFAULT_MASK_CHARACTER` in `kistelen-macros` stays in step with `MASK` in `kistelen`.
- `unsafe` code is forbidden in `kistelen`, and its public items need documentation.

## Making changes

- Add a regression test for each fix. For a new compile error, add a case under `kistelen/tests/ui/`, or under `ui/regex/` or `ui/no_regex/` if the message depends on the feature.
- To update the expected compile errors, run these and review the `.stderr` diff:

  ```bash
  TRYBUILD=overwrite cargo test --test compile_fail
  TRYBUILD=overwrite cargo test --all-features --test compile_fail
  ```

- Add user-visible changes to `CHANGELOG.md` under `[Unreleased]` in the same pull request.
- Update `README.md` and the crate documentation when options or output change.
- The version is set in two places that must match: the root `Cargo.toml`, and the `kistelen-macros` dependency in `kistelen/Cargo.toml`.
- Do not publish crates or change the version unless asked.
