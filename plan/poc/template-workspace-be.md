# Template Directory Mutation Correctness — Backend POC

## Status and dependency

Implementation authorized 2026-12-03 after the Copilot review corrections below; no release allocated. This narrow companion is required by the selected [tree/direct editor workspace](template-workspace-fe.md). The original planning baseline is retained below; local implementation evidence is recorded at the end. No migration or deployment is claimed. Backend HEAD `badcd88` was clean when inspected. The frontend plan records the shared working-tree baseline.

## Verified defects and scope

[TemplateService](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/TemplateService.kt) currently changes every renamed template to `TemplateType.of(extension)`, including DIRECTORY. A directory renamed to an ordinary basename becomes OTHER. Move validates directory target and same project but does not reject moving a directory to itself or its descendants, allowing a cyclic parent graph before recursive layer updates. The new tree makes these existing operations more accessible, so their correctness is a delivery prerequisite.

Rename type preservation, move structural rejection, safe recycle deletion and target-name collision validation are included. Copy remains TODO and must not be exposed. No role expansion, navigation API additions, schemas, rendering/tag changes, consumer changes or OSS/CDN operations are introduced. Existing-data repair is not inferred or performed; previously damaged trees require a separate verified repair task.

## Existing API contracts

[TemplateController](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/TemplateController.kt) remains unchanged:

| Method/path | Payload | Permission | Existing Operation summary |
|---|---|---|---|
| PATCH `/v1/template/{templateId}/rename` | `{ name: string }` | `@Permitted(UserPermission.PROJECT_DEV)` | `Rename a template.` |
| PATCH `/v1/template/{templateId}/move_to/{targetTemplateId}` | No body | `@Permitted(UserPermission.PROJECT_DEV)` | `Move a template and its children as a child of the target template.` |

Successful responses remain EmptyResponse. Business errors use the existing PagerExternalException / PagerErrorMessage mapping and common HTTP handling. No new endpoint or response property is required; generated frontend schemas remain unchanged.

## Rename contract

Within the existing transaction:

1. Load the source using the authenticated repository lookup. Keep the existing ROOT/RECYCLE_BIN rejection.
2. Preserve DIRECTORY as DIRECTORY regardless of dots or extension-like text in its new basename. For files, require TemplateType.of(new extension) to equal the current type. Reject all type changes with TemplateRenameTypeReject, including text/binary transitions and HTML/HTM transitions. No content, OSS UUID, analysis errors, errorCount or precompiled records are migrated; exact-type preservation prevents category conversion. Existing references to a renamed pathname still require manual template updates.
3. Reject a duplicate sibling name excluding the current source ID. Reuse the existing TemplateNameDuplicated error with its expected name/parent arguments; unchanged names are a no-op rather than a false duplicate.
4. Apply the same basename validity used by frontend creation: reject blank, slash/backslash and `.`/`..`. Use TemplateNameInvalid as defined below through the existing error transport and localized frontend mapping. Do not silently trim/rename stored names or invent a maximum length.
5. Save only after all checks. Preserve existing IDs, parent, child relationships and non-type metadata behavior.

## Move contract

Within the existing transaction, before saving or recursively updating layers:

- Auth-check source and target independently, retain target directory and same-project checks, and reject ROOT/RECYCLE_BIN as a source or recycle-bin as a destination through this ordinary move entry.
- Reject source==target. Walk target ancestors by ID with a visited set; reject if the source appears. Stop with a controlled structural error if an existing cycle is encountered rather than recursing indefinitely. Do not trust frontend ancestry or layer numbers as proof.
- Treat an unchanged parent as a no-op without changing update timestamps or layers. Check target sibling name conflicts before writing; reuse TemplateNameDuplicated.
- Update source and descendants to their actual new parent-relative layers. Inspect `updateChildLayer`: the current implementation recurses with the pre-save source object, so descendants must be recomputed from the saved/reparented source rather than old layer values.
- Rejection must leave the source parent, descendants and layers unchanged. A request is not automatically retried by the frontend after an ambiguous timeout.

Add the following enum entries to PagerErrorMessage (60013–60015 are unused in the inspected baseline; recheck concurrent additions before implementation). Values are application error codes, not HTTP status codes. Existing business-error transport remains unchanged.

| Entry | Code / level | Message and ordered arguments |
|---|---|---|
| TemplateMoveReject | 60013 / INFO | `Cannot move template({}) to template({}).` — source ID, target ID; reserved source/destination kind or self/descendant target |
| TemplateNameInvalid | 60014 / INFO | `Invalid template name: {}.` — proposed basename |
| TemplateTreeCorrupt | 60015 / WARN | `Template ancestry is cyclic at template({}).` — repeated node ID |

Use TemplateNameDuplicated for both rename and move conflicts. Map new codes to localized frontend feedback without printing internal ancestry details to users. Reference-document synchronization is separate.

