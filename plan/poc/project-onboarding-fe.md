# Project Creation and ZIP Initialization — Frontend POC

## Status and selected design

Alternative B (staged guidance) was selected. Implementation was authorized on 2026-12-03 after the GitHub Copilot review and bounded corrections below. Commit, push and deployment remain unauthorized. No release is allocated; the explicit destination is `plan/poc/`, which has no plan index.

The editable [selected B concept](project-onboarding-assets/selected-b.svg) records the visual choice. It was rendered and visually inspected during design discussion. Its vertically arranged scenarios are alternatives, not a task history. The contracts below take precedence over illustrative captions and supply the detailed failure behavior.

Reuse the 128px light sidebar, grouped flyouts, location-only breadcrumbs, Element Plus controls and brand blue from [project workspace](project-workspace-fe.md). Reuse [editor and operation reliability](editor-operation-reliability-fe.md) for request ownership, mutation serialization and accurate submission feedback. This plan owns only the creation body and overview initialization section; it does not redesign the overview, settings or publication pages.

## Goal and scope

Guide an authorized manager through configuration, project creation, ZIP upload and confirmation that templates are ready. The stages are UI guidance derived from current project data, not new persisted workflow objects.

Included:

- A two-column configuration form and a three-stage indicator: `配置项目`, `上传 ZIP`, `查看就绪状态`.
- Removal of the unsupported project-description field, form/reset member and adapter argument/payload together. Selection of B establishes this frontend decision; no description persistence is added.
- Explicit read-only default language, independent configuration reads, missing-key guidance and creation outcome handling.
- One overview setup section and one ZIP dialog, including state-aware explicit retry.
- Existing permission and project-context integration, bilingual copy and local acceptance requirements.

Excluded: backend/schema/client generation changes, new language selection, region/key editing after creation, key-management redesign, resumable uploads, percentages, task IDs/history/logs, polling, parser cancellation/recovery, automatic mutation retry, reset/delete shortcuts, role/visibility expansion, production publication and `doc/` synchronization. Existing [template-tag behavior](../common/template-tags.md) remains unchanged.

## Source evidence and current behavior

Plan HEAD `bacb153`, frontend HEAD `eeab930`, backend HEAD `badcd88`. Working-tree evidence was read, not just HEAD. The plan tree already contains modified workspace POC and untracked template workspace plans/assets. Frontend has concurrent shell, project, template, navigation, locale and reliability changes, including untracked project-context utilities. Backend has unrelated template-service/DAO/error changes. Preserve all of them and recheck status before implementation.

| Owning source | Verified behavior |
|---|---|
| [Creation view](/source/pager-frontend/src/views/project/addProject.vue), [adapter](/source/pager-frontend/src/api/project.ts) | Required identifier/name/region/key, hard-coded `SIMPLIFIED_CHINESE`, unsupported `description` payload, response `projectId`, then reset and route replacement. Only one adapter caller was found. |
| [Request DTO](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/request/ProjectAddRequest.kt), [controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ProjectController.kt) | Exactly five creation fields; creation/upload require `PROJECT_WRITE`; region/project reads require `PROJECT_READ`. |
| [Project service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/ProjectService.kt) | Creation resolves an organization-owned key, creates an OSS bucket and website configuration, and initializes project data. No keyless project mode. Upload accepts only `INIT`; writes ZIP metadata and submits RabbitMQ work. Reset rejects upload/analysis states. |
| [ZIP handler](/source/pager-backend/app/consumer/src/main/kotlin/com/xwkj/pager/consumer/service/ProjectZipHandlerService.kt), [states](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/enum/ProjectState.kt) | Transactional parsing eventually sets `TEMPLATE_READY`. No durable failure state or recovery API. Intermediate state visibility is not guaranteed by source assignments within transactions. |
| [ZIP dialog](/source/pager-frontend/src/views/project/componets/UploadZip.vue) | Manual multipart upload, one `.zip`, maximum 100 MiB; application `code === 200` required; loading blocks dialog dismissal; failure retains a ready file; success emits both `success` and `reload`. |
| [Project body](/source/pager-frontend/src/views/project/componets/ProjectFunctions.vue), [page](/source/pager-frontend/src/views/project/project.vue), [context](/source/pager-frontend/src/utils/projectContext.ts) | Current overview hosts upload and calls shared refresh. Forced refresh clears project data, so the `v-if="project"` body and nested uploader may unmount. Refresh resolves a boolean rather than necessarily throwing. |
| [Key controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/AccessKeyController.kt), [key entity](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/entity/AccessKeyEntity.kt) | Key reads require `ACCESS_KEY_READ`, creation requires `ACCESS_KEY_WRITE`. Entity includes a readable name; show name with locally masked identifier suffix for disambiguation, never secret data. |
| [Project routes](/source/pager-frontend/src/router/modules/project.ts), [management routes](/source/pager-frontend/src/router/modules/management.ts) | New-project entry is OWNER/ADMIN. Key-management route also requires manager role and `ACCESS_KEY_READ`. Preserve both role and permission conditions. |

