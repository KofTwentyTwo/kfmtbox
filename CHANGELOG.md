# Changelog

## Unreleased

### Added

- Text from standard input comes back as a boxed comment, wrapped between words into short lines.
- `--filename` and `--filetype` choose the comment marker for 29 file types. Anything else gets `#`,
  unless `comments.yaml` names it.
- A box with a rounded border is unpacked and boxed again. A box drawn with rows of slashes by an earlier build is
  treated as plain text, so remove its border first.
- `comments.yaml` in your settings folder adds or changes comment markers.
- `--verbose` prints each step to standard output, before the box.

### Fixed

- Boxes have a rounded border instead of rows of slashes.
- The right edge lines up when the text has letters such as `é`.