Existing concurrency does not provide a revision/CAS contract. Prevent opposing concurrent moves from creating a cycle by serializing structural writes per project at the database level: acquire a pessimistic write lock on the owning Project row in rename, move and recycle-delete transactions, then re-read source/target and ancestry after locking. Add ProjectDao.findForTemplateMutation(projectId), using @Lock(PESSIMISTIC_WRITE) and an explicit JPQL lookup by ID, called directly from TemplateService after authenticated TemplateRepository resolution. Use a transaction and explicitly refresh source/target after acquiring the lock so the JPA persistence context cannot reuse pre-lock ancestry. Do not use an in-process mutex. Confirm project identity with authenticated lookups before locking, and never lock cross-project rows in arbitrary order. Creation/upload duplicate races remain outside this narrow fix unless a shared name invariant is changed; no claim of universal uniqueness is made. Add/change only the repository method needed for that lock. No database schema change is required.

## Recycle deletion contract (Copilot correction)

DELETE `/v1/template/{templateId}` retains PROJECT_DEV and `Move a template to recycle bin.`. Acquire the same project lock and re-read source/ancestry. Reject ROOT, RECYCLE_BIN, already recycled sources, absent or invalid project recycle-bin destinations with TemplateRecycleReject. Reject cycles before writing. Reparent the saved source and recompute every descendant layer under the same transaction, using the same cycle-guarded traversal as ordinary move. Failure rolls back the entire mutation. This endpoint does not restore or permanently delete files and never reports success when the destination is missing.

Additional errors: TemplateRenameTypeReject (60016/INFO, `Renaming template({}) cannot change its file type.`, source ID); TemplateRecycleReject (60017/INFO, `Cannot recycle template({}).`, source ID).

## Modules and order

1. Inspect [error enum](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/common/exception/PagerErrorMessage.kt), [template DAO](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/dao/TemplateDao.kt), [template repository](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/repository/TemplateRepository.kt) and [project repository](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/repository/ProjectRepository.kt); reuse existing authenticated lookups and duplicate-name checks.
2. Add the project lock lookup in `domain/.../dao/ProjectDao.kt`, called by TemplateService after authenticated source resolution, and controlled structural/basename errors, preserving existing transport behavior.
3. Correct service rename/move validation and recursive layer propagation. Do not implement the unrelated copy TODO.
4. Add service/integration regressions under `domain/src/test/` following the current test tooling and database setup. Verify locking with an actual transactional database test, not only repository mocks.
5. Deploy the backend fixes before enabling folder rename/move through the new frontend workspace. No client regeneration or data migration is expected.

## Acceptance and limits

Required checks: cross-category and other file type changes are rejected without changing content/errors/precompiled records; deletion rejects root/recycle/already recycled/missing recycle bin, recomputes descendants and shares the project lock; directory rename retains DIRECTORY and child reachability; file extension rename retains existing classification; root/recycle rejection; duplicate/invalid name rejection; no-op rename/move; cross-project/non-directory rejection; self/descendant move rejection; existing ancestry cycle exits safely; valid sibling/ancestor move updates every descendant layer; errors roll back all writes. Include two opposing concurrent directory moves in separate transactions and verify no cycle is committed. Confirm authorization is unchanged and no consumer/RabbitMQ/OSS action occurs.

During implementation run relevant domain tests and `./gradlew :app:cms:test` / scoped compilation as supported by the current checkout. Existing environment/test prerequisites must be reported if unavailable. These commands were not run during planning; no runtime pass is claimed. Rollback cannot restore previously changed metadata and reintroduces the directory hazards. Do not label the frontend folder operations ready until these checks pass.


## Local implementation evidence — 2026-12-03

The Copilot findings were incorporated before implementation: file renames preserve exact type (no storage/precompile migration), and recycle deletion uses structural validation, the same project row lock and descendant layer updates. Source changes are uncommitted and undeployed. No schema changes or remote service writes were performed.

Implemented in TemplateService, ProjectDao and PagerErrorMessage; the unrelated copy TODO is unchanged. The lock is called directly from TemplateService after authenticated source resolution. Clearing the persistence context after locking prevents pre-lock ancestry reuse. Test-only H2 was added for a real transactional concurrency test.

`./gradlew :domain:test :app:cms:test --console=plain` passed: 25 domain tests, including nine mutation unit tests and one H2 database concurrency test; CMS tests are NO-SOURCE, with CMS compilation passing. The concurrency test starts opposing moves in separate transactions, confirms the second blocks while the project row is locked, then verifies the first commits and the second rejects the resulting descendant cycle. Unit regressions cover both storage conversion directions, duplicate/invalid names, directory preservation, root/recycled/missing-bin deletion rejection and saved descendant layers. An initial Kotlin Mockito null-matcher fixture failure was corrected before the final passing suite.

`git diff --check` passed. No API restart, authenticated backend E2E, MySQL-specific locking validation, production data repair or deployment acceptance is claimed; H2 evidence does not substitute for those boundaries.


## Local commit closeout — 2026-12-03

Committed locally on backend `develop` as `e09506c` (`Protect template directory mutations and file storage types`). The scoped patch and normal commit were verified; the backend worktree is clean. The offline domain/CMS check passed with unchanged successful tasks cached. The original 25 domain test results remain valid; MySQL/authenticated and production acceptance remain unverified as recorded above. No push, schema change or deployment occurred.
