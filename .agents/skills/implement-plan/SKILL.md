---
name: implement-plan
description: >-
  Implement a Pager plan from this plan repository across the linked pager-backend and
  pager-frontend repositories, preserving unrelated work and verifying the local implementation
  loop. Use when asked to implement a plan, implement as the plan, or carry out a plan. Accept an
  optional plan file (or exact file name) followed by an optional branch; omitted plan means the
  plan created in the current session, and omitted branch means each repository's current branch.
  Supports Codex and Claude Code.
---

# Implement a Pager Plan

Implement the selected plan as the governing contract. This skill is repository-local: work only
in this plan repository and the implementation repositories reachable through
`source/pager-backend` and `source/pager-frontend`. Do not search for or modify unrelated
repositories.

## Reference documentation boundary

Reference documentation under `doc/` (API, backend-error, permission, security, spec, and Tech Noun
docs) is synchronized in a separate task the user explicitly requests. Do not create, update, or
delete those docs while implementing. Existing reference docs may be read for context; verify
changeable contracts against the owning code and the selected plan.

## Invocation

Accept zero, one, or two positional arguments:

```text
[plan-file | exact-file-name] [branch]
```

Examples:

```text
/implement-plan
/implement-plan plan/release/1.0/article-schedule.md
/implement-plan article-schedule-fe.md feature/article-schedule
```

Interpret the arguments as follows:

- With no plan argument, select the plan created or explicitly identified in the current
  conversation. Use conversation evidence plus the current worktree; never choose by modification
  time, Git recency, or directory order. If more than one unrelated plan is plausible, stop and ask.
- Resolve a path relative to this repository and require it to exist under `plan/`. For a bare file
  name, search `plan/` for an exact basename and require exactly one match.
- Pager uses flat feature files, not OA/VRBYJ numbered feature folders. For a backend plan, also
  read its frontend counterpart (`<feature>-fe.md` / `-frontend.md`) and vice versa; implement both
  when the user names the feature rather than a single side. For a multi-step umbrella
  (`<feature>.md` + `<feature>-step<N>.md`), read the umbrella and implement only the steps the user
  selected, or the next unfinished step in its status table when none is named.
- A PoC under `plan/poc/` is implementable only when it explicitly proposes implementation.
- Never implement a plan from an already released version as new work; a later decision needs a
  superseding plan in the in-progress release (see `CLAUDE.md`). Parked plans in
  `plan/release/feature/` are implementable only when the user selects them.
- With no branch argument, keep each affected repository on its current branch. Do not create,
  switch, rename, or rebase a branch.
- With a branch argument, validate it with `git check-ref-format --branch <branch>` and use it in
  every affected repository. Switch to an existing local branch, use an existing `origin/<branch>`
  without fetching, or create the local branch from the current `HEAD` only when the worktree can be
  switched safely. Never force-switch, reset, stash, or discard changes.
- Reject extra arguments. Do not interpret a branch-looking first argument as a plan.

## Establish the contract

Before editing any implementation repository:

1. Read this repository's `CLAUDE.md` (and `AGENTS.md` if present) completely, plus each affected
   code repository's `CLAUDE.md` / `AGENTS.md`. Apply the stricter applicable rule.
2. Read the selected plan completely, its companion BE/FE plan, the umbrella when it is a step, and
   referenced shared docs such as `plan/common/template-tags.md`.
3. Resolve the `source/*` symlinks and work in the real checkouts only through those links.
4. Reconcile the plan with the actual modules, controllers, entities, DAOs, `UserPermission`
   values, `PagerErrorMessage` codes, routes, and `src/api/` modules. Honor existing field names
   verbatim, including misspellings. Record any impossible or contradictory plan detail before
   choosing a compatible implementation.
5. Survey every in-scope repository in one read-only pass: resolved path, branch, `HEAD`, status,
   staged and unstaged diffs, untracked files, and interrupted Git operations. Treat all existing
   changes as protected; do not overwrite or absorb them.

Pager plans carry no lifecycle emoji or status command. Do not invent one. When the plan is an
umbrella with a step-status table, update only the row(s) for the implemented step(s) at the end, and
only to the state the verification actually supports.

## Implement narrowly

Implement only the selected plan and its required cross-unit contracts. Keep plan documents and
application code in their owning repositories.

