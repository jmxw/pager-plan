---
name: commit-session-topic
description: >-
  Close the current Pager conversation topic through acceptance checks, in-scope repairs, and
  scoped local commits across this plan repository and the linked pager-backend and pager-frontend
  repositories, while preserving unrelated dirty or staged work. Use when asked to commit the
  current work, commit this topic, commit related files across repos, or make topic-scoped commits.
  Accept an optional target branch; without one, commit directly on each repository's current
  branch. Never push. Supports Codex and Claude Code.
---

# Commit the Current Session Topic

Close the current conversation topic: finish its required acceptance checks, repair in-scope
defects, and create narrow local commits. A successful commit alone is not completion. Inspect all
Pager repositories, but commit a repository only when its diff contains changes attributable to this
topic.

Resolve blockers within the authorized scope; do not end at the first failed check or ask for a
failure waiver as the default next step. Honor an explicit partial-commit or read-only request;
record the remaining acceptance work without treating that limited request as full plan acceptance.

Apply this repository's `CLAUDE.md` (and `AGENTS.md` if present) plus each code repository's
`CLAUDE.md` / `AGENTS.md` before this workflow. Treat existing user changes as protected state.

## Parse the optional branch

Accept zero or one branch argument.

- With no branch, do not create, switch, rename, or rebase a branch. Commit on each related
  repository's current branch.
- With a branch, validate it with `git check-ref-format --branch <branch>`. In each repository that
  has topic changes, switch to that local branch if it exists, switch to its remote-tracking branch
  if only `origin/<branch>` exists, or create it from the current `HEAD` otherwise.
- Never fetch merely to discover the branch. Never reset, force-switch, stash, or discard changes
  to make a switch succeed. If Git cannot switch safely, leave that repository unchanged and report
  the blocker.
- Apply the same supplied branch name independently to every related repository being committed.
- Reject extra arguments.

## Discover and survey repositories

Run from the plan repository. Consider the plan repository plus every immediate `source/*` entry
that currently resolves to a Git worktree (today `source/pager-backend` and
`source/pager-frontend`). This intentionally includes any newly linked repository and skips a
missing link or a non-Git directory without initializing it. Work in the real checkouts only
through those links.

Before mutating anything, survey every candidate in one read-only pass and record:

- resolved repository path, current branch, and `HEAD`;
- `git status --short --branch`;
- unstaged and staged name-status plus full diffs;
- untracked paths;
- any active merge, rebase, cherry-pick, or revert state.

Do not start a commit in a repository with an interrupted Git operation. Report it and continue
surveying the others.

## Determine topic ownership

Build the commit set from evidence in the current conversation: files edited or generated during
the session, the governing plan, commands and tool results, and diff content that implements the
same feature or fix.

- Include only files or hunks needed for the current topic to remain coherent.
- Exclude unrelated pre-existing work, editor logs, build output (including the MkDocs `site/`
  folder), caches, local settings, credentials, secrets, `.env*` files (such as an untracked
  `.env.development.local`), state files, and scratch artifacts such as `/tmp/<feature>.sql`.
- Do not infer ownership from proximity, timestamps, a shared release folder, or a file merely
  being staged already.
- Treat generated OpenAPI client files as topic-owned only when this session regenerated them from
  the corresponding backend contract and the diff matches that contract.
- Reference docs under `doc/` belong to the topic only when the session's task was to write or
  synchronize them.
- Never include edits to an already-released plan under `plan/release/<version>/` or an unselected
  parked plan in `plan/release/feature/`; `CLAUDE.md` treats those as immutable. Report such a diff
  instead of committing it.
- If one file mixes topic and unrelated hunks, isolate only the topic hunks. If they cannot be
  separated safely, do not commit that file or repository; report the exact ambiguity instead of
  absorbing someone else's work.
- A repository with no attributable changes is `not related` for this invocation and receives no
  empty commit.

## Account for the whole plan's acceptance

Before staging, read the governing plan (and its BE/FE companion or multi-step umbrella) and the
current verification evidence. Keep a brief checklist of all required acceptance criteria, including
unfinished items beyond the files most recently edited. For each item, record passed evidence, a
failure, or an unperformed check and the concrete next action. Reuse relevant evidence when the
candidate has not invalidated it; rerun checks affected by repairs. Do not invent a plan or
plan-level checklist when the topic has no governing plan (for example, pure plan or doc authoring).

A normal invocation of this skill, or a request to commit the session's work, supplies the operator's
confirmation for the agreed topic scope unless the user explicitly withholds acceptance or limits the
request to a partial commit. Do not ask for the same confirmation again. This confirmation does not
prove unperformed checks, browser or authenticated end-to-end behavior, deployment, OSS/CDN output,
or completion of the whole plan. Perform any required local acceptance steps that remain; identify
the exact human judgment or external action when it genuinely cannot be completed with available
tools and authorization.

