# AGENTS.md

## Repo Shape
- This repo is a documentation knowledge base, not an application repository. The meaningful content is Markdown under `docs/`, `biblioteca/`, and `pruebas/`.
- `docs/` contains the main narrative documents about AI assistants, prompt design, model usage, and VS Code extension capabilities.
- `biblioteca/` is a reusable prompt library grouped by topic: `01` reusable prompts, `02` debugging, `03` refactoring, `04` architecture, `05` documentation, `06` troubleshooting.
- `pruebas/` holds validation evidence for VS Code extensions plus screenshots; `pruebas/test-copilot.js` is only a tiny demo file used in those validation docs.

## Verified Tooling Reality
- There is no `package.json`, lockfile, CI workflow, lint config, formatter config, or test runner config in this repo. Do not invent `npm`, `pnpm`, lint, typecheck, or test commands.
- `.qodo/agents/` and `.qodo/workflows/` exist but are currently empty; there is no active repo-local Qodo workflow/config to maintain.

## Editing Conventions
- The repository content is written in Spanish. Keep new prose in Spanish unless a file is already intentionally using English terms.
- Preserve the existing document style: long-form explanatory Markdown with clear `##` sections, short intro/conclusion blocks, and practical examples/templates where relevant.
- When editing validation docs in `pruebas/`, keep screenshot links relative to that directory, e.g. `./screenshots/<file>.png`.

## Path Gotchas
- The file `biblioteca/06-prompts-toubleshooting.md` is intentionally present with the current `toubleshooting` spelling in its filename. Use the real path exactly unless you are intentionally doing a repo-wide rename.
- Root `README.md`, `docs/README.md`, and `biblioteca/README.md` currently provide little or no guidance; rely on the actual Markdown content files instead.

## How To Verify Changes
- Verification here is mostly manual: check Markdown structure, heading consistency, relative links, and image paths.
- If you change prompt-library organization or cross-file references, search for the affected filename/path strings and update all references in the Markdown set.
