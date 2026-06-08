# Skills

Project-specific Codex skills live in `codex/skills`.

## checklist-generator

Purpose:

- Generate or update implementation checklists.
- Use architecture, product plan, pipeline, routing, checklist, current code, and GitHub issues.

Main references:

- `docs/product-plan.md`
- `docs/Architecture.md`
- `docs/pipeline.md`
- `docs/routing.md`
- `docs/checklist.md`

## github-issue-publisher

Purpose:

- Convert checklist items into GitHub issue drafts.
- Keep `docs/checklist.md` issue numbers aligned after issue creation.

Constraint:

- The skill does not write to GitHub directly.
- Use GitHub MCP or `gh` for actual issue creation.

## coding-rules-checker

Purpose:

- Review changed code before commit or during review.

Checks:

- directory boundaries
- route constant consistency
- pipeline consistency
- validation
- error handling
- readability
- comments
- duplicated constants or types
- frontend CSS Modules
- backend secret handling
