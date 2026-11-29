# Skills index

This directory holds reusable operational knowledge and task-oriented guidance for future AI sessions and contributors.

## Scope

- build and validation workflows
- content conventions for docs changes
- reusable task and prompt templates

## Organization

- `build/`: commands and validation workflow
- `browser-testing/`: inspecting rendered pages; single smoke tests use Chrome DevTools MCP first, then Playwright browser tools; scripts with `playwright-core` only for long-term or long-session repeated tests (includes a reusable example script)
- `source-lookup/`: locating the host app and framework source, and verifying APIs against it
- `content/`: writing and documentation conventions
- `templates/`: task/document starter templates

## Maintenance

Add a new category only when it represents a distinct operational concern, and keep this index updated when the category list changes.
