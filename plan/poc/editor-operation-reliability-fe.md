# Editor and operation reliability POC

## Status and scope

Created 2026-12-03; implementation authorized after Copilot review corrections. This POC is intentionally stored outside a release at the user's request. No release number is allocated, Copilot review returned Revise and the two required contract corrections have been incorporated; base-scope implementation and local verification are recorded at the end of this document.

The goal is to prevent local draft loss, make destructive-operation feedback accurate, serialize template save/publish submission, and keep list results consistent with the selected resource and query. Existing backend permissions and payloads remain authoritative.

The base proposal is frontend-only. Project-description persistence and durable deployment-task tracking are decision-gated extensions, not implicit backend work. No backend companion is needed until such an extension is selected. The existing [home workbench POC](home-workbench-fe.md) and its implementation are independent and must be preserved.

Excluded: homepage redesign, role expansion, project visibility expansion, server authorization changes, autosave, cross-user optimistic locking, deployment pipeline changes, new task APIs, schema changes, template rendering/tag changes, commits, pushes and deployment. Shared template semantics remain governed by [template tags](../common/template-tags.md).

## Evidence baseline

Plan HEAD: `4a4432a9b96db991c5670b14dc7ecb3fd7a776b6`; frontend HEAD: `3045253daffd1986d409980ffc543066112669bb`; backend HEAD: `badcd88ede46a7b27cbe7bea6240e18817eb69fa`.

The backend working tree was clean. The plan tree already contained `.gitignore` edits, untracked planning skills and home-workbench artifacts. The frontend already contained unrelated home, management, routing, locale and access-key changes, plus untracked `useReadList.ts`, management routes/views, presentation helpers and a home test. These are working-tree evidence, not changes owned by this POC. Recheck status before implementation; do not stage, revert or reformat them.

Current source overrides historical framework descriptions: the frontend is Vue 3, Pinia, Vue Router 5, Element Plus, Vite and pnpm. API adapters are handwritten over generated schema types; `pnpm openapi` exists, but this proposal does not change schemas and does not require regeneration.

| Owning source | Observed behavior |
|---|---|
| [Article editor](/source/pager-frontend/src/views/article/article.vue) | Cover success calls `load()`, which assigns the entire server article onto the local draft. Save and cover require `ARTICLE_WRITE`; fields remain editable without it. |
| [Template editor](/source/pager-frontend/src/views/template/editor.vue) | Delete catch sets loading true; save is awaited before publish, but publish submission is not awaited. Both keydown and keyup can save. |
| [Template directory](/source/pager-frontend/src/views/template/directory.vue) | Root back reports an error but continues dereferencing a missing parent. Upload context is initialized on mount, while route-update handling only changes directory state. |
| [Articles](/source/pager-frontend/src/views/article/articles.vue), [article lists](/source/pager-frontend/src/views/article/articleLists.vue), [list detail](/source/pager-frontend/src/views/article/articleList.vue) | Search/reset/page-size changes retain the page; fetches lack latest-request ownership. Delete errors share the cancellation catch. |
| [Project creation](/source/pager-frontend/src/views/project/addProject.vue), [adapter](/source/pager-frontend/src/api/project.ts), [request DTO](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/request/ProjectAddRequest.kt), [Project model](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/database/Project.kt) | Description is collected and sent but has no request/service/database persistence contract. Whether an extra field is ignored or rejected is not established. |
| [Layout](/source/pager-frontend/src/layout/components/lay-content/index.vue), [routes](/source/pager-frontend/src/router/modules/project.ts) | Components use full-path keys. Missing parameter watchers alone do not establish stale-instance behavior. Content routes allow all roles; template routes use developer roles. |
| [Tags](/source/pager-frontend/src/layout/components/lay-tag/index.vue), [view bindings](/source/pager-frontend/src/composables/usePagerView.ts) | Tag removal happens before navigation; a route guard alone cannot guarantee preservation of the current tag. |
| [Permission helper](/source/pager-frontend/src/utils/auth.ts), [directive](/source/pager-frontend/src/directives/perms/index.ts) | Array permissions require all entries. The directive removes DOM on mount; handlers still need checks. |
| [Template picker](/source/pager-frontend/src/views/article/components/TemplatePicker.vue), [template controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/TemplateController.kt) | Template selection reads directory endpoints requiring `PROJECT_DEV`. |
| [Publish dialog](/source/pager-frontend/src/views/project/componets/Deploy.vue), [deploy service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/DeployService.kt), [consumer](/source/pager-backend/app/consumer/src/main/kotlin/com/xwkj/pager/consumer/service/ProjectDeployService.kt) | CMS creates a SUBMIT task, marks WAIT_FOR_DEPLOY and sends RabbitMQ work; the consumer owns completion and OSS work. A submission response is not final publication. |
| [Project service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/ProjectService.kt), [template service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/TemplateService.kt) | ZIP upload schedules asynchronous handling; single-template upload synchronously saves the template and content. `getByPage` returns projects only for OWNER/ADMIN. |

