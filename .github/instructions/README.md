# Development instructions

## Index

- [instruction.instructions.md](./instruction.instructions.md): routing rules for deciding whether content belongs in `instructions`, `skills`, `docs`, or `prompts`.
- [browser-testing.instructions.md](./browser-testing.instructions.md): how to inspect pages (Chrome DevTools MCP or Playwright tools for smoke tests; `playwright-core` scripts only for long-term or long-session repeated tests); temporary scripts in `tmp/` must be deleted afterwards, reusable ones go to skills.
- [documentation-style.instructions.md](./documentation-style.instructions.md): public English docs only, verify against current code, no internal material or images by default.
- [llms-output.instructions.md](./llms-output.instructions.md): mandatory verification rules for the `llms.txt`, `.md` export, and skills zip; the code map is in [docs/architecture/llms-output.md](../docs/architecture/llms-output.md).
