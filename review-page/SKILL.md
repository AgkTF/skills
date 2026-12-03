---
name: review-page
description: "Review page: open a Markdown plan, packet, or document in the user's browser to read it by sections, comment, and approve or request changes. Use when a skill asks the user to review or approve a file."
compatibility: "Requires Python 3 and a desktop browser on the same machine."
---

# Review page

The page shows one Markdown file. The user reads it, writes comments on a `##` section, on selected text, or on a list item, a table row, a paragraph, a code block, a sub-heading, or a blockquote, and then selects **Approve** or **Request changes**. The reply returns to you as text. The Markdown file stays the source of truth. The page only shows it.

The page is optional. When the command fails, give the user the file path and ask for the reply in chat.

## 1. Choose the delivery

| Your harness | Use |
| --- | --- |
| Runs a background command and wakes you when it exits (Claude Code) | `--deliver stdout` |
| Anything else, in the Herdr app (`HC_TERMINAL_ID` is set) | `--deliver hc` |
| Neither | No page. Give the user the file path. |

## 2. Open the page

```bash
python3 <this skill's directory>/scripts/review-page.py open <file> --deliver stdout|hc [--title <text>] [--root <repo>]
```

Run the command with your values, and nothing after it. A pipe into another command breaks the output: a filter such as `| grep` holds back the `Review page:` line until the command ends, so the user never gets the URL when no browser opens, and `| head` drops the reply.

- `stdout`: run the command as a background command. It prints `Review page: <URL>` first, and the reply when the user submits. It then exits.
- `hc`: the command returns at once. The server stays in the background. End your turn. The reply arrives as your next message, sent by `hc send`.
- `--root <repo>`: pass the repository top level when the file is about a repository, such as a plan or packet in `.git/`. A path to a tracked file in a code span then becomes a link, and the user can read the file beside the document. Pass the top level, not the `.git/` directory: the command exits 7 when `<repo>` is not in a Git work tree. Without `--root`, the page has no file links.
- Show the user the URL when the output has the line `review-page: no browser opened. Open the URL by hand.`
- Exit codes are in the script docstring. On a non-zero exit, give the user the file path.

## 3. Read the reply

```text
[review-page] <absolute file path>
Version: <12 hex digits>
Decision: APPROVED | CHANGES REQUESTED
Warning: the file changed after the page opened.   (only when it did)

1. Section "<## heading>": <comment>
2. Section "<## heading>", quote "<selected text>": <comment>
3. Section "<## heading>", quote "<selected code>" (line <N>): <comment>
4. Section "<## heading>", item "<list item text>" (line <N>): <comment>
5. Section "<## heading>", row "<cell> | <cell>" (line <N>): <comment>
6. Section "<## heading>", paragraph "<paragraph text>" (line <N>): <comment>
7. Section "<## heading>", code "<code on one line>" (line <N>): <comment>
8. Section "<## heading>", heading "<### to ###### heading>" (line <N>): <comment>
9. Section "<## heading>", blockquote "<blockquote text>" (line <N>): <comment>
10. General: <comment>
```

- The comments come in document order. In each section, the section comment comes first, then the comments on selected text and on blocks in page order.
- `quote` is the selected text, as the page shows it. The page shows rendered text, so Markdown marks such as `**` or backticks are not in it. Search the file for the words. A quote of text inside one code block has `(line N)`: the line in the file where the selected text starts. Other quotes have no line.
- `item`, `row`, `paragraph`, `code`, `heading`, and `blockquote` name one block. `(line N)` is the line where the block starts, in the file that the user read. For a fenced code block, it is the line of the opening fence.
- The text of a block is its text as the page shows it, on one line. An item and a blockquote leave out their nested lists, code blocks, and tables. A row is its cells, and a pipe inside a cell shows as `\|`. A code block is its code. A `heading` is a `###` to `######` heading, without the `#` marks.
- The text of a quote or a block has 200 characters or less. Longer text keeps its first 200 characters and ends with `…`. A double quote in the text shows as `\"`.
- `Version` names the file that the user read. Compare it with the file now. A `Warning` line means the file changed. Tell the user, and open the page again before you use the approval.
- `APPROVED` for the current version is the user's explicit approval.
- Answer each numbered comment in the last message of your turn, after every tool call. Write each answer as message text. Reasoning about a comment is not answering it: the user sees thinking only as a one-line summary. This holds for both decisions.
- `APPROVED` with no comments: first do the `Warning` check above and the unsent-draft check below, then continue the flow at once.
- `APPROVED` with comments: record the approval, answer each comment, then end the turn with one question: continue with `<the next step>`? Continue only after the user says yes. A further question gets an answer and the same question again. A requested change means the file changes, so open the page again.
- `CHANGES REQUESTED`: address each numbered comment, update the file, and open the page again. The answers go in the last message, after the page opens.
- A reply from `--deliver hc` can arrive with other text before or after the `[review-page]` block. Treat that text as the user's unsent draft. Quote it back, and act only after the user confirms.
- An `hc` delivery that fails shows an error on the page, and the page stays open. Tell the user to submit again.

## 4. Limits

- One page serves one reply. The server stops after the submit, or after 24 hours.
- Open a new page for each new version of the file.
- The page reads the file on this machine only. Use it for an agent on the same machine as the file.
- The file viewer is read-only. The reply has no comments on file lines.
