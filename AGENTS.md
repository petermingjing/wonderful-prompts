# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** containing curated Chinese ChatGPT prompts in Markdown. There is no application code, build system, or automated tests.

### Repository structure

- `README.md` — Main content file with all curated prompts
- `examples/` — Example Markdown files showing prompt usage patterns
- `imgs/` — Screenshot images demonstrating prompt results
- `files/` — Supplementary files (e.g. Midjourney dictionary PDF)

### Development tools

- **Lint**: `markdownlint-cli2 "**/*.md"` — runs Markdown style checks on all `.md` files. Note: the existing Markdown files have many pre-existing lint warnings (768+); these are not regressions.
- **Preview**: To preview Markdown as rendered HTML, run `python3 /tmp/serve_md.py` (creates a server on port 8080 that renders `.md` files). Alternatively, view files directly on GitHub or in any Markdown editor.

### Notes

- No package manager or dependency files exist — there is nothing to install.
- All content is in Chinese (Simplified). The prompts are designed for use with ChatGPT and similar LLMs.
- Contributions are made by editing Markdown files directly. Use `examples/base.md` as a template for new prompt examples.
