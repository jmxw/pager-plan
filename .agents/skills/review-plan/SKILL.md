---
name: review-plan
description: Review a Pager implementation plan for readiness through an independent reviewer. Accepts an optional Codex or Claude reviewer and a document path or exact file name, or uses the unique plan identified in the current conversation. Returns an evidence-backed verdict without implementing or editing the plan.
---

# Review Plan

Review the plan as the contract another agent must implement. Decide whether implementation can
proceed without inventing material product, data, security, or deployment decisions.

The review is read-only: do not edit plans, indexes, reference docs, code, generated clients,
schemas, or infrastructure; do not start services, publish, or deploy. Repairing or implementing
findings requires separate authority. Preserve unrelated staged, unstaged, and untracked work.
Keep temporary review artifacts outside the repositories and remove them afterward.

Read applicable `AGENTS.md`, `CLAUDE.md`, and relevant `rules/` conventions. Apply instruction
precedence normally; flag material conflicts rather than inventing a project convention. Released
plans are immutable history: recommend a superseding plan in the in-progress release.

## Invocation and target

```text
$review-plan [codex | claude] [<document-path | exact-file-name>]
```

- An explicit target takes precedence. With no target, use only the unique plan created or
  explicitly identified for review in the current conversation. Otherwise request a path or exact
  file name. Never choose by modification time, Git recency, or directory order.
- Resolve paths relative to the invoking working directory. For a bare file name, try that
  directory first, then search `plan/` for an exact basename. Require exactly one match.
- Pager uses flat feature files rather than OA/VRBYJ numbered feature directories. Do not invent
  a plan-ID resolver or lifecycle command. Follow the actual layout if it evolves.
- Read companion backend/frontend plans and direct prerequisites as evidence. For a feature
  umbrella or feature-folder README, include its direct child plans and numbered steps in scope.
  Do not expand a feature review to the entire release.
- A PoC under `plan/poc/` is an investigation unless it explicitly proposes implementation.
  Judge its decision evidence and next step without imposing a production contract on exploration.

## Independent reviewer

The invoking agent coordinates; a fresh independent agent performs the evidence review. Do not
replace an unavailable independent reviewer with self-review.

- With no reviewer token, inherit the invoking agent's model/configuration without an override.
- `codex` and `claude` select the reviewer, case-insensitively. Naming the invoking agent's own
  kind still requires a fresh independent reviewer. Prefer native delegation when available.
- Supply this skill, applicable repository instructions, exact target and frozen evidence boundary,
  and resolved source checkouts. Do not seed findings or a proposed verdict. Request read-only
  inspection and the report below.
- An explicit named-reviewer invocation requests sharing the selected plan, direct prerequisites,
  and minimum necessary source evidence with that reviewer for this review. Exclude credentials,
  secrets, `.env` contents, personal data, and unrelated material. This does not authorize writes
  or override platform approval controls.
- If native delegation cannot invoke the selected reviewer, resolve its CLI with `command -v`.
  Use direct non-interactive `claude -p` or `codex exec` with a read-only sandbox. Inspect installed
  CLI help for supported options; restrict tools to read-only access, disable session persistence
  where supported, and close stdin unless supplying the prompt there. Do not hard-code executable
  paths or silently substitute reviewers/models.
- Keep prompts/reports in a private temporary directory. Require successful exit and a non-empty
  report. If Claude cannot access credentials, use payload-free `claude auth status` before
  concluding login is missing. Use only normal command-tool approval when a permitted diagnostic
  needs escalation. Never automate a GUI terminal or print/copy tokens as a fallback.
- If the reviewer cannot run or inspect necessary evidence, report that limitation. If automatic
  approval review rejects an action, state the rejected action and reason; do not bypass the gate.

## Evidence boundary

Record exact documents, release/feature, repository HEADs, and relevant working-tree changes.
Freeze the target commit or diff, including untracked target documents when relevant; HEAD alone
does not identify dirty-file evidence. Resolve `source/pager-backend` and `source/pager-frontend`
before inspecting their owning code. Recheck affected findings if reviewed files change.

Read the whole target, companion/umbrella plans, referenced APIs, errors, permissions, Tech Nouns,
schemas, and available release notes. Trace changeable contracts to owning source. Label intended
behavior as proposed, not existing. Missing source is **unverified**, not automatically **wrong**;
it prevents readiness only when implementation cannot proceed safely without that evidence.