Applicable Pager checks, when the topic touches that repository:

- **Plan repository:** no application build or test suite. For authored plan or doc content, run the
  `CLAUDE.md` Chinese scan (`grep -nP '[\x{4e00}-\x{9fff}]' <file>`) and confirm every hit is a
  literal UI string; check that new links resolve; run `git diff --check`.
- **Backend:** focused tests plus `./gradlew build` (or at least the affected modules' compile and
  `test` tasks); when the API contract changed, confirm it at
  `http://localhost:8080/swagger/v3/api-docs` from a running `./gradlew :app:cms:bootRun`.
- **Frontend:** `npm run lint` and `npm run build:staging` as a local compile check (not a
  deployment).

Continue through the checklist until every required item is satisfied or a concrete authority or
safe-execution boundary requires user action.

## Stage and verify narrowly

Preserve pre-existing staged content that is outside the topic.

1. Select explicit paths, and use patch staging when only some hunks belong to the topic. Never use
   `git add -A`, `git add .`, or a broad directory path.
2. Prefer `git commit --only -- <explicit paths>` for whole-file topic changes when unrelated
   staged entries already exist. Do not use it for a mixed-ownership file because it commits the
   entire working-tree version of that path.
3. Immediately before committing, inspect the exact candidate with `git diff --cached` or the
   equivalent temporary commit index. Confirm every included line belongs to the topic and every
   required new file is present.
4. Run the applicable checks from the acceptance checklist. Do not invent a build for the plan
   repository. Resolve failures using the loop below before committing. A required check that still
   fails blocks that repository's commit unless the user explicitly authorized committing that known
   failure; such authorization does not make the check pass or satisfy plan acceptance.

If a hook reformats files, inspect the new diff and topic boundary again. Never bypass hooks with
`--no-verify`. Restore unrelated index state if a failed commit or hook changed it.

## Resolve blockers before finishing

For a failed check, hook, local startup, or other obstacle:

1. Inspect the actual error, logs, relevant code, test setup, and effective runtime configuration.
   Distinguish an implementation defect from an environment defect using evidence (for example a
   busy port, the wrong JDK, or a foreign service already bound to RabbitMQ's port).
2. Choose a concrete repair and perform safe local changes needed for this topic within the user's
   existing authorization. Preserve unrelated work and other agents' processes; do not broaden into
   unrelated cleanup, weaken assertions, skip required checks, or touch remote beta/production APIs,
   databases, OSS buckets, RabbitMQ, or CDN resources to obtain a green result.
3. For a failure attributed to parallel work or an unrelated baseline defect, establish that
   attribution from the diff, logs, or a baseline comparison. Record what was tested. Never waive a
   required gate, move required work to a future plan, or narrow agreed scope without the user's
   authorization.
4. Rerun the affected required checks, inspect any new diff, and repeat until the real completion
   criteria are met. Then resume narrow staging and commits.

If resolution requires a scope decision, destructive action, external mutation, or unavailable user
authority, complete the independent authorized work first. Present the cause and evidence, a
reviewable repair proposal with exact files or commands, and request approval for that specific
action. Do not finish with only a blocker report or a generic request to waive failures. Do not
disturb an interrupted Git operation, ambiguous ownership, or another agent's work to proceed.

## Plan status

Pager plans carry no lifecycle emoji, status folder, or `make` lifecycle command; do not invent one.
When the governing plan is a multi-step umbrella with a step-status table, update only the row(s) for
the step(s) this topic delivered, and only to the state the verification actually supports. Include
that edit in the plan-repository commit. Never edit a released or unselected parked plan to record
status.

## Commit per repository

Commit the related implementation repositories first (`pager-backend`, then `pager-frontend`) and
the plan repository last. Create one cohesive commit per related repository unless the session
clearly contains multiple independent changes that should remain separate.

Follow each repository's recent commit-message style (`git log --oneline -15`) and any commitlint or
hook rules. Pager repositories currently use a short, capitalized, imperative English subject with
no type or plan-ID prefix (for example `Add paging and size to navigation list`). Add a body only
when the reason or verification boundary is not obvious.

Never amend an existing commit unless the user explicitly requested an amend. Never push, open a
pull request, tag, release, deploy, or rewrite history.

## Verify and report

After every commit:

1. Capture the commit hash and subject.
2. Inspect `git show --stat --oneline HEAD` and the committed patch.
3. Run `git status --short --branch` and confirm unrelated staged, unstaged, and untracked work
   remains present and uncommitted.

Report one row per surveyed repository: repository, branch, result, and commit hash/subject when
created. Then list checks run and their actual results, skipped non-Git repositories, unresolved
blockers with the concrete proposed resolution and required approval, and unrelated changes left
untouched. Report the final acceptance checklist outcome and any step-status update. State
explicitly that nothing was pushed.
