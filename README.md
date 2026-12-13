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
| `markitdown` **MCP server** | `convert_to_markdown(uri)` tool | Converts an `http`/`https`/`file`/`data` URI and returns the Markdown **inline**. Runs Microsoft's official `markitdown-mcp`. |

**Two complementary ways to use it:**

- The **skill** and **command** wrap the `markitdown` CLI and **write `.md`
  files to disk** — best for converting files/folders you want to keep.
- The **MCP server** gives Claude a `convert_to_markdown(uri)` tool that
  returns Markdown **into the conversation** — handy for quickly pulling a
  remote URL or a single local file (as a `file://` URI) into context without
  writing anything.

## Requirements

- **Python 3.10–3.14** and the MarkItDown CLI:
  ```bash
  pip install 'markitdown[all]'
  ```
  The skill and command will offer to install it for you if it's missing.
  For a leaner install, use extras, e.g. `pip install 'markitdown[pdf,docx,pptx]'`.
- Image captioning and audio transcription use web-hosted services (need network + the matching extras).
- **For the MCP server** you also need the `markitdown-mcp` package on `PATH`:
  ```bash
  pip install markitdown-mcp
  ```
  The plugin starts it as `markitdown-mcp` (STDIO). If you use `uv`, you can
  instead set the server command to `uvx markitdown-mcp` in `.mcp.json` to have
  it installed on demand. Until the server is installed, the skill and command
  still work on their own — only the `convert_to_markdown` tool will be absent.

## Install the plugin

This repo is also a one-plugin **marketplace**, so you can install it directly:

```
/plugin marketplace add longavita/markitd0wn
/plugin install markitdown@markitdown
```

- From GitHub: `/plugin marketplace add longavita/markitd0wn`
- From a local clone: `/plugin marketplace add /absolute/path/to/this/repo`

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
