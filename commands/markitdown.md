---
description: Convert a file, folder, glob, or URL to Markdown using MarkItDown.
argument-hint: <path-or-url> [output.md | output-dir]
allowed-tools: Bash(markitdown:*), Bash(which:*), Bash(ls:*), Bash(mkdir:*), Bash(pip:*), Bash(pipx:*), Bash(uv:*)
---

Convert the following input to Markdown with the MarkItDown CLI.

- **Input:** `$1`
- **Output target (optional):** `$2`

Steps:

1. Confirm the CLI exists with `markitdown --version`. If it is not installed, stop and offer to install it with `pip install 'markitdown[all]'` (Python 3.10–3.14) before continuing.
2. Figure out what `$1` is — a single file, a folder/glob, or an http(s) URL.
3. Convert:
   - **Single file / URL:** run `markitdown "$1" -o <output>`. If `$2` is given, use it as the output file. Otherwise write the `.md` next to a local source (same base name) or to the current directory for a URL.
   - **Folder or glob:** convert each supported file, keeping base names. If `$2` is a directory, write outputs there (create it first); otherwise write each `.md` beside its source.
4. Report which files were written and where. Only print the Markdown itself if it is short or the user asked to see it.

If anything is ambiguous (which files, where outputs should go, a missing format extra), ask before running. For richer handling, follow the `convert-to-markdown` skill.