## Review corrections

- Keep the page-owned uploader and keyed submission notices outside both the project-data conditional and the project loading overlay. Derive the stable target ID from the validated route parameter, not the temporarily cleared project ref. Only the data body is covered during refresh; the uploader retains its captured file/target and read-failure UI. Reset local state on route/account identity change, not on project-ref clearing. Setup is rendered only for successfully read current-project data.
- Treat `ProjectBucketExist` (40006) as a stopped creation outcome: retain fields, show `存储桶已存在，请联系组织管理员排查；请勿重复提交。`, and offer return to projects. Do not offer an immediate retry using the same identifier. Editing the identifier permits a new explicit attempt, without claiming cleanup or rollback.

## 1. Configuration and creation

At 1440px, retain the shared shell. Put the stage indicator above one form card, with paired name/identifier and region/key fields. Stage one is active; stages two and three are unavailable until a real project exists. Breadcrumbs indicate position only. No independent initialization route is required.

```plantuml
@startsalt
{
"项目 / 新增项目"
新增项目
{ "① 配置项目" | "② 上传 ZIP" | "③ 查看就绪状态" }
{
{ 项目名称* | 项目ID* }
{ "企业官网" | "company-demo" }
{ "阿里云 OSS 区域*" | 访问密钥* }
{ ^华东1（杭州）^ | ^官网存储密钥^ }
"默认语言：简体中文"
"创建时将在所选区域建立 OSS 存储桶。"
[创建并继续]
}
}
@endsalt
```

Request contract remains `POST /v1/project` with `{identifier,name,region,accessKeyId,defaultLanguageType:"SIMPLIFIED_CHINESE"}`. The key value is its numeric database ID, not the cloud access-key string. Region values come from `GET /v1/project/regions`; keys from `GET /v1/access_key`. No new default region/key is inferred. The language is shown as read-only, not a disabled selector promising later options.

Validation order: name and identifier must be non-empty after trimming on blur/submit (`请输入项目名称`, `请输入项目ID`); region/key must be selected from successfully loaded options on change/submit (`请选择阿里云 OSS 区域`, `请选择访问密钥`). Do not invent a letters-and-digits-only identifier rule: the identifier becomes an OSS bucket name and cloud validation remains authoritative. Do not add unsupported length, language or uniqueness guarantees. Keep inline errors by their fields; preserve input on rejection. Existing errors `ProjectIdentifierExist` (40004) and `ProjectBucketExist` (40006) remain server feedback; do not clear other inputs or claim a preflight availability check.

Load region/key lists independently with loading, successful-empty, forbidden and failed-with-retry states. A failed request is not an empty list. Preserve the valid counterpart and typed name/identifier when retrying a read. Latest live request owns its result; disposal or account change invalidates callbacks. Disable submit until both required datasets and selections are valid and required permissions exist.

```plantuml
@startsalt
{
{ "区域加载中…" | "密钥加载失败" | [重试读取密钥] }
{ "暂无可用区域" | [重新读取区域] }
{
"尚无可用访问密钥，暂时无法创建项目。"
{ [前往密钥管理] | [刷新密钥] }
"没有密钥管理权限时，请联系组织管理员。"
}
{ "无权读取创建所需配置。" | [返回项目] }
}
@endsalt
```

These are alternative states. Only show key-management navigation when manager role plus `ACCESS_KEY_READ` and `ACCESS_KEY_WRITE` allow adding a key there. Otherwise show the administrator guidance; never call a forbidden read to discover emptiness. A readable empty key list blocks creation rather than offering a keyless draft.

Preserve typed configuration in component memory while the manager opens key management in another tab; provide explicit `刷新密钥` on return. Do not persist keys or drafts in localStorage. If the key was deleted or is no longer in the refreshed list, clear that selection. Ordinary navigation away may discard unsaved creation fields; use the existing unsaved-preflight mechanism if offering a leave warning, not a new registry.

