# Agent Workflow

This page defines the current agent workflow for SoundCluster.

## Source Documents

Agents should use these local repository documents first:

- `docs/agents.md`
- `docs/Architecture.md`
- `docs/product-plan.md`
- `docs/pipeline.md`
- `docs/routing.md`
- `docs/checklist.md`
- `docs/design.md`

## Required Work Order

```text
1. Check git status
2. Read relevant docs
3. Inspect current source files
4. Implement the smallest scoped change
5. Run relevant validation
6. Commit with reflective commit format
7. Push when requested
8. Report files, changes, validation, and risks
```

## Coding Rules

- Keep frontend styles in CSS Modules.
- Keep R3F code under `client/src/canvas`.
- Keep React HUD code under `client/src/components`.
- Keep backend route bindings under `server/src/routes`.
- Keep backend orchestration under `server/src/controllers` and `server/src/services`.
- Keep shared route constants and payload types under `shared`.
- Do not expose Gemini keys, DB credentials, or external API secrets to the frontend.
- Use actual route constants from `shared/constants`.
- Do not introduce Spotify references unless the product intentionally migrates providers.

## Commit Format

```text
<type>: #<issue> <title>

- 확인내용: <implemented facts, validation, impact>
```

Allowed types:

```text
feat
fix
refactor
docs
test
build
chore
```

## Project Skills

### checklist-generator

Use when generating the next implementation checklist.

Inputs:

- product plan
- architecture
- pipeline
- routing
- checklist
- current source state
- GitHub issues when requested

### github-issue-publisher

Use when publishing checklist items as GitHub issues.

Constraint:

- The skill prepares issue content.
- GitHub MCP or `gh` performs actual GitHub writes.

### coding-rules-checker

Use before committing code or during review.

Checks:

- directory boundaries
- validation and error handling
- route constant consistency
- data pipeline consistency
- duplicated values
- comments
- readability
- secret handling
