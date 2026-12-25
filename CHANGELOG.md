# Changelog

## Unreleased

### Added

- Text from standard input comes back as a boxed comment, wrapped into short lines of similar length.
- `--filename` and `--filetype` choose the comment marker for 29 file types. Anything else gets `#`.
- Text that is already in a box is unpacked and boxed again.
- `comments.yaml` in your settings folder adds or changes comment markers.
- `--verbose` prints each step to standard output, before the box.

### Fixed

- Boxes have a rounded border instead of rows of slashes, and their edges line up when the text has accents.