Acquire a synchronous local creation guard before asynchronous validation. While validating/submitting, freeze form controls and repeated submit/reset. Capture a payload snapshot, handle rejection and release busy in `finally`. No automatic retries. A successful response must contain a valid positive project ID; retain that ID before navigation. Route to `/project/{projectId}` where the overview setup section offers stage two; do not automatically open upload or submit a file.

Separate outcomes:

- Definitive API rejection: retain inputs and allow an explicit corrected submit.
- Timeout/network loss or malformed success response: outcome unknown; retain inputs, show `创建结果尚未确认，请先返回项目列表检查。` and `返回项目`. Disable immediate resubmission until the manager explicitly acknowledges checking the list. No idempotency guarantee exists, and OSS side effects are not necessarily undone with a database rollback. Do not recommend deleting buckets from this UI.
- Success followed by navigation/read failure: show `项目已创建，页面打开失败。` with `打开项目` using the captured ID. Do not POST again.

```plantuml
@startsalt
{
{ "正在创建项目…" | [创建中] }
{ "创建结果尚未确认，请先返回项目列表检查。" | [返回项目] }
{ "已检查列表，未找到项目。再次提交仍可能遇到存储桶冲突。" | [重新提交] }
{ "项目已创建，页面打开失败。" | [打开项目] }
}
@endsalt
```

The explicit retry acknowledgement is UI state, not server verification; it must not assert that no project or bucket exists.

## 2. Overview setup section and stage mapping

Add one small `ProjectSetup` section within the existing overview; leave environment, content links, publishing and settings composition under the workspace POC. No second overview or setup wizard route. Configure/upload/ready stage rendering is derived as follows:

| Observed state | Guidance and actions |
|---|---|
| `INIT` | Configuration complete, upload active. Show `已创建，待上传模板` and `上传 ZIP` only with `PROJECT_WRITE`. |
| `ZIP_UPLOADING` | Configuration complete, ZIP processing. Show `模板处理中`, manual refresh, no upload. Do not interpret this as client transfer progress. |
| `ZIP_ANALYSING` | Show `模板解析中`, manual refresh, no upload. |
| `TEMPLATE_READY` | Mark ready stage complete, show `模板已就绪`. Offer only existing permitted workspace destinations. |
| `WAIT_FOR_DEPLOY`, `DEPLOYING`, `DEPLOYED` | Setup is past initialization; collapse the setup guidance. Preserve normal overview status and actual separate environment revisions. Do not infer an environment's successful publication. |
| Unknown/missing state | Show `暂时无法确认初始化状态` and refresh. No upload or ready claim. |
| Loading/read failure/403 | No stale-project actionable content; shared read/error UI remains authoritative. |

Neither presence of a root-template ID nor successful upload proves readiness; root records are created before ZIP processing. Do not block otherwise permitted article reads behind initialization. The ready CTA uses existing authorized destinations, never unconditionally exposes template development links to customers. At fresh readiness with both environment revisions zero, show `尚未发布`, not a site-success message.

```plantuml
@startsalt
{
"项目 / 企业官网 / 项目概览"
企业官网
{ "✓ 配置项目" | "② 上传 ZIP" | "③ 查看就绪状态" }
{ "已创建，待上传模板" | [上传 ZIP] }
"也可稍后从项目概览继续。"
}
@endsalt
```

```plantuml
@startsalt
{
{ "模板处理中 / 模板解析中" | [刷新状态] }
"请稍后刷新项目状态，处理中无需再次上传。"
}
@endsalt
```

```plantuml
@startsalt
{
{ "✓ 配置项目" | "✓ 上传 ZIP" | "✓ 模板已就绪" }
"可以继续维护内容，站点尚未发布。"
{ [文章库] | [模板文件] }
}
@endsalt
```

Only permitted actions appear. The last copy is conditional on actual zero revisions, not unconditional for every ready project.

## 3. ZIP dialog, request ownership and retry

Keep one ZIP uploader per project page. Move its instance to a stable location in `project.vue`, outside the project-data `v-if`, or an equivalent stable page-owned setup host. Refresh currently nulls project data; retaining the uploader across that refresh is required to preserve a failed file and notices. Remove the nested instance from `ProjectFunctions.vue` when moving it; use an emitted `request-upload` event to open the page-owned dialog. Do not create parallel upload owners.

