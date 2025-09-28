# Repository Guidelines

## Project Structure & Module Organization
- `moat-chrome/` contains the extension: `content_script.js` injects the sidebar, `popup.js` drives the browser action, `utils/` holds shared helpers (TaskStore, MarkdownGenerator, legacy migrator), and `tests/` stores the Jest integration suite.
- `moat-watcher.js` is the CLI bridge that reads `.moat/.moat-stream.jsonl` from a connected project and formats Cursor-ready prompts; it is surfaced through `npm run watch`.
- `demo/` provides a deliberately simple HTML/CSS/JS app for manual QA, matching the selectors used in automated tests.
- `run-demo.sh` wraps the Python dev server started by `npm run demo`; keep both paths aligned when tweaking demo behaviour.

## Build, Test, and Development Commands
- `npm install` — install watcher tooling and Jest dependencies.
- `npm run watch` — stream new annotations and copy prompts; run from the target project that Moat is writing to.
- `npm run demo` or `./run-demo.sh` — serve `demo/` on `http://localhost:8080` for extension smoke testing.
- `npx jest moat-chrome/tests/integration.test.js --runInBand` — run the integration regression suite in JSDOM; add `--watch` while iterating.

## Coding Style & Naming Conventions
- Use 2-space indentation across JavaScript files, `camelCase` for variables/functions, and `PascalCase` for classes (see `utils/taskStore.js`).
- Keep filenames descriptive of the UI surface (`moat.js`, `popup.html`) and mirror existing kebab-case selectors in `moat.css` when adding styles.
- Prefer focused IIFEs or modules with explicit exports; add concise comments only when control flow is non-obvious.

## Testing Guidelines
- Store feature tests in `moat-chrome/tests/` with the `.test.js` suffix so Jest auto-discovers them.
- Reuse the provided MockFileHandle/MockDirectoryHandle utilities when interacting with the File System Access API to keep tests deterministic.
- Extend scenario-based tests (e.g., the 5.x series) when guarding performance budgets or migration behaviour.

## Commit & Pull Request Guidelines
- Write commits in imperative mood (`extension: guard checkbox sync`) and limit subject lines to ~72 characters; squash unrelated changes.
- PRs should reference linked issues, call out manual verification steps (`npm run watch`, `npx jest`), and include screenshots or short clips for UI-visible updates.
- Highlight `.moat` data shape changes or manifest permission updates in the PR body to aid downstream automation.

## Security & Configuration Tips
- `.moat/` paths often contain partner project data; keep them out of version control and sanitise examples before sharing.
- Limit `manifest.json` host permissions to the minimum required (typically localhost during development) unless a feature explicitly needs broader access.
