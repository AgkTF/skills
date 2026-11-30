# Changelog

The changes to `review-page` that a user of the skill sees: the command, the reply format, the
page, and what the agent does.

The repository has one version for all its skills, in the tag `v<x.y.z>`. The rule for the
number is in the repository's `README.md`. This file has an entry only for a release that changed
`review-page`.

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