Use a required reactive numeric project ID. Capture project/account identity at upload start; before-upload and callbacks must refer to that captured target. Prevent target-changing navigation while transferring using the existing navigation/preflight infrastructure. If forced logout or disposal still occurs, ignore callbacks; no completion may update another project. Release all locks in success, failure and cancellation paths. Use the shared project busy guard to exclude reset/delete/publish during upload, without adding a second mutation scheduler. Authentication refresh behavior remains unchanged.

```plantuml
@startsalt
{
上传模板文件压缩包
"上传目标：企业官网"
"选择 1 个 ZIP 文件，不大于 100MB。"
{ [选择文件] | "company-template.zip · 18.4 MB" }
{ [关闭] | [开始上传] }
}
@endsalt
```

Validate one file, case-insensitive `.zip` suffix and `size <= 100 * 1024 * 1024`, retaining the existing limit. Do not parse the archive in the browser or promise a valid template from extension alone. No-file submit is disabled. While transferring, disable file replacement/removal, close button, Escape/backdrop close and repeated submit; show `正在上传…` without a synthetic percentage. File/size validation is inline; network/application errors use one feedback owner, avoiding duplicate generic toasts.

```plantuml
@startsalt
{
上传模板文件压缩包
"company-template.zip · 正在上传…"
{ [关闭（不可用）] | [正在上传…（不可用）] }
}
@endsalt
```

Use existing multipart `POST /v1/project/{projectId}/upload_zip`, field `zip`. Require application `code === 200`, not transport success alone. On success close the dialog, announce `上传完成，解析任务已提交。` and trigger exactly one shared project refresh. Prefer one typed component result (`submitted` / `failed-or-unknown`) rather than both success and reload callbacks driving duplicate reads.

Keep a page-owned transient submission notice keyed to project/account; shared refresh may clear the project ref. `context.refresh()` returns a boolean: inspect it and current identity/error, rather than relying on catch. On read failure retain `上传已提交，但项目状态读取失败。` and `重试读取`; do not relabel the upload as failed. Clear transient notices on project/account change and reconcile after a successful read. No notices, file objects or workflow states are persisted across reload.

For upload failure or ambiguous response, retain the selection while the page remains alive, freeze direct upload retry and offer `检查项目状态`. Force a fresh project read using the shared request owner. A prior cached `INIT` is insufficient. If that read fails or is forbidden, retry only the read as permitted. If it returns a different project or stale generation, it cannot unlock submission.

A fresh successful same-project `INIT` read enables explicit `重新上传`; any other state suppresses it. At the moment of each retry, recheck permission and perform another fresh state read before submitting the captured file. There is no atomic read-and-upload guarantee: server rejection remains authoritative. `ProjectZipUploadReject` (40010) triggers state refresh and retains accurate rejection; it must not expose a reset shortcut. `ProjectZipSavedError` (40007) remains server feedback followed by the same state check. Never automatically resend a ZIP after timeout.

```plantuml
@startsalt
{
"上传失败或结果尚未确认，文件选择已保留。"
[检查项目状态]
"确认仍为待上传状态后："
{ "company-template.zip" | [重新上传] }
}
@endsalt
```

```plantuml
@startsalt
{
{ "上传已提交，但项目状态读取失败。" | [重试读取] }
{ "尚未确认模板就绪。" | [刷新状态] }
"若持续未变化，请联系组织管理员。"
}
@endsalt
```

The above are alternative states. Do not invent a timeout that marks parsing failed. The consumer is transactional and has no reliable terminal failure feed; a project may remain in a processing state without a diagnosable cause. Reset is rejected in processing states (`ProjectResetReject`, 40011), and in other states remains the destructive settings action with its existing confirmation and data-loss warning. This plan promises no safe automatic recovery.

```mermaid
flowchart TD
    C[Create request] -->|project ID| I[Overview: INIT]
    C -->|unknown result| L[Check project list explicitly]
    I --> U[Upload ZIP once]
    U -->|application success| R[Refresh project]
    U -->|failure or unknown| Q[Retain file and check fresh state]
    Q -->|INIT and explicit retry| U
    Q -->|other state| R
    R -->|processing| W[Wait and manually refresh]
    W --> R
    R -->|TEMPLATE_READY| E[Authorized workspace actions]
    R -->|read failed| F[Retry read only]
    F --> R
```

## 4. Permissions, layout and accessibility

