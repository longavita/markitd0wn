# markitdown — Claude Code plugin

Convert documents to Markdown from inside Claude Code, using Microsoft's
[MarkItDown](https://github.com/microsoft/markitdown).

Supported inputs: **PDF, Word (.docx), PowerPoint (.pptx), Excel (.xlsx/.xls),
images, audio, HTML, CSV/JSON/XML, EPUB, ZIP archives, and YouTube URLs.**

## What's in it

| Component | Trigger | What it does |
|-----------|---------|--------------|
| `convert-to-markdown` **skill** | "convert this PDF to markdown", "turn these docs into md", … | Detects/installs the CLI, converts a file / folder / glob / URL, writes `.md` to disk, reports results. |
| `/markitdown <path-or-url> [out]` **command** | explicit one-shot | Converts a single input (or folder) straight to Markdown. |

The plugin **writes `.md` files to disk** rather than only returning text into
the conversation.

## Requirements

- **Python 3.10–3.14** and the MarkItDown CLI:
  ```bash
  pip install 'markitdown[all]'
  ```
  The skill and command will offer to install it for you if it's missing.
  For a leaner install, use extras, e.g. `pip install 'markitdown[pdf,docx,pptx]'`.
- Image captioning and audio transcription use web-hosted services (need network + the matching extras).

## Install the plugin

This repo is also a one-plugin **marketplace**, so you can install it directly:

```
/plugin marketplace add <path-or-git-url-to-this-repo>
/plugin install markitdown@markitdown
```

- Local clone: `/plugin marketplace add /absolute/path/to/this/repo`
- From GitHub once pushed: `/plugin marketplace add your-user/your-repo`

Then restart or reload, and run `/markitdown --help`-style usage, or just ask
Claude to "convert X to markdown".

## Usage examples

```
/markitdown report.pdf
/markitdown slides.pptx notes.md
/markitdown ./docs out/
/markitdown https://example.com/paper.pdf paper.md
```

Or in plain language: *"Convert every PDF in ./invoices to markdown into ./md."*

## Security note

MarkItDown reads with the privileges of the running process — it can open any
file or URL you can. Only convert inputs you trust.

## Credits

Built around [microsoft/markitdown](https://github.com/microsoft/markitdown)
(MIT licensed). This plugin wraps its CLI; it does not redistribute it.
