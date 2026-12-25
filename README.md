# kfmtbox

kfmtbox is a command-line tool that puts a box around a comment. It reads text from standard input, picks the
comment marker for your language, and writes the boxed comment to standard output. It is for people who want
boxed comments from a terminal or an editor.

**Status:** experimental. There is no release yet; you install it from source.

## Quick start

You need Git and the current stable [Rust](https://www.rust-lang.org/tools/install).

```bash
git clone https://github.com/KofTwentyTwo/kfmtbox.git
cd kfmtbox
cargo install --locked --path .
echo "Hello, world!" | kfmtbox --filetype rs
```

You should see:

```text
// ╭───────────────╮
// │ Hello, world! │
// ╰───────────────╯
```

If the shell can't find `kfmtbox`, add `~/.cargo/bin` to your `PATH`.

A box that kfmtbox drew is unpacked and boxed again, so you can edit a comment and run it through a second
time:

```bash
echo "Hello, world!" | kfmtbox --filetype rs | kfmtbox --filetype rs
```

Keep the `│` character out of the text. Unpacking a line stops at the first one, and the rest of that line is
lost ([issue 7](https://git.kof22.com/KofTwentyTwo/kfmtbox/issues/7)).

In Vim, open a file that has a name, select whole lines with `V`, then type `:` and `!kfmtbox --filename=%:S`. Vim replaces the lines with
the box. The `:S` quotes the file name for the shell.

## Settings

| Option | What it does | Default |
| --- | --- | --- |
| `-f`, `--filename` | Picks the marker from the end of a file name, such as `main.rs`. Wins over `--filetype` | None |
| `-t`, `--filetype` | Picks the marker from a file type, such as `rs` | None |
| `-w`, `--max-width` | A small value stops short lines from being joined. It does not set the width of the box | `120` |
| `-v`, `--verbose` | Prints each step to standard output, before the box | Off |
| `-h`, `--help` | Prints the options | |
| `-V`, `--version` | Prints the version | |

Lines wrap at 20 bytes, and short lines are joined up to 25. A plain English letter is one byte; others, such as
`é`, are two or more. A longer word stays whole and widens the box.

These file types are built in. Anything else gets `#`, unless `comments.yaml` names it.

| Marker | File types |
| --- | --- |
| `//` | `rs`, `js`, `ts`, `go`, `java`, `c`, `cpp`, `h`, `hpp`, `cs`, `php` |
| `#` | `py`, `rb`, `sh`, `bash`, `zsh`, `fish`, `yaml`, `yml`, `toml`, `conf`, `dockerfile`, `makefile`, `cmake` |
| `--` | `lua`, `sql` |
| `;` | `ini`, `cfg` |
| `"` | `vim` |

To add or change one, create `comments.yaml` in your settings folder: `~/.config/kfmtbox/` on Linux,
`~/Library/Application Support/kfmtbox/` on a Mac or `%APPDATA%\kfmtbox\` on Windows. If Linux has
`XDG_CONFIG_HOME` set to a full path, the folder is `kfmtbox` inside that. Each name is a file type in lower case, without the
dot:

```yaml
comment_styles:
  tex: "%"
  ini: "#"
```

A file that can't be read, isn't valid YAML or has no `comment_styles` is ignored without a message, and the
built-in markers are used.

## Develop

You need the current stable Rust, with `rustfmt` and `clippy`.

```bash
cargo build --locked
cargo test --locked
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
echo "Hello, world!" | cargo run --locked -- --filetype rs
```

Open pull requests against `develop` on [Gitea](https://git.kof22.com/KofTwentyTwo/kfmtbox).

## Layout

| Path | What it is |
| --- | --- |
| [`src`](src) | The tool and its unit tests. `main.rs` reads the input and `box_renderer.rs` draws the box |
| [`scripts`](scripts) | Formatting and release scripts, not in use |
| [`Formula`](Formula) | A Homebrew formula, not published |
| [`.gitea`](.gitea) | The pipeline, which checks these documents |
| [`.github`](.github) | GitHub workflows and issue templates |

## Release

Nothing has been released, so `install.sh`, `install.ps1` and the Homebrew formula have nothing to download.
To go back to an earlier version, check out its commit and run `cargo install --locked --force --path .`.

## Help

KofTwentyTwo owns kfmtbox. Ask a question or report a bug in the
[issues](https://git.kof22.com/KofTwentyTwo/kfmtbox/issues). The code is under the [MIT license](LICENSE).
See [what changed](CHANGELOG.md).
