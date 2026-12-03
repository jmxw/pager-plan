---
name: write-plan
description: >-
  Write an implementation-ready Pager plan grounded in the linked backend and frontend source.
  Use when asked to write, draft, create, or add an implementation plan. Accept an optional
  release version before the requirements; otherwise resolve the current in-progress release.
  Planning only. Supports Codex and Claude Code, including multi-agent source investigation.
---

# Write a Pager Plan

Create an implementation-ready plan using the same planning-only workflow as OA, adapted to
Pager's existing file layout. Read applicable `AGENTS.md`, `CLAUDE.md`, and relevant `rules/`
conventions before authoring. Apply instruction precedence normally. Preserve unrelated staged,
unstaged, and untracked work.

## Reference documentation boundary

Reference documentation under `doc/` is synchronized in a separate task explicitly requested by
the user. Do not create, update, or delete API, backend-error, permission, security, spec, or
Tech Noun docs while planning. Read existing references for context and verify changeable
contracts against owning code. Pending reference-doc synchronization does not block readiness.
Plan documents, plan-local design artifacts, and applicable plan-index entries remain in scope.

## Resolve the target

Accept `[version] <requirements>`. Require non-empty requirements.

- An explicitly selected release takes precedence. Otherwise inspect repository release evidence
  and conversation context to identify the current in-progress release. Numeric order alone does
  not prove a release is unshipped. Ask only if the target or next version cannot be determined.
- Never edit an already-released version's plans; create a superseding plan in the in-progress
  release and link the historical plan. Do not silently choose a version bump.
- `plan/release/feature/` is a parking lot, used only when the user requests an unassigned plan.
  Leave unrelated parked plans alone.
- Pager uses flat feature files, not OA numbered feature directories. Do not allocate release IDs,
  introduce lifecycle emoji, or invent status commands or release-index schemas.
- Inspect the target directory before choosing a feature slug. Avoid overwriting an existing plan
  unless the user is asking to revise that plan. Recheck collisions before writing when other
  agents may be working concurrently.

## Establish the source contract

Resolve `source/pager-backend` and `source/pager-frontend`, then inspect relevant owning code
before naming modules, files, endpoints, DTOs, permissions, errors, or generated-client changes.
Read each affected checkout's applicable instructions. Record relevant HEADs and dirty-file
evidence; working-tree source may differ from HEAD. Missing evidence is unverified, not invented.

- Backend: verify `domain`, `app/cms`, `app/consumer`, and `lib/oss` as relevant. CMS endpoints
  specify `@Permitted(UserPermission.X)` and an `@Operation` summary. Preserve actual field names,
  including misspellings. Trace deployment changes through durable state, RabbitMQ, consumer,
  template rendering, OSS/CDN, and visible completion or failure.
- Frontend: verify actual routes, API modules, views, state management, and `zh`/`en` translations.
  Check whether `make openapi` or another generator actually exists before prescribing it; the
  existing source may use handwritten `src/api/` modules. Do not invent generator tooling.
- Link shared template behavior to `plan/common/template-tags.md` and verify the implementation.
  Resolve material contradictions and ask only for decisions the evidence cannot supply.
- For OA links, use the local `oa` CLI with `--json` first, then CLI MCP tools when necessary,
  following the applicable OA access instructions.

## Multi-agent operation

The same skill is used by Codex and Claude Code. Use the host's native delegation when available
and useful to investigate independent backend, frontend, or cross-unit contracts. No particular
model or external reviewer is required. Without delegation, perform the same investigation
sequentially and report any material evidence limitation.

The coordinating agent owns the target selection, shared contract, final plan, and index edits.
Give investigators the requirements, exact source paths, applicable instructions, and a bounded
read-only assignment. Ask for file-backed findings, proposed changes, dependencies, and unresolved
decisions. Do not let multiple agents edit the same plan or allocate names independently.
Reconcile backend/frontend findings against source before writing; a delegated claim is not
verification by itself. Do not invoke external reviewer CLIs or create user-owned chats merely
because multiple agents are supported. A formal independent readiness review is a separate
`review-plan` task when requested.

## Create the plan

Use `plan/release/<version>/` and match the existing suffix style when extending a feature:

- Backend: `<feature>.md` or `<feature>-be.md`.
- Frontend: `<feature>-fe.md`; keep backend and frontend in separate files.
- Multi-step features: an umbrella `<feature>.md` plus `<feature>-step<N>.md` children in
  implementation order. Keep architecture, shared data model, dependencies, and a step-status
  table in the umbrella; initialize new steps as planned without claiming implementation.
- Embed migration SQL in the backend plan, never in a separate `.sql` file.
- Keep feature-specific design artifacts beside their owning plan in a feature-specific asset
  directory, rather than mixing unrelated artifacts at the release root.

Keep plans English, including headings, prose, tables, diagram narration, and code comments.
Chinese is reserved for literal on-screen UI copy. Use clickable relative links between plans
and root-absolute `/source/pager-backend/...` or `/source/pager-frontend/...` code links.

Cover goal, scope/non-goals, existing behavior, proposed contracts, concrete module/file changes,
implementation order, and acceptance checks. Include only key snippets, not full implementations.
Specify payloads, validation, permissions, errors, state transitions, retry/idempotency, concurrency,
and recovery where touched. Data changes explain existing-data migration, rollout order, and
rollback limits. Hibernate auto-update alone does not prove migration safety.

Frontend plans cover loading, empty, error, permission, and responsive states as relevant. Follow
Pager's PlantUML Salt convention for plan wireframes and Mermaid for flow/sequence/state diagrams;
read the `design-ui` skill when comparable editable SVG alternatives are requested. Place each
wireframe with the prose for its screen/state, not in a detached gallery or duplicated umbrella.
Check that all described UI states have the necessary wireframe coverage.

Name meaningful local checks and manual/browser acceptance where needed. Distinguish static
source evidence, local tests, authenticated E2E, deployed runtime, and human acceptance. Planning
does not authorize running application builds, starting services, or performing acceptance writes.

## Index and final checks

Update an existing release README/index only if its established format calls for a plan entry.
Keep links and companion/umbrella references consistent. Do not create OA's `Execution status`
column or rewrite release notes as part of planning. Preserve existing release-notes content.

Inspect the scoped diff, verify local links and referenced source paths, and scan Chinese text to
confirm every occurrence is literal UI copy. Reconcile cross-unit contracts and implementation
order. Record unresolved material decisions explicitly; do not claim readiness while they remain.

## Boundary and report

Planning only: do not edit application code, generated clients, schemas, infrastructure, or
reference docs; commit, push, deploy, or perform remote writes. Do not change existing execution
status or mark the plan implemented. Leave changes uncommitted unless explicitly asked.

Report the selected release, created files and plan shape, index changes if any, sources consulted,
and unresolved decisions. Mention delegated investigation only when used and materially relevant.