- **Backend** (`source/pager-backend`): implement entities and migration-relevant mapping in
  `domain`, then DAOs/repositories, services, errors, and finally `app/cms` controllers and request
  DTOs (package `com.xwkj.cms`) or `app/consumer` listeners (package `com.xwkj.pager`). Every new CMS
  endpoint carries `@Permitted(UserPermission.X)` and an `@Operation` summary, as the plan specifies.
  Deployment-flow changes cover the RabbitMQ message, consumer handling, precompilation, and OSS
  output together. Do not create a migration file; the SQL lives in the BE plan.
- **Frontend** (`source/pager-frontend`): add or update API functions in `src/api/` using the shared
  axios instance (`src/utils/request.js`), routes in `src/router/index.js` (`constantRoutes` /
  `asyncRoutes`), views under `src/views/`, and both `zh` and `en` strings in `src/i18n/`. Cover the
  loading, empty, error, and permission states the plan describes.
- **OpenAPI client:** if `make openapi` (or another documented generator) exists in the frontend
  repository, regenerate from the running local API and never hand-edit generated files. If none
  exists — the current baseline uses hand-written `src/api/*.js` modules — implement the API module
  by hand against the backend contract, and report that the plan's `make openapi` prerequisite has
  no target. Do not add generator tooling unless the plan owns it.

Preserve unrelated dirty work even when a file contains both topics. If a mixed file cannot be
separated safely, stop editing that file and report the exact ambiguity. Never commit, push, open a
PR, build or push Docker images, run CI targets, deploy, or touch staging/production databases, OSS
buckets, RabbitMQ, or CDN resources unless the user separately authorizes that action.

## Run the local verification loop

Run applicable checks yourself without pausing for approval to start, stop, or restart local
services; do not hand these steps back as unfinished work. This plan repository has no application
build or test suite.

1. **Infrastructure.** Start local RabbitMQ with `docker-compose up -d` in `source/pager-backend`
   when the API or consumer needs it. The default profile's MySQL is configured in
   `application-domain.yml`; confirm it is the development database before any write.
2. **Schema.** Hibernate DDL auto-update applies additive mapping changes at startup. For plan SQL it
   cannot express (backfills, index/constraint changes, drops, renames), extract the BE plan's
   embedded SQL to `/tmp/<feature>.sql`, check the existing schema first, and apply it to the
   development database only. Never repeat already-applied destructive DDL. Report the resulting
   schema state.
3. **Backend.** Run focused tests and `./gradlew build` (or at least the affected modules' compile and
   `test` tasks). Restart the CMS API with `./gradlew :app:cms:bootRun` (default profile, port 8080)
   and wait for `http://localhost:8080/swagger/v3/api-docs` to return 200; confirm new or changed
   operations appear there. Start `./gradlew :app:consumer:bootRun` (port 8081) when the plan touches
   the deployment flow. Stop an existing instance you started earlier before restarting; do not kill
   unrelated processes you did not start without confirming they are a stale Pager instance.
4. **Frontend.** Regenerate the client if a generator exists (see above). Run `npm run lint` and a
   compile build (`npm run build:staging`; the output is a local check, not a deployment). Restart
   `npm run serve` (dev port `devPort` in `src/config/cli.config.js`, currently 9000) and confirm it
   compiles and serves. `.env.development` points at the remote `beta-api.pagercms.com`; to exercise
   the local API, override `VUE_APP_BASE_API` for the process (environment variable or an untracked
   `.env.development.local`) to `http://localhost:8080` rather than editing tracked env files. Never
   perform mutating actions against the remote beta/production API.
5. **Contract and diff review.** Compare `/swagger/v3/api-docs` against the plan's endpoints, DTOs,
   permissions, and errors; inspect each repository's diff; run `git diff --check`.

Use authenticated browser verification only when local credentials and fixtures are available. If a
required check fails, preserve the exact failure output and continue only with independent checks. A
compile or lint pass is not acceptance: do not claim browser, authenticated end-to-end, deployed,
OSS/CDN, or production acceptance from static or local evidence.

## Finish and report

Stop any local services you started unless the user wants them left running, then re-check every
affected repository's status and branch. Report:

- the resolved plan(s) and repositories changed;
- the branch used in each repository;
- files and contracts changed, including API modules, routes, i18n keys, and local schema state;
- checks that passed and checks that failed, with the relevant failure output;
- plan details that contradicted the source or tooling (for example a missing `make openapi`
  target), and the compatible choice made;
- acceptance boundaries that remain unverified;
- unrelated dirty or staged work preserved.

Leave all changes uncommitted unless the user explicitly asks for a commit.
