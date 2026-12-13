# Changelog

All notable changes to this plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-13

### Added
- **MCP server** (`.mcp.json`): runs Microsoft's official `markitdown-mcp` over
  STDIO, exposing a `convert_to_markdown(uri)` tool for `http`/`https`/`file`/`data`
  URIs that returns Markdown inline — a second, non-file-writing way to convert.

### Changed
- README now documents the two complementary paths (CLI skill/command vs. MCP
  server) and the `markitdown-mcp` dependency.

## [0.1.0] - 2026-12-13

### Added
- **`convert-to-markdown` skill**: wraps the MarkItDown CLI to convert a file,
  folder, glob, or URL to Markdown, installing the CLI on demand and writing
  `.md` files to disk.
- **`/markitdown <path-or-url> [out]` command** for one-shot conversions.
- **One-plugin marketplace manifest** (`.claude-plugin/marketplace.json`) so the
  repo can be added with `/plugin marketplace add` and installed directly.
- README with install and usage instructions.

[Unreleased]: https://github.com/longavita/markitd0wn/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/longavita/markitd0wn/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/longavita/markitd0wn/releases/tag/v0.1.0
