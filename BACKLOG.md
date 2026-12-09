# Backlog

## Enforce a linter and Prettier in `just ci` and CI (size 3)

Every project must enforce a linter and Prettier in CI. This repo has linters but no formatter check and no Prettier.

What is missing, verified against `justfile`, `.github/workflows/ci.yaml`, `ruff.toml` and the tree on `main`:
- Linters are present: yamllint, shellcheck and `ruff check` (rules E, F, W, B, I) run in both `just ci` (the `lint` recipe) and the Lint job. Hadolint and the HA add-on linter run in CI only.
- No `ruff format --check` in either place, so Python formatting is unenforced. `ruff.toml` sets `line-length` but nothing checks it.
- No Prettier: no `.prettierrc`, no `package.json`, no CI step, no `just` recipe.
- Prettier does not check Python or shell. Here it would cover Markdown (README, CONTRIBUTING, DOCS, CHANGELOG, docs/), YAML and JSON. Ruff covers Python (lint plus format) and shellcheck covers shell.
- The gap as first described is correct. One extra drift: the `justfile` shellcheck lists more scripts than the CI step does.

Done when:
- `just ci` fails on a deliberate `ruff check` error, on a deliberately mis-formatted Python file (`ruff format --check`) and on a deliberately mis-formatted Markdown, YAML or JSON file (`prettier --check`).
- The Lint job in `ci.yaml` runs the same commands, with Prettier and ruff pinned as ruff already is, and fails on the same three cases.
- The existing tree is formatted once so the new checks start green; that churn may need its own PR, and the first slice is the check wiring plus the one-off format.

Not established:
- How many of the roughly 22 Markdown, YAML and JSON files Prettier would change, or how many Python files `ruff format` would change. Neither was run.
- Whether Prettier's Markdown rules clash with the repo's one-line-per-paragraph and comment-length rules, or with `.yamllint`.
- How to run Prettier without adding a `package.json` (for example pinned `npx`), and the CI action to use.
