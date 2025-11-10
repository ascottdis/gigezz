## Copilot / AI agent instructions for this repository

Summary
- This repository currently contains no application source files (only `.gitattributes`).
- These instructions guide an AI coding agent how to quickly detect the project type, where to look for architecture and conventions, how to act when files are missing, and how to merge/update this file if it already exists.

Quick facts discovered
- Files found: `.gitattributes` only (repo appears empty).

Primary actions for the agent (first 5 steps)
1. List top-level files and common project manifests. Look for (in this order):
   - `README.md`, `package.json`, `pyproject.toml`, `requirements.txt`, `Pipfile`, `setup.py`, `go.mod`, `Cargo.toml`, `Cargo.lock`, `pom.xml`, `build.gradle`
   - `src/`, `app/`, `cmd/`, `lib/`, `server/`, `client/`, `web/`, `api/`
   - `Dockerfile`, `Makefile`, `.github/workflows/*`, `.env`, `.env.example`
   - Test folders: `tests/`, `spec/`

2. Determine language/runtime from manifests or file extensions (.js/.ts → Node, .py → Python, .go → Go, .rs → Rust, .java/.kt → JVM, .cs → .NET).

3. If no manifests are present (as in this repo), stop and ask the user a short set of clarifying questions before making code changes: what language, desired starter app (web/API/cli), preferred test framework, and whether to scaffold CI.

4. If scaffolding is requested, create minimal, idiomatic structure for the chosen language (include a README update and simple tests). Keep changes small and well-commented.

5. When modifying or adding source files, update this file to record what the agent changed and why (one-line entries).

How to reconstruct the "big picture" when sources exist
- Find runtime entrypoints (e.g., `server/index.js`, `src/main.py`, `cmd/` packages). These indicate service boundaries.
- Look for `routes`, `controllers`, `handlers`, `services`, or `use`/`app` initializations to see API ownership and data flow.
- Check `Dockerfile` and `.github/workflows` for deployment and test commands; they reveal CI/CD intents.

Project-specific conventions (heuristics for this repo)
- None detected yet. Use the following conservative defaults when asked to scaffold:
  - Source in `src/` for Python/Node/Go; tests in `tests/`.
  - Use `pytest` for Python, `npm test`/`yarn test` for Node (hook into `package.json` scripts), `go test ./...` for Go.

Common commands (PowerShell examples)
```powershell
npm ci; npm test

python -m venv .venv; .\.venv\Scripts\pip install -r requirements.txt; pytest

go test ./...
```

Integration points to check
- `.github/workflows/*` — CI job names, matrix, build/test commands.
- `Dockerfile` — runtime user, ports exposed, build targets.
- Any `*.service` or `k8s/` manifests — deployment shape.

Merge policy for this file
- If `.github/copilot-instructions.md` already exists, preserve any existing sections verbatim and append a new "AI update" section with a timestamp and short summary of changes.

When to ask the human
- If there is no manifest and the user hasn't given scaffolding instructions.
- For ambiguous architecture decisions (monorepo vs single service, language choice, CI or deployment targets).

Where to add examples
- When referencing patterns, include concrete file paths found in the repo (e.g. `src/app.py`, `package.json`, `Dockerfile`). If none exist, include a minimal example in a separate scaffold file instead of changing README.

If you make changes: write a compact commit message and update this file's "AI update" section with what you did.

-- End of agent guidance --