Pager holds specifications; application checks belong to the linked repositories. Do not run
application builds/tests just to review a plan or treat MkDocs success as implementation acceptance.
Read existing tests and commands when useful. Use OA MCP first for referenced OA resources.

## Review dimensions

Always check the first three; assess the other dimensions when touched.

1. **Scope and ownership.** Goal, non-goals, affected units, prerequisites, and implementation
   order are clear. Backend/frontend plans remain separate; umbrella steps agree. Establish
   release history from evidence rather than assuming a version shipped.
2. **Source fidelity.** Verify modules, files, fields (including existing misspellings), permissions,
   errors, and terminology against source. The baseline is Kotlin/Spring Boot `domain`, `app/cms`,
   `app/consumer`, `lib/oss`, and Vue 3/Vuex/Vue Router; verify actual paths and current stack.
3. **Executable contracts.** APIs/messages identify caller/owner, method/path or queue/key,
   payloads, validation, errors, idempotency, and compatibility. CMS endpoints specify
   `@Permitted(UserPermission.X)` and `@Operation` summaries. Check generated-client operation
   names for collisions and compatibility when backend, consumer, or frontend versions lag.
4. **State and failure.** Define states, transitions, transactions, concurrency rules,
   deduplication, timeouts, retries, cancellation/staleness, and crash recovery. Deployment retries
   explain reuse/replacement and recovery from partial publication.
5. **Data and migrations.** Explain changed tables, columns, constraints, indexes, ownership, and
   query paths. Migration SQL belongs in the backend plan and agrees with JPA mappings. Account
   for existing data, rollout order, rollback limits, retention, deletion, and OSS cleanup.
   Hibernate auto-update alone does not establish migration safety.
6. **Security and privacy.** Trace organization/project/record ownership and actual permissions.
   Check public/authenticated access, JWT boundaries, input/path validation, template execution
   and escaping, archive extraction, uploads, OSS visibility, and secret exposure where relevant.
   Client-supplied ownership alone is not authorization.
7. **End-to-end delivery.** Trace CMS request -> durable task -> RabbitMQ -> consumer -> template
   precompilation/rendering -> OSS/CDN -> visible status. Check template tags against
   `plan/common/template-tags.md` and implementation. For UI, trace endpoint -> `make openapi`
   client -> actual routes/API modules/views, including loading, empty, error, permission, and
   responsive states. Respect Chinese/English Vue I18n behavior.
8. **Operations.** Identify migrations, backend/consumer/frontend order, client regeneration,
   configuration, queue/storage/CDN changes, observability, rollback, and manual gates. The plan
   should support release notes' Database Migrations and Deployment checklist. Distinguish
   ordinary deployment from external acceptance and architectural gates.
9. **Verification.** Name checks for changed contracts and meaningful failures, with browser/manual
   checks where needed. Separate static/source evidence, local tests, authenticated E2E, deployed
   runtime, and human acceptance. A compile alone is not acceptance.

Pager plans use English prose/headings/comments; Chinese is reserved for literal UI copy. Follow
clickable plan links and root-absolute `/source/pager-backend/...` or `/source/pager-frontend/...`
code links. Check applicable authoring rules without elevating style-only issues to blockers.
Do not import OA/VRBYJ operation logs, performance-budget sections, release statuses, or reference-doc
synchronization rules unless Pager explicitly adopts them.

## Findings and report

Report only defects that change readiness: unsafe missing decisions, source contradictions, or gaps
causing material rework, compatibility/security/deployment risk, or untestable acceptance. Merge
symptoms with the same cause. **Blocker** means an unsafe unstated decision or authoritative
contradiction; **Required** means another verdict-changing correction. Report at most three decisive
findings, each with location, required change, and short evidence/risk clause. Omit optional/style
items unless a full audit is requested.

The coordinator checks returned evidence, resolves factual disagreements against source, and returns
the report in the user's language with identifiers verbatim. Subsequent reviews use a fresh reviewer
against the new snapshot. Normal output fits within 120 English words or 220 Chinese characters,
excluding paths/identifiers:

```markdown
**Ready / Revise / Not ready** — <one short reason>.

Must fix:
1. **[Blocker|Required]** `<location>` — <required change>; <decisive evidence/risk>.

Checked: <boundary only if it materially qualifies the verdict>.

Next: <one concrete action>.
```

For `Ready`, omit Must fix. Use `Revise` for bounded corrections that do not reopen design;
otherwise use `Not ready`. Keep unverified facts explicit. Supply details when asked.
Return the report without modifying or committing repository files.
