# Number & Date Formatter (Intl Toolkit)

Use the **bubble-plugin-development** skill for the shared workflow (Pled, Buildprint branching, remote sync, and verifying against the real Bubble UI).

## Plugin-specific facts

- Plugin ID: `1673553861533x570046010089013250` (stored in `.plugin_id`).
- Elements under `src/elements/`: `number-formatter-AAC` and `date-formatter-ABG`. Both run directly against browser-native `Intl` with no external runtime bundle (`lib/index.js` and element `headers.html` are empty; `lib/package.json` is an unused template placeholder).
- Dev app: `tiptap-plugin`. Develop and verify plugin changes here on a feature branch. Buildprint profile `ricowtf`: run every command as `BUILDPRINT_PROFILE=ricowtf buildprint ...`.
- Public demo page: `nocode-to-knowcode` (`/version-test/formatter`). Buildprint cannot access this app (Bubble free plan); update it via Bubble's official MCP or the Bubble editor (see `bubble-plugin-development`'s "Public demo pages").
- Secret: `BUBBLE_COOKIE` environment variable (keep out of Git).

## Testing & Verification

Use the Node version in `.node-version`:

- Install deps: `npm ci`
- Run full local suite: `npm test` (runs `npm run test:contract` then `npm run test:browser` with Playwright across Chromium, Firefox, and WebKit). See `tests/README.md` for harness coverage and limits.
- Verify real Bubble UI behavior on the `tiptap-plugin` branch preview URL using T3's `preview_*` tools first, or `agent-browser` through `browserq` outside T3.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues. Before ticket operations, read `docs/agents/issue-tracker.md`.

### Triage labels

Use the five default triage labels. Before triaging, read `docs/agents/triage-labels.md`.

### Domain docs

This repo uses a single-context layout. Before exploring the codebase, read `docs/agents/domain.md`.
