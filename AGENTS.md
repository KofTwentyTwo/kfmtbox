# kfmtbox

Level: Everything

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/rust.md`.

## Commands

This snapshot has no application build. Check the documentation diff in bash.

```bash
git diff --check HEAD
```

## Map

`README.md` introduces the comment formatter.

## Traps

This snapshot predates the Cargo project. Verify which branch holds the implementation.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