Preserve OWNER/ADMIN creation route roles; add `PROJECT_WRITE` required-permission metadata and repeat runtime checks in submit. Required option reads need `PROJECT_READ` and `ACCESS_KEY_READ`. An actor missing a required read sees unavailable configuration, not guessed options. Upload requires `PROJECT_WRITE`; project reads require `PROJECT_READ`. Backend authorization remains final. Recheck permissions after every awaited preflight before mutation. No action changes organization/project visibility.

Use matching `zh-CN.yaml` and `en.yaml` keys under a scoped onboarding namespace; reuse reliability messages when semantics match. Product UI contains no backend enum names, internal task terminology or raw secret values. Key selection shows readable name and only a masked suffix of the identifier; no secrets are rendered or logged.

Use standard form labels, required markers, inline errors, keyboard-accessible file selection and visible focus. Focus the first invalid field after validation; announce submission/status changes with a polite live region. Dialog focus returns to its opener on close. Current/completed/unavailable stages use text/icons in addition to color; they are not arbitrary clickable route navigation.

At reduced desktop content widths stack form columns and wrap the stage labels. Retain the shared shell behavior; do not add sidebar width variants. Bound the dialog to the viewport, wrap long filenames, keep footer actions reachable and avoid shrinking text. Initial 1440px fixtures match the selected design; narrower behavior requires implementation acceptance.

## Concrete changes and implementation order

Paths below are frontend-relative. Proposed new files are not claims of existing implementation.

| File | Change |
|---|---|
| `src/views/project/addProject.vue` | B form/stages, option read states, permission checks, payload snapshot, guarded creation and outcome-specific navigation. Remove description and reset member. |
| `src/api/project.ts` | Remove description parameter/payload; type the existing five-field creation request and response. No endpoint/schema changes. |
| `src/router/modules/project.ts` | Retain manager role and add `PROJECT_WRITE` metadata for creation. |
| `src/views/project/componets/ProjectSetup.vue` (new) | Compact state-derived stage/setup UI; emits upload/refresh, never fetches another project independently. |
| `src/views/project/componets/UploadZip.vue` | Required target prop, explicit retry preflight, retained file, busy exclusion, typed result and one feedback owner. |
| `src/views/project/project.vue` | Stable page-owned uploader, transient keyed submission/retry state and shared refresh-result handling. |
| `src/views/project/componets/ProjectFunctions.vue` | Consume setup section, emit request-upload; remove nested uploader. Preserve unrelated overview/publish/settings changes. |
| `src/composables/useProjectOnboarding.ts` (new) | Local operation/result ownership and retry eligibility; consume existing shared context and busy state, no competing project cache. |
| `locales/zh-CN.yaml`, `locales/en.yaml` | Scoped matching copy, statuses and accessible labels. |
| `tests/project-onboarding.test.mjs` (new) | Behavioral tests following existing Node/Vite SSR fixtures. |

1. Recheck branches/status and workspace/reliability dependencies; preserve current concurrent files. No branch/worktree is required by this plan.
2. Remove unsupported description end to end, type the adapter and implement form read/submit states.
3. Add the pure state presentation and stage UI, integrating only the overview setup region.
4. Stabilize uploader ownership before adding refresh-before-retry, operation exclusion and outcome notices.
5. Add bilingual copy and meaningful asynchronous behavioral tests; run local checks and isolated browser acceptance below.

No backend build/restart or generated client update is needed. No data migration or existing-project initialization job is introduced. Rollback restores frontend behavior only; it cannot undo created OSS buckets, accepted uploads or parser effects. Remove only scoped UI/assets if reverting, preserving dependency work.

## Acceptance and verification boundary

All checks below are future implementation acceptance, not executed during planning.

| Area | Required evidence |
|---|---|
| Creation payload | Exactly five fields, numeric key ID and fixed language; no description. Existing projects remain readable. |
| Form states | Independent delayed/failed/empty/403 region/key reads; retry preserves the other dataset and input. Missing key prevents POST; authorized management link and refresh work without revealing secrets. |
| Serialization | Rapid click/Enter, validation delay and account change never produce duplicate creation; controls recover after rejection. Successful create followed by navigation failure retries navigation only. |
| Unknown creation | Network loss/malformed response keeps input and blocks implicit resubmit; explicit list-check acknowledgement is required. No bucket cleanup or false rollback claim. |
| ZIP validation | None, multiple, uppercase ZIP, non-ZIP, exact limit and over-limit; invalid file never sends. No duplicate transfer, dismissal, target switch or competing project mutation while uploading. |
| Retry safety | Timeout/application failure preserves selection; fresh INIT permits explicit retry, non-INIT/failed read does not. Race between read and upload handles server rejection without reset. |
| Lifecycle | Refresh nulls project data without losing retained file or submission notice; route/account changes invalidate old callbacks. Shared context remains the only read owner and stale results cannot unlock retry. |
| Outcome accuracy | Application success means submission only; exactly one refresh. Refresh returning false displays read failure, never upload failure. Processing never shows percentages, fabricated failure, timer-based recovery or automatic polling. |
| Stage/permission | INIT/processing/ready/later/unknown states, direct project reload and post-reset INIT. Root IDs do not imply readiness. Content reads and template route roles remain unchanged. |
| Browser | 1440px and narrower desktop, long key names/filenames, keyboard focus/errors, dialog busy state, zh/en layout, manual refresh and permitted ready actions. |

