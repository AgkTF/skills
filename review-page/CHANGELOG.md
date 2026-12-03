# Changelog

The changes to `review-page` that a user of the skill sees: the command, the reply format, the
page, and what the agent does.

The repository has one version for all its skills, in the tag `v<x.y.z>`. The rule for the
number is in the repository's `README.md`. This file has an entry only for a release that changed
`review-page`.

## v1.2.0 - 2026-12-03

### Added

- A read-only file viewer. The agent passes `--root <repo>`. A code span with a tracked path, such
  as `review-page/assets/page.js:286` or `review-page/assets/page.js:280-296`, becomes a link. A
  short name becomes a link only when exactly one tracked file has it.
- Point to a link: a card shows the lines. Select it: a panel beside the document shows the file
  with syntax colors, at the line. Notes in the file name each reference of the document, and a
  ruler marks them. Tabs keep up to 6 files. ‹ › or `[` `]` step through the references.
- The server sends only files that `git ls-files` lists in the root, inside the root, regular, at
  most 1 MB, and with no NUL byte. A tracked symlink must also point to a tracked file. A
  `--root` outside a Git work tree stops the command with exit 7.

## v1.1.0 - 2026-12-02

### Added

- Comment on a paragraph, a code block, a `###` to `######` sub-heading, or a blockquote: point to
  it, and select its comment button. A code block has the button in its head. A paragraph in a
  list item or in a blockquote uses the button of the item or the blockquote.
- Comment on selected text inside one code block. Before, such a selection got no button.
- The reply names the new kinds, each with its line: `paragraph`, `code`, `heading`, and
  `blockquote`. A quote of text inside one code block also has `(line N)`, the line where the
  selected text starts.

### Fixed

- A hard line break in a list item, a paragraph, a blockquote, or a quote is now a space in the
  reply. Before, the words at the break were joined.

## v1.0.1 - 2026-11-30

### Changed

- Run the command with nothing after it. A pipe holds back the `Review page:` line, or drops the
  reply.
- The agent answers each numbered comment in the last message of its turn, as message text. This
  holds for both decisions.
- An approval with comments: the agent records the approval, answers the comments, and asks before
  it continues with the next step. An approval with no comments continues at once, after the
  checks for a changed file and for an unsent draft.
- No change in use: the page code is split into `logic.js`, `comments.js`, and `page.js`. A test
  checks the comment rules without a browser.

### Fixed

- A browser that the command opens no longer writes its log lines into the command's output. Such
  a browser kept the output open after the command ended.

## v1.0.0 - 2026-11-25

First public release.
