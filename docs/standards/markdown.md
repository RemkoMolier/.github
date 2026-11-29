# Markdown standard

Every repository of mine writes its Markdown the same way.
[rumdl](https://github.com/rvben/rumdl) checks it, and fixes most of it by itself.

## The rules

- One sentence per line.
  A change then shows up in a pull request as exactly the sentences that changed, and GitHub still renders the lines of a paragraph as one paragraph.
- Headings with `#`, one top-level heading per file, and every heading's name unique in its file, so that each has its own link anchor.
- `-` for list bullets, `*` for emphasis and `**` for strong emphasis.
- Every item of an ordered list is numbered `1.`, so that inserting one renumbers nothing.
- Every fenced code block names its language, `text` where there is none.
- Tables are kept aligned.
- A link to a file of the repository is relative, and leads to a file that exists, and to a heading of it if it names one.
  Links into other repositories and sites are looked at by [lychee](https://lychee.cli.rs), in a job of its own (`mise run links`).
- For the rest, markdownlint's rules as rumdl applies them by default.
- One exception: a pull request template starts without a heading, because its text becomes the start of a pull request's description.

## Where it comes from

- [Semantic Line Breaks](https://sembr.org) for the line breaks.
  It allows a break at any boundary of meaning; this standard takes its strictest form, one sentence per line, which a check can enforce without judgement.
- [Google's Markdown style guide](https://google.github.io/styleguide/docguide/style.html) for the rest: `#` headings, one top-level heading, unique heading names, fenced code blocks that name their language, and lazy numbering.
- [CommonMark](https://commonmark.org) and GitHub Flavored Markdown are the syntax, and markdownlint's rules, as rumdl applies them, the baseline.

## In a repository

The rules are in [`.rumdl.toml`](../../.rumdl.toml) at the root of this repository.
Every repository keeps an exact copy of it at its own root, pins rumdl in its `mise.toml`, and runs `rumdl check .` in `mise run check`.
`mise run fmt` runs `rumdl fmt .`, which fixes what can be fixed.
Nothing notices by itself when a copy differs: requirement 14 of the repo-requirements plugin of [claude-plugins](https://github.com/RemkoMolier/claude-plugins) has Claude compare them, when asked.

## Changing the standard

Change `.rumdl.toml` and this page here, in a pull request.
Then copy `.rumdl.toml` into every repository and run `mise run fmt` there, each in a pull request of its own.
