<!-- Copilot instructions for the Theo landing page repo -->
# Copilot / AI Agent Guidance

Purpose
- Help contributors and AI agents make small, safe edits to this minimal static landing site.

Project at-a-glance
- Single-page static site: primary authoring file is `index.html` (styles and layout live inline in the <head>).
- Uses Bootstrap via CDN (head includes Bootstrap 5.3.2). No frontend framework or build pipeline detected.
- `package.json` exists but contains no dev/start scripts; repo is not currently wired to a bundler or task runner.
- `.vscode/mcp.json` contains a Context7 server configuration — treat it as sensitive and do not expose API keys.

Where to make changes
- Visual/content: edit `index.html`. Styles are declared in the top `<style>` block and use CSS variables `:root` for design tokens.
- Layout patterns to follow: `.nav`, `.hero`, `.about-inner`, `.features-grid`, `.feature-card` — copy existing markup to add new sections.
- Assets: images are referenced inline in the HTML; there is no assets pipeline.

Developer workflows (practical)
- Quick preview: open `index.html` in a browser, or serve the directory locally (examples):
  - `python3 -m http.server 8000`
  - `npx http-server . -p 8080`
  - or install `serve` and add an npm script if desired.
- If you add build tools or node scripts, update `package.json` scripts (this repo currently lacks `start`/`build`).

Conventions & patterns (do not change without reason)
- Keep design tokens in `:root` (colors, radii, shadows). Prefer updating tokens over scattering hard-coded colors.
- Reuse the `.feature-card` structure when adding features: grid layout lives in `.features-grid` and responds with CSS breakpoints already in the file.
- Header/navigation is sticky; mobile nav uses `.nav-toggle` and toggles `.nav-links.open` for visibility.

Integration & security notes
- Bootstrap is loaded from CDN — avoid changing the version unless testing across devices.
- `.vscode/mcp.json` contains an API key. NEVER print keys or commit new keys into source; if you need to modify the server config, request human approval and instruct maintainers to rotate secrets.

When to update `package.json`
- Add `scripts` only if you also add the corresponding devDependency (e.g., `serve`, `http-server`, bundler). Keep scripts explicit and minimal.

Good-first tasks for an AI
- Add a new `.feature-card` inside the `.features-grid` following the existing structure and copy style approach.
- Make a small responsive tweak: adjust the grid breakpoints or spacing variables in `:root` and test via local server.
- Extract repeated inline styles into a new small CSS block only when it clearly reduces duplication.

What not to do
- Do not introduce build tooling (Webpack/Vite) or scaffolding without explicit instructions — this repo is intentionally minimal.
- Do not commit secrets or modify `.vscode/mcp.json` to include API keys in plain text; flag those changes for human review.

If something is unclear or you need more context
- Ask for the preferred local preview command, CI/deploy target, and whether introducing npm scripts is allowed.

Please review and tell me any missing project details to improve these instructions.
