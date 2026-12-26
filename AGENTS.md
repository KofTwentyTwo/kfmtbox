# kfmtbox

Level: Everything

Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing this repository.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/rust.md`, `code/shell.md`.

## Commands

```bash
cargo build && cargo test && cargo fmt --check
```

## Map

`src/` implements comment detection, wrapping and rendering. `Cargo.toml` defines the CLI build.

## Traps

Check both boxed and unboxed text. Keep diagnostics out of text meant to replace an editor selection.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