Run `node --test tests/project-onboarding.test.mjs` plus existing `tests/project-workspace.test.mjs` and `tests/editor-reliability.test.mjs` after integration. Test the actual composable/controller behavior with delayed promises, rather than source-text regex assertions. Run `pnpm typecheck`, `pnpm build:staging`, non-fixing scoped `pnpm exec eslint <changed-files> --max-warnings 0` and `pnpm exec stylelint <changed-Vue-or-style-files>` where applicable. Report unrelated baseline failures without expanding scope. Browser fixtures must use isolated local mock endpoints; no staging/production mutation requests.

Planning verification is limited to source review, selected-SVG preservation and local path/link/diff/copy checks. No application build/test/service startup or live creation/upload/parsing acceptance is claimed. Real cloud bucket creation, RabbitMQ delivery and consumer completion need separately authorized environment acceptance. Final task failure visibility and recovery remain intentionally outside this frontend POC; no material design decision is left to invent during implementation.

## Local implementation record — 2026-12-03

Implemented on the existing frontend `develop` branch; plan changes remain on `master`. Backend was not changed by this topic. No commit, push, deployment, schema change or remote mutation was performed. Concurrent workspace, authentication/error-page and management edits were preserved.

The Copilot review returned Revise. The two substantiated corrections above were incorporated before implementation: stable upload ownership outside the project-data loading body, and a stopped bucket-conflict outcome. No new independent review of the corrected plan or implementation was performed.

Delivered the selected B creation form, typed five-field creation payload, missing-key/read-failure states, explicit unknown-result acknowledgement and navigation-only retry after creation. The overview now consumes a compact setup component and one page-owned ZIP uploader. Fresh state reads gate every upload attempt; permission/identity changes invalidate callbacks; upload and competing project mutations share the existing busy flag. No parser progress percentage, polling, task history or recovery endpoint was added. The transport component's default progress list was replaced by a filename/removal row to keep upload feedback textual.

Local verification:

- Typecheck and staging build passed; build output is local only. Existing tooling printed dependency-age/deprecation notices.
- Scoped non-fixing ESLint and Stylelint passed after fixing whitespace issues.
- All 24 behavioral tests passed across onboarding, project workspace and editor reliability. New tests cover option-read races, identity invalidation, failed versus empty reads, fresh-INIT retry authorization, permission changes, concurrent preflight and bucket/unknown error classification.
- Isolated loopback browser fixtures verified creation with exactly five payload fields, navigation to INIT, upload busy controls, upload submission followed by read failure, retained file after upload failure, and explicit fresh-state confirmation enabling retry. The Element Plus passive file-model removal required restoring the failed selection after its model-update tick; the final retry button was verified enabled with the retained file.
- Browser fixtures verified TEMPLATE_READY with permitted existing work actions and zero revisions still shown as unpublished, plus missing-key creation disabled and the authorized management link. Light-mode creation was inspected at 1440px and 960px, with English copy and no document horizontal overflow at 1440px.
- Browser tooling initially lost a file-chooser target; reopening and splitting chooser selection into separate calls resolved it. Concurrent sidebar edits also caused a transient missing-context render error, followed by a duplicate declaration when both conversations repaired it. The local duplicate was removed and the final shared sidebar context was retained. These interruptions were not counted as passes.
- Plan/frontend diff whitespace checks passed. No backend service was started because its contract did not change.

Not established: real authenticated backend/cloud creation, OSS side effects, RabbitMQ/consumer completion, all role combinations or production/human acceptance. The bounded frontend failure behavior is implemented; final parser failure diagnosis/recovery remains outside this POC.
