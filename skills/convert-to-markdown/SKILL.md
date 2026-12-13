---
name: convert-to-markdown
description: Use when the user wants to convert a file, folder, glob, or URL into Markdown — e.g. "convert this PDF/Word/PowerPoint/Excel to markdown", "turn these docs into md", "extract the text from this deck/image/audio", "markitdown this folder". Wraps Microsoft MarkItDown (PDF, DOCX, PPTX, XLSX, images, audio, HTML, CSV/JSON/XML, EPUB, ZIP, YouTube URLs). Writes .md files to disk.
---

# Convert files to Markdown with MarkItDown

Convert documents to Markdown using the [MarkItDown](https://github.com/microsoft/markitdown) CLI. Prefer writing `.md` files to disk over dumping large content into the conversation.

## 1. Make sure the CLI is available

Check first:

```bash
markitdown --version
```

If it is missing, offer to install it (ask before installing). MarkItDown needs **Python 3.10–3.14**.

```bash
pip install 'markitdown[all]'      # all formats
# or, isolated:
pipx install 'markitdown[all]'
# or, in a uv project:
uv pip install 'markitdown[all]'
```

`[all]` pulls in every optional format. If the user wants a lean install, use extras instead: `pdf`, `docx`, `pptx`, `xlsx`, `xls`, `outlook`, `audio-transcription`, `youtube-transcription`, `az-doc-intel`. Example: `pip install 'markitdown[pdf,docx,pptx]'`.

## 2. Convert

**Single file** — write the `.md` next to the source by default (`report.pdf` → `report.md`), or to a path the user named:

```bash
markitdown "report.pdf" -o "report.md"
```

**A URL or remote document** (http/https):

```bash
markitdown "https://example.com/paper.pdf" -o "paper.md"
```

**A folder or glob** — convert each supported file and keep the base name:

```bash
for f in /path/to/docs/*.pdf /path/to/docs/*.docx /path/to/docs/*.pptx; do
  [ -e "$f" ] || continue
  markitdown "$f" -o "${f%.*}.md"
done
```

Put outputs in a separate directory when the user asks (e.g. `out/<name>.md`); create the directory first.

**ZIP archives** are iterated automatically — MarkItDown walks the contents and emits one combined Markdown document.

## 3. Report, don't flood

After converting, tell the user exactly which files were written and where. Only print the Markdown into the conversation if the user asked to see it, or the result is short. For many files, give a short list (source → output), not the full text.

## Notes & gotchas

- **Security:** MarkItDown reads with the privileges of the current process — it can open any file or URL the user can. Be cautious with untrusted inputs; convert only what the user intends.
- **Web services:** image captioning and audio speech transcription call web-hosted services and need network access and the right extras; they can fail offline.
- **Unsupported format or a conversion error:** say so plainly and name the extra that would enable it (e.g. "install the `xlsx` extra for `.xlsx`"), rather than guessing at the content.
- **Fidelity:** output is optimized for LLMs/text pipelines (headings, lists, tables, links), not pixel-perfect document reproduction.
- **Plugins:** MarkItDown supports third-party converters, disabled by default. List them with `markitdown --list-plugins`; enable with `markitdown --use-plugins ...` only when the user asks.
