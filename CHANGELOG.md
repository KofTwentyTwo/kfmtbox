# Changelog

## Unreleased

### Changed

- Boxes have a rounded border instead of rows of slashes. A box from an earlier build is now treated as plain text, so
  remove its border before you box it again.

### Added

- Text from standard input comes back as a boxed comment, wrapped between words into short lines.
- `--filename` and `--filetype` choose the comment marker for 29 file types. Anything else gets `#`,
  unless `comments.yaml` names it.
- A box with a rounded border is unpacked and boxed again.
- `comments.yaml` in your settings folder adds or changes comment markers.
- `--verbose` prints each step to standard output, before the box.

### Fixed

- The right edge lines up when the text has accented letters stored as one character, such as `é`.