Evidence is static inspection only. Same-route lifecycle risks and duplicate keyboard requests require runtime acceptance; no authenticated UI, local builds or remote writes were performed while planning.

## Priorities and proposed sequence

| Step | Priority | Deliverable | State |
|---|---|---|---|
| 1 | P1 | Draft preservation, resource ownership and leave protection | Implemented locally; acceptance boundary below |
| 2 | P1 | Template action serialization, cancellation and keyboard ownership | Implemented locally; acceptance boundary below |
| 3 | P2 | Accurate delete results and root-directory back | Implemented locally; acceptance boundary below |
| 4 | P2 | Permission-aligned actions and read-only fields | Implemented locally; acceptance boundary below |
| 5 | P2 | Query/page consistency and stale-response protection | Implemented locally; acceptance boundary below |
| 6 | P2 | Upload/submission wording and integration acceptance | Implemented locally; acceptance boundary below |

P1 denotes possible unsaved-content loss or overlapping writes. P2 denotes incorrect feedback, blocked interaction or misleading results. Project description follows the decision table below and does not block independent steps.

## 1. Draft preservation and navigation

Add a narrowly scoped `src/composables/useUnsavedChanges.ts` and an in-memory registry keyed by full resource route. It exposes dirty state, save-baseline updates, and a single confirmation function shared by navigation and tag closing. Do not persist article/template content into localStorage or introduce autosave.

- Article baseline consists of title, description and content. Cover is separately persisted and is not a reason to clear text dirty state. Template baseline is the actual loaded content, including the existing empty-content representation unless deliberately normalized consistently.
- Each successful save advances the baseline to the exact payload sent, not the current editor value. New edits made during a pending save remain dirty. A failed save leaves the baseline unchanged.
- Capture resource ID and payload at operation start. Only the matching live resource/generation may receive responses, baseline updates or tab metadata. Do not read mutable route params after an await to decide the target.
- Cover success reads the article and applies only `cover`, with resource/generation checks. The backend currently returns an empty upload response; no invented cover response field is assumed. If cover refresh fails, retain the text draft and report that the cover display could not be refreshed.
- Use route leave/update protection for dirty resource changes. A single dialog offers stay or discard-and-leave; cancel, Escape and close all keep the draft and route. No save-and-leave branch is proposed.
- Register native `beforeunload` only while dirty. Browser-native copy is controlled by the browser and must not be promised as custom text.
- Add a preflight hook to tag close, close-left/right/others and refresh in `lay-tag/index.vue`. Compute affected dirty resource keys before mutating tags/cache or navigating. A rejected confirmation must leave tags and cache intact. Route navigation and tag preflight must share one confirmation token to avoid duplicate prompts; its discard authorization is scoped to the accepted operation, not a global bypass.
- Unregister listeners and registry entries on disposal. If a component is cached, deactivate global shortcut ownership and maintain the draft until explicit discard or disposal. Do not change global cache policy.
- During initial load show loading and block writes. On load failure show retry and keep writes disabled; never allow a previous resource's draft to be saved under the new ID.

```plantuml
@startsalt
{
  未保存的修改
  "离开后将丢失未保存的修改。"
  { [继续编辑] | [放弃修改并离开] }
}
@endsalt
```

