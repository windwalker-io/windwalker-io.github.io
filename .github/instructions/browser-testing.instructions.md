# Browser testing instructions

## Rules

- For a single smoke test or one-off check, drive the browser directly with no script: try the Chrome DevTools MCP tools first, then the Playwright browser tools (`playwright-browser_*`) if Chrome DevTools is unavailable.
- Write a `playwright-core` script (`chromium.launch({ channel: 'chrome' })`, local Chrome, no browser download) only when:
  - the user asks to keep a long-term repeatable test command, or
  - the user is in a long session that keeps sending new instructions and the same behavior must be re-checked until the conversation ends.
- Start the site first with `yarn dev` (default `http://localhost:5173/`) or `yarn preview`, and stop only the process you started.
- Put scripts in `tmp/` (git-ignored) and run them with `node tmp/<name>.mjs <URL>`.
- **Delete every temporary script in `tmp/` once the check is finished**, unless the user asked to keep it.
- Keep a script only when it is confirmed to be reusable. Move it into `.github/skills/browser-testing/` as an example and update the skills index; never leave it in `tmp/`.
- Never bypass auth/CSRF or alter preserved data to make a check pass.

See [.github/skills/browser-testing/README.md](../skills/browser-testing/README.md) for the reusable example.
