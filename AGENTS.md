# kfmtbox

Level: Everything

A Rust command-line tool that puts a box around a comment, used from a terminal or an editor.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/rust.md`, `code/shell.md`.

## Commands

```bash
cargo build --locked
cargo test --locked
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
```

## Map

- `src/main.rs`: reads standard input, picks the marker, prints the box
- `src/box_renderer.rs`: draws a box, and unpacks an existing one
- `src/text_wrapper.rs`: wraps and joins lines
- `src/comment_detector.rs`: the built-in markers
- `src/config.rs`: reads `comments.yaml`

## Traps

- `text_wrapper.rs` wraps at a fixed 20 bytes and joins up to 25. `--max-width` does not set the width.
- `--verbose` prints to standard output, so its lines end up in the file when an editor replaces a selection.
- `scripts/format.sh` holds paths from one Mac, and `scripts/release.sh` pushes to `main`. Use neither.
- `CONTRIBUTING.md`, `STYLE_GUIDE.md`, `PACKAGING.md` and `SETUP_PACKAGING.md` are out of date.

## Differences

- Default branch: `develop`, because `main` still holds only the first commit.
- `pipeline`: `.gitea/workflows` checks only these documents, because there is no shared Rust pipeline yet. Run the
  commands above yourself. The files in `.github/workflows` are built by hand and don't run on Gitea.
- Rust setup: no `deny.toml` or `rust-toolchain.toml`, and its own `clippy.toml`, `rustfmt.toml` and lints. Adopting
  the standard ones changes the code, so that is a change of its own.
