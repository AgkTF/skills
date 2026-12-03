# Review page

A model-invoked skill. An agent opens a Markdown plan or packet as a page in your browser. You read
it by sections, write a comment on any `##` section, on selected text, or on a list item, a table
row, a paragraph, a code block, a sub-heading, or a blockquote, add a general comment, and then
select **Approve** or **Request changes**. The reply goes to the waiting agent as text, and the
server stops.

The Markdown file stays the source of truth. The page only shows it, and carries your reply.

The page has extra formatting for two kinds of document that I use with my agents:

- **Plan**: what the agent intends to change, written before any code. See
  [examples/plan.md](examples/plan.md).
- **Review packet**: a summary of finished work that tells me where to look first.

Both can include a **risk tier**, a letter from A to C, where A is the riskiest. You don't need
either one to use the page.

## Try it

Install it with the commands in the [repository README](../README.md#install), and start a new
Claude Code session. Then open a Markdown file. It works best when the file has `##` headings:

```text
/review-page plan.md
```

## What the page does

- Uses its own small design system (`assets/page.css`). It has color ramps for a neutral, one
  accent, and the semantic colors success, warning, danger, and info. It also has a type scale, a
  4 px spacing grid, radii, and shadows. Each token has a light and a dark value. The theme follows
  the browser setting (`prefers-color-scheme`). The theme button in the header selects light, dark,
  or the browser setting again.
- Sets text in IBM Plex Sans and code in IBM Plex Mono, in a reading column of about 70
  characters. Code blocks get syntax colors from `highlight.js`.
- Knows two kinds of document, from the first `#` heading:
  - `# Plan:` and `# Review packet:` get a header card. The card shows the kind, the title, a
    status pill, a risk tier badge, counts from the document (for example `11/11 checks passed`),
    and the metadata list (`- Key: value`) as fields. A `Warning:` field shows in warning colors
    only when it holds a real warning. A value that starts with "None" shows as a normal field.
  - In a packet, a code span that starts a list item becomes a colored chip: `planned`,
    `not in plan`, `in branch`, `proposed`. A Result column in a table gets a colored result.
    The groups of **Review focus** become colored lanes, numbered in risk order, with a count of
    items, and a row of chips above them links to each lane. The **Risk tier** section starts with
    a large tier letter.
  - Any other Markdown file gets the same layout with a plain header card. Unknown metadata keys
    and unknown sections show as normal text.
- Fits tables to the window with no sideways scroll. Long text and code in a cell wrap. On a wide
  screen, a table or a code block also uses the margin column when its section has no open comment.
  On a narrow screen, each row shows as a card with the column names as labels. A screen is narrow
  below 640 px, or below 896 px for a table with four or more columns.
- Shows a sticky outline of the `##` sections. Each entry shows a read mark when you scroll past
  the end of the section, and the number of comments in the section.
- Gives each `##` section a **Comment** button. The comment opens in the margin next to the
  section on a wide screen, and below the section on a narrow screen.
- Lets you comment on a part of a section:
  - Select text in a section. A **Comment** button shows below the selected text. The comment
    quotes the selected text. The quote leaves out page labels that are not in the file, for
    example the language of a code block. Selected text inside one code block also names the line
    where it starts. Selected text across two sections, or from a code block into other text, gets
    no button.
  - Point to a list item, a table row, a paragraph, a `###` to `######` sub-heading, or a
    blockquote. A small comment button shows at its right side. A code block has the button in its
    head, next to the language label. The comment names the block, and its line in the file. A
    paragraph in a list item or in a blockquote has no button of its own: the button of the item or
    the blockquote covers it. When the page cannot find the exact line, the block gets no button.
    Select its text, or comment on the section.
- Shows the comments of a section as a stack of cards, in document order. Each card for a part of
  a section shows its kind, its line, and its text. The page highlights the selected text or the
  block of each comment. Point to a card to make its highlight stronger. The highlight of selected
  text needs the CSS Custom Highlight API. In a browser without it, the comment still works.
- Shows a sticky action bar with the comment count, the read count, and the two buttons.
- With `--root <repo>`, shows the files that the document names, read-only:
  - A code span with a tracked path becomes a link: `path`, `path:N`, or `path:N-M`. A short name,
    such as `review-page.py`, becomes a link only when exactly one tracked file has that name.
  - Point to a link, or focus it, for a moment: a card shows the target lines and 3 lines around
    them. A range shows at most 10 lines. A link without a line shows the first 10 lines.
  - Select the link or the card: a panel opens on the right, with the file in syntax colors,
    scrolled to the line. The page slides left so that the reading column stays whole, and the
    comments fold under their sections. Below 56rem the panel takes the full width.
  - Each reference in the document to the open file is a note above its first line, with the lane
    or the section and the item text. Select a note to scroll the document to the item. A ruler
    beside the code marks each reference in the color of its lane.
  - The panel keeps up to 6 files as tabs, each with its scroll position. ‹ › or `[` `]` step
    through the references, and move the file and the document together. Esc closes the card
    first, then the panel.
- Makes no network request outside `127.0.0.1`. All scripts, styles, and fonts come from the
  server.
- Shows the file name and the version in the header. The version is the first 12 hex digits of the
  sha256 of the file. The reply carries it. A `Warning` line appears when the file changed after the
  page opened.
- Shows after the submit that the reply was sent, and to whom.

## Limits

The page is made for two kinds of document: a plan and a review packet. Other Markdown files open
too, with these limits:

- Section, text, and block comments work only inside `##` sections. A file with no `##` headings
  has only the general comment, and so does the text before the first `##`.
- Front matter shows as the first section's heading.
- HTML, images, Mermaid diagrams, footnotes, and alerts such as `[!WARNING]` show as plain text.
  HTML never runs, for security.
- Right-to-left text is laid out from left to right.

## Security

- The server binds to `127.0.0.1` on a random free port. Each URL holds a random token. A request
  without the token gets 403. The server also checks the `Host` and `Origin` headers.
- The page never runs HTML from the file. The renderer shows raw HTML as text. A
  Content-Security-Policy header allows scripts, styles, and fonts only from the server itself.
- The server sends only the files in `assets/` with the extensions `.html`, `.css`, `.js`, and
  `.woff2`. Any other path gets 404.
- The file viewer works only with `--root <repo>`. The command resolves `<repo>` to its Git top
  level, and exits 7 when that fails. It takes the list of `git ls-files` once at start. The server
  sends a repository file only when:
  - the exact path is on that list, so an ignored file such as `.env` is never sent;
  - the path resolves inside the root, and the file that it resolves to is on the list too, so a
    tracked symlink to `.env`, to `.git/config`, or out of the root is refused;
  - it is a regular file of at most 1 MB, with no NUL byte.

  Any other path gets the same 404. The token, `Host`, and CSP checks apply to these requests too.
  Limits: a file added after the start is no link, the text is read at each request, so it can be
  newer than the document, and the list of all tracked paths goes to the page.
- One page serves one reply. The server stops after the submit, or after 24 hours.

## Run the script yourself

```text
python3 scripts/review-page.py open <file> [--deliver stdout|hc] [--title <text>] [--root <repo>]
```

Set `BROWSER=true` to open no browser. The exit codes are in the docstring of the script. The reply
format and the agent steps are in [SKILL.md](SKILL.md).

## Requirements

Python 3, and a browser on the same machine as the agent. Used on Linux only so far; other systems
are not tested.

With Claude Code, you need nothing else. `--deliver hc` is for agents that can't wait for a command
to finish. It only works inside the [Herdr](https://herdr.dev) app, which sends them the reply as a
message. I have only used the page with Claude Code so far.

## Vendored dependencies

Each package comes from its npm registry tarball. The sha512 of each tarball is the same as the
registry `integrity` value. Each license file is next to the files.

| Package | Version, published, license | Files in `assets/` |
| --- | --- | --- |
| `marked` | 18.1.2, 2026-10-26, MIT | `marked.umd.js` (the file `lib/marked.umd.js`, unchanged), `LICENSE-marked` |
| `@fontsource/ibm-plex-sans` | 5.3.0, 2026-07-19, OFL-1.1 | `fonts/ibm-plex-sans-latin-{400-normal,400-italic,500-normal,600-normal}.woff2`, `fonts/LICENSE-ibm-plex-sans` |
| `@fontsource/ibm-plex-mono` | 5.3.0, 2026-07-19, OFL-1.1 | `fonts/ibm-plex-mono-latin-{400,500}-normal.woff2`, `fonts/LICENSE-ibm-plex-mono` |
| `@highlightjs/cdn-assets` (the browser build of `highlight.js`) | 11.12.0, 2026-08-12, BSD-3-Clause | `highlight/core.min.js` (`es/core.min.js`), `highlight/languages/*.min.js` (`es/languages/`), `highlight/LICENSE` |

Fonts: only the latin subset, and only the weights that `page.css` uses. Languages: bash, csharp,
css, diff, ini, javascript, json, markdown, plaintext, python, shell, sql, typescript, xml, yaml.
`assets/code.js` loads them. All files are unchanged copies.

| Tarball | Integrity |
| --- | --- |
| `https://registry.npmjs.org/marked/-/marked-18.1.2.tgz` | `sha512-DfOnvLAQ6WYeWxWO1u4RyFOeqyHup6dks5PPqnoFiooU7ipRvidO/2j8plhAHIiZg574E9ZlzSjUiPMLAzFkgg==` |
| `https://registry.npmjs.org/@fontsource/ibm-plex-sans/-/ibm-plex-sans-5.3.0.tgz` | `sha512-CbE4CbbEEZJX860XyUiRpsksXIQR8Rp2XDva2VO53NJox9tVNtusrysd2x5YkUEY3ErQ66W1IiiQL8/wihhw5w==` |
| `https://registry.npmjs.org/@fontsource/ibm-plex-mono/-/ibm-plex-mono-5.3.0.tgz` | `sha512-eTgnZjZEGk1QtD3ZstF+Vclo2HLAni8YMy34/DxllwZvyz1lR/1RF/xTiAquOBO7MvqBx8D2Ig2WCPMVfdZu7Q==` |
| `https://registry.npmjs.org/@highlightjs/cdn-assets/-/cdn-assets-11.12.0.tgz` | `sha512-KvOKXODaiFmId9xaq3xc5xCL66wVLUuOngDbO9B/kewbFTqdGbn2nJxNhN3H5R1cgDTVj6R8vH0zgiNDEGjpDw==` |

To update one, download a newer tarball, compare its sha512 with the registry value, copy the same
files, and run the tests. To add a language, copy its file from `es/languages/` and add it to
`assets/code.js`.

## Development

- [Skill](SKILL.md)
- [Acceptance scenarios](tests/README.md)
- Unit tests: `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover review-page/tests`
- Render check of real files (needs `gjs`, `node`, `bun`, or `deno`; it checks the logic and the
  semantic components and the source lines of list items and table rows, not the layout):
  `node review-page/tests/render-check.js review-page/assets <file.md>...`
