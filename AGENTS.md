# Notes for AI agents

These notes hold for people too; they are collected here so that AI coding agents find them.
`CLAUDE.md` is a symbolic link to this file.

## Line breaks in Markdown

Write Markdown in this repository one sentence per line; the `sentence-lines` pre-commit hook fixes most of it.
In PR bodies and comments, write one line per paragraph.
The hook knows CommonMark and GitHub Markdown, not pandoc's extensions (fenced divs, line blocks, definition lists, raw LaTeX); if the draft uses one, check the result with `make pdf`.

## Before committing

Run `pre-commit run --all-files` (configured in `.pre-commit-config.yaml`), and `make check` after changing `[TODO-Cn]` or `[REF: …]` markers.