The dialog fits narrow viewports without horizontal scrolling; keyboard focus starts on the non-destructive action and returns to the invoking control on cancellation. A successful intentional delete may bypass its own leave prompt only after the mutation succeeds; unrelated dirty resources remain protected.

## 2. Template operation state

Replace loosely coupled loading assignments with one operation state: idle, saving, saving-for-publish, submitting-publish or deleting. Derive existing button loading/disabled states from it. Acquire the operation synchronously before awaiting; release it in `finally` for every outcome. Disable competing write actions while busy. Editing may continue, with the snapshot baseline rule above.

Retain exactly one active-editor Ctrl/Meta+S keydown handler. Remove the editor keyup binding; prevent the browser save default only for the active template editor. Ignore repeated key events, inactive/cached instances and invocations without `PROJECT_DEV`. Every entry point uses the same operation guard and error handling.

The combination requires both `PROJECT_DEV` and `PROJECT_DEPLOY`: capture template/project IDs and content, await save, then await `Deploy.stagingDeploy()` submission. Keep the operation busy throughout. Saving failure prevents publishing. If the content changes during save, retain dirty state and stop before publish with an explicit message to save the newer edits; do not silently publish an unspecified editor version.

Have `stagingDeploy()` return a typed local outcome (`submitted` or `validation-errors`), while network/API failures reject. This changes only the component contract, not the HTTP payload. Both callers, `template/editor.vue` and `project/componets/ProjectFunctions.vue`, must await and handle the outcome, release busy state on validation/network failure, and receive regression acceptance. The project caller refreshes project data after successful submission; a refresh failure is distinct from submission failure. Existing template-error detail remains available. A submission failure after save is reported as saved-but-not-submitted, without clearing later edits. Do not automatically retry mutation requests after a timeout: the server may already have accepted them.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Saving: Save snapshot
    Saving --> Idle: Success or failure
    Idle --> SavingForPublish: Save and publish snapshot
    SavingForPublish --> Submitting: Saved and snapshot still current
    SavingForPublish --> Idle: Save failure or newer edits
    Submitting --> Idle: Submitted, validation errors, or request failure
    Idle --> Deleting: Confirmed deletion
    Deleting --> Idle: Success or failure
