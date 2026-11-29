# Browser testing skill

Guidance for checking rendered pages (title, DOM, console errors, failed requests).

## When to use

- Verifying rendered docs, navigation, or sidebar after content/config changes.
- Catching console errors, page errors, and failed requests.

## Choosing the tool

1. **Single smoke test or one-off check (default):** drive the browser directly, with no script.
   - Try the Chrome DevTools MCP tools first (`navigate_page`, `take_snapshot`, `list_console_messages`, ...).
   - If they are unavailable, use the Playwright browser tools (`playwright-browser_*`).
2. **Long-term repeatable test, or a long session that keeps repeating the same check:** write a `playwright-core` script with local Chrome.
   - Use this only when the user asks to keep a repeatable test command, or when the user keeps sending new instructions and the same behavior must be re-checked until the conversation ends.

## Script workflow

1. Start the site with `yarn dev` (or `yarn build && yarn preview`).
2. Run the example: `node .github/skills/browser-testing/inspect.example.mjs <URL>` (or copy it to `tmp/` and adapt).
3. Delete any adapted copy in `tmp/` when finished, unless the user asked to keep it.

## Notes

- `channel: 'chrome'` uses the installed Chrome; no browser download needed.
- Extend the example (screenshots, `page.locator(...)`, `page.evaluate(...)`) in a `tmp/` copy, not in place, unless the change is generally reusable.