```

```plantuml
@startsalt
{
  { [批量替换] | [删除] | [保存] | [保存并测试发布] }
  "保存中 / 正在提交发布请求"
  "已保存，但发布请求失败，请检查项目状态后重试。"
  "存在新的未保存修改，请保存后再发布。"
}
@endsalt
```

The status/error lines are alternative states, not simultaneous messages. Buttons wrap on narrow screens; template error details remain readable in a scrollable dialog. Successful submission copy is `发布请求已提交。`; it must not claim final deployment success. Keep shared copy neutral for both callers; the template editor may separately offer project navigation, while the project page refreshes its current status.

## 3. Destructive operations and directory navigation

In the three article views, template directory and template editor, isolate confirmation rejection from the mutation/reload/navigation pipeline. Only confirmation `cancel`/`close` is treated as user cancellation. Cancellation may remain silent. Preserve shared HTTP error reporting; do not add a second generic toast for the same API failure.

After successful deletion, report deletion once, then treat reload/navigation failures as refresh/navigation problems. Do not call them cancellation or imply the mutation was rolled back. Track the deleting item or operation to prevent duplicate confirmation/mutation. Removing an article reference uses the list-reference endpoint and copy; it must not delete the article.

Root back must return immediately for fewer than two breadcrumbs, and be disabled while directory data is loading or the root is selected. Nested back uses a captured valid parent ID. Failed loads clear stale breadcrumbs/actions or block them until retry.

Route changes must explicitly synchronize the directory ID and uploader context. Prefer a required reactive template-ID prop for `UploadTemplate.vue` over a mount-only `setup()` value. Freeze the upload target at start, block switching its target while uploading, and ignore callbacks belonging to a disposed resource. Verify actual remount behavior first; the old-target scenario remains conditional because layout keys are full paths. Do not map `projectId` to a template ID.

## 4. Permission contract

Use reactive `hasPerms` checks for visibility/read-only state and repeat checks inside mutation and keyboard handlers. Unauthorized fields are read-only, not an apparently editable unsavable draft. Existing route roles and all server permissions remain unchanged.

| Action | Required existing permission | Frontend consequence |
|---|---|---|
| Article create/edit/delete/cover | `ARTICLE_WRITE` | Gate list actions, dialog submit, detail save and cover; article fields read-only without write permission. |
| Article-list create/delete, metadata save, reference add/remove | `ARTICLE_LIST_WRITE` | Gate mutation actions; opening a readable detail remains possible. |
| Choose/change an article-list template | `ARTICLE_LIST_WRITE` and `PROJECT_DEV` | Preserve existing template for content-only actors; do not invoke the directory picker without developer permission. |
| Create article list | `ARTICLE_LIST_WRITE` and `PROJECT_DEV` | Keep both requirements: creation needs the protected template picker. Existing array semantics are AND. |
| Create a new article and attach it to a list | `ARTICLE_WRITE` | Match `POST /v1/article`, including its `articleListIds` payload. Do not add a list-write requirement; adding an existing article through the separate reference endpoint still requires `ARTICLE_LIST_WRITE`. |
| Template create/write/delete/rename/move/upload | `PROJECT_DEV` | Gate actions and shortcuts; route role filtering is not a handler permission check. |
| Save template and submit publication | `PROJECT_DEV` and `PROJECT_DEPLOY` | Gate the combination independently of ordinary template save. |
| Project ZIP upload/reset | `PROJECT_WRITE` | Retain the existing requirement. |

Use existing [article controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ArticleController.kt), [list controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ArticleListController.kt) and [project controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ProjectController.kt) as the implementation acceptance baseline. The project list restriction for DEVELOPER/CUSTOMER is recorded only; no backend expansion is authorized.

## 5. Query and resource consistency

Apply to articles, article lists and article-list items. Keep the existing one-based UI to zero-based API mapping. Separate the editable search text from the submitted query snapshot so pagination does not silently apply unsubmitted edits.

- Search, reset and page-size changes set UI page to 1 before issuing exactly one request. Enter and the search button invoke one form-submit handler.
- Page changes preserve the submitted filter. After successful deletion, if the page exceeds `max(1, ceil(total / size))`, move to the valid last page and refetch once; an empty dataset remains on page 1.
- Assign a monotonically increasing request generation and capture resource ID/query per fetch. Only the latest live generation updates rows, total, errors and loading. Invalidate on resource change and disposal. Cancellation is optional; result ownership is mandatory.
- During a new query, clear old rows or visibly block them; do not present rows from another query/resource as current. Render separate loading, successful-empty, failed-with-retry and forbidden states. Retry uses the last submitted snapshot. Only the current generation controls loading and error display.
- Existing untracked `useReadList.ts` belongs to the homepage work. It skips reload while loading and assumes an unpaged array, so it cannot be reused unchanged for latest-query pagination. Add a dedicated `src/composables/usePagedQuery.ts` if the three views share the resulting contract; do not modify the homepage helper as incidental cleanup.
- Same-name route parameters must initialize all dependent dialogs, queries and uploader contexts. Preserve full-path component keys; avoid adding unconditional watchers that duplicate mount fetches. Prove lifecycle behavior with navigation acceptance before choosing watcher/remount wiring.

```plantuml
@startsalt
{
  { "标题 / 名称" | [查询] | [重置] }
  "加载中"
  "暂无匹配内容"
  { "加载失败" | [重试] }
  "无权访问此内容"
  { "共 0 条" | ^20 条/页^ | [上一页] | "1" | [下一页] }
}
@endsalt
```

Loading, empty, failed and forbidden lines are mutually exclusive. Pagination is disabled when its dataset is unavailable. Query controls wrap on mobile; row actions remain usable through the existing table overflow behavior.

## 6. Upload and publication feedback

Update [ZIP upload](/source/pager-frontend/src/views/project/componets/UploadZip.vue), [template upload](/source/pager-frontend/src/views/template/component/UploadTemplate.vue) and the publish dialog separately:

- ZIP response: `上传完成，解析任务已提交。` Refresh project status, without promising parsing is complete or automatically retrying upload. The current endpoint only accepts INIT projects, so a retry after ambiguous failure requires re-reading project state.
- Single-template response: `模板上传成功。` Refresh the captured parent directory; remove the unsupported promise of later parsing.
- Publish response with errors: show the existing template-error dialog. A zero-error response means submission, not consumer completion. Do not add a success percentage or final-success toast.
- Refresh failure after upload is reported as such; it must not relabel a completed upload as failed. In-flight upload controls prevent duplicate submission and context reassignment. Validate application-response semantics as well as transport success before emitting reload/success.
- Do not add polling or infer individual task success from project revision/state. Reliable task identity, terminal failure visibility and recovery require a separately selected backend contract.

```plantuml
@startsalt
{
  上传模板文件
  "只能选择1个文件，文件大小不大于100MB"
  { [选择文件] | "example.html" }
  "正在上传"
  { [关闭] | [开始上传] }
}
@endsalt
```

While uploading, disable repeated submit and target-changing close actions, including dialog escape/backdrop dismissal. On failure keep the selection available for an explicit retry. The dialog uses the existing viewport-bounded width. The ZIP dialog retains ZIP validation; the single-template dialog retains its current allowed-file contract.

## Decisions before extending scope

| Decision | Recommendation | Readiness consequence |
|---|---|---|
| Project description | Remove the input, form/reset member and `addProject` adapter argument/payload together. No current persistence use case is established. | Proposed, not selected. Leave this item untouched until chosen; steps 1–6 are independent. If persistence is selected instead, write a backend companion covering column migration, DTO/service/read/edit paths, validation and rollout before implementation. |
| Final parsing/deployment task visibility | Keep accurate submission wording and explicit project refresh in this POC. | New polling/task endpoints are deferred. No end-to-end task completion claim is permitted. |
| Backend project visibility | Retain OWNER/ADMIN behavior. | Expansion is excluded unless separately selected. |

The complete optional scope is not implementation-ready until its decisions are selected. The base frontend scope is implemented locally with the verification boundary recorded below; no fresh independent review of the implementation has been performed. The user subsequently authorized implementation of the base frontend scope; decision-gated extensions remain excluded.

## Verification and acceptance

No commands below were run as part of planning. During implementation use local mocks or isolated local services; do not perform mutation requests against staging/production.

| Check | Required evidence |
|---|---|
| Draft preservation | Modify title/description/body, upload cover, and assert only cover changes. Save snapshot A while typing B; B remains dirty. Reject save/cover refresh and preserve text. |
| Leave and tag protection | Stay/discard on browser back, menu navigation, parameter changes, tag close, close-left/right/others and tag refresh. Cancel preserves route, tags, cache and draft. Native reload/close warns only while dirty. |
| Write serialization | One request for Ctrl/Meta+S including held keys; inactive editors do not save. Repeated click and cross-action attempts produce no overlapping writes. |
| Both publication callers | Template editor and project detail await submission, restore loading on validation/network failure, show neutral submission copy, and distinguish project-refresh failure from submission failure. |
| Save then publish | Delay/fail save and assert no publish. Edit during save and assert publication stops. Delay/fail submission and verify busy release, saved baseline and accurate result. Show validation errors without submitted/final-success copy. |
| Destructive feedback | Cancel, 403, 500, network failure, deletion success followed by refresh/navigation failure. Only cancellation is cancellation; loading always recovers. Removing a reference preserves its article. |
| Directory | Root/loading back produces no exception or navigation. Nested back works. Navigate directory A to B, then inspect upload request target and response ownership. |
| Permissions | Use separate mocked permission combinations, including write without developer and developer without deploy. Assert fields, picker reads, mutation handlers and keyboard behavior; local backend rejection remains authoritative. |
| Pagination and races | Search/reset/size from later pages starts at page 1. Enter produces one fetch. Delete the only last-page item. Delay A until B resolves and assert A cannot alter data, total, errors or loading. |
| Resource lifecycle | Navigate project/article/list/template A to B; verify labels, data, dialogs and requests all target B. Repeat with current cache configuration and rapid back/forward. |
| Upload/submission | Distinguish ZIP submission, synchronous template save, validation error and publish submission. HTTP timeout never automatically repeats a mutation. Final consumer completion is outside this frontend acceptance. |
| UI states | Desktop and narrow viewport, keyboard focus, loading, empty, retry, forbidden and read-only states; no horizontal overflow introduced in dialogs or action bars. |

Add focused behavioral tests for request races, snapshot baselines, operation serialization and destructive-result classification using the frontend's available test tooling; do not treat regex/source assertions as proof of asynchronous behavior. Run `pnpm typecheck` and `pnpm build:staging`, plus non-mutating scoped lint through `pnpm exec eslint <changed-files>` (the repository lint script uses `--fix`). Record unrelated baseline failures separately rather than expanding scope.

Put all new visible strings in [Chinese locale](/source/pager-frontend/locales/zh-CN.yaml) and [English locale](/source/pager-frontend/locales/en.yaml), preserving concurrent locale edits. No schema regeneration, backend build or live consumer acceptance is required for the unchanged backend contract. If an extension changes that contract, revise the scope and validation first.

Acceptance evidence must distinguish static review, mocked behavioral checks, local browser acceptance, authenticated backend checks and deployed/human acceptance. None may substitute for another. Rollback of frontend changes cannot restore a discarded draft or undo a submitted deletion/publication; do not promise those recoveries.


## Local implementation record — 2026-12-03

Implemented on the existing frontend `develop` branch; plan changes remain on `master`. Backend `develop` was unchanged. All work is uncommitted, unpushed and undeployed. Existing homepage/management/router changes and untracked files were retained; locale additions were appended without rewriting their existing edits.

The two Copilot Required findings were incorporated before implementation: combined new-article creation retains the backend's `ARTICLE_WRITE` requirement, and both template and project publication callers await the shared outcome with neutral submission copy. A post-implementation Copilot review was not requested or performed.

Delivered modules include draft snapshots and in-memory discard preflight, tag close/refresh integration, latest-query ownership, query error/retry UI, confirmed destructive actions, article cover-only refresh, template operation serialization and one shortcut handler, reactive upload targets, permission checks, and separate ZIP/template/publication submission messages. Article-list metadata also uses the same dirty-snapshot protection because its editable form shares the leave-loss risk. No API/schema contract, role, project visibility, or project-description input was changed.

Local checks:

- `pnpm typecheck`: passed.
- `pnpm build:staging`: passed; this generated local build output only.
- Scoped non-mutating ESLint with zero warnings: passed after attribute-order fixes.
- Nine behavioral tests in `tests/editor-reliability.test.mjs`: passed. Coverage includes out-of-order success/failure, disposal, submitted filter snapshots, page reset and last-page correction, cancellation before mutation, operation-scoped discard bypass and cleanup after failed navigation, operation exclusion, save acknowledgement with newer edits, and error/retry state. A test-harness module-load ordering failure was corrected before the final passing run.
- Plan/frontend `git diff --check`: passed; backend remains clean.

Local browser verification used an isolated loopback mock API and synthetic fixtures, never the real CMS backend. Confirmed: article title/description survive cover upload; canceling navigation and active-tag close preserves the draft; template delete cancellation releases buttons; one Ctrl+S produces one save request; save-and-publish submits after saving and reports submission; root back is disabled; failed deletion reports the HTTP error rather than cancellation; the project caller submits and refreshes; searching from page 3 via Enter returns page 1 and one matching result. Request logs confirmed one shortcut save followed by one additional save for the separate save-and-publish action, and one publication submission for each caller.

The browser upload tool initially lost its session; reconnecting and splitting chooser selection into separate calls completed the cover acceptance. That tooling interruption was not treated as an application pass or failure.

Not established by these checks: authenticated real-backend E2E, all permission combinations, every batch-tag/cache/browser-unload path, every viewport, real ZIP parsing, consumer failures or final OSS/CDN publication, and production/human acceptance. Those remain acceptance boundaries, not inferred successes. Temporary local services are stopped at closeout. Decision-gated extensions remain deferred.
