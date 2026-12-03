# Management Workspace — Frontend POC

## Status and target

Implementation was authorized after an independent Copilot plan review returned Ready. The frontend scope is implemented locally; evidence and remaining acceptance boundaries are recorded below. Alternative A was selected in the design discussion and subsequently refined. The explicit destination remains `plan/poc/`; no release is allocated. No commit or deployment is claimed.

The selected layout uses full-width tables and on-demand right drawers for access keys and users. The application frame follows the selected B contract in [project workspace](project-workspace-fe.md), including its 128px sidebar, management flyout, breadcrumb-only header and cleared project context on global management routes. Draft, operation and query safety follows [editor and operation reliability](editor-operation-reliability-fe.md), rather than introducing a second draft registry or changing global authentication behavior.

## Goal, scope and exclusions

Improve discovery and inspection of the existing [access key](../../doc/tech_noun/TN0204_access_key.md) and visible-user datasets. Include local search, read-only detail drawers, access-key creation/deletion with existing permissions, and complete read/mutation feedback.

Excluded: backend/API/schema changes, user creation/invitation/edit/delete/enable/disable, per-user role display, key editing/rotation, Secret display/copy, full key-ID reveal/copy, bulk actions, new sorting/filter APIs, server pagination, project-reference enumeration, organization selectors, changes to homepage content or project credential selectors, reference-document synchronization, commits and deployment. No OSS, consumer or publication work is involved; shared [template semantics](../common/template-tags.md) are unaffected.

## Source evidence and current behavior

Source was inspected on 2026-12-03. Plan HEAD: `a566b4ebcd9c943eb9bce38f4fa63067e5b89729` (`master`); frontend HEAD: `8a1bf2c38596b1920c3032851301fb7759970d8e` (`develop`); backend HEAD: `e09506c18824af4ea38690d8ca74c9aab15a0f19` (`develop`). The backend working tree was clean at inspection. Concurrent plan changes included `project-workspace-fe.md` and untracked auth-error/project-onboarding plans/assets. Frontend dirty work included locales, layout, platform configuration, project routes/views, article views and workspace navigation/preview/tests. Preserve all staged, unstaged and untracked work; recheck before implementation.

| Owning source | Verified behavior / consequence |
|---|---|
| [Management routes](/source/pager-frontend/src/router/modules/management.ts), [roles](/source/pager-frontend/src/router/roles.ts) | Both routes require OWNER/ADMIN. Key route requires ACCESS_KEY_READ; user route requires USER_READ. Keep URLs and metadata. |
| [Key route wrapper](/source/pager-frontend/src/views/management/accessKeys.vue), [key view](/source/pager-frontend/src/views/index/components/AccessKeys.vue) | Wrapper renders the existing component; name, creation time and masked ID are displayed. Mapping currently discards numeric `id`, which must be retained internally for deletion. |
| [User view](/source/pager-frontend/src/views/management/users.vue) | USER_READ-gated full-array GET; currently displays name, identifier and mail. |
| [Read-list helper](/source/pager-frontend/src/composables/useReadList.ts) | Clears rows on reload; prevents overlapping reloads; invalidates on identity/permission change and disposal. No search or pagination. |
| [Key API](/source/pager-frontend/src/api/accessKey.ts), [client](/source/pager-frontend/src/api/client.ts), [schema](/source/pager-frontend/src/api/generated/schema.d.ts) | Handwritten adapter over generated types. Existing adapter exposes GET only. Preserve its raw response contract for other callers. |
| [Key controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/AccessKeyController.kt), [service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/AccessKeyService.kt), [repository](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/repository/AccessKeyRepository.kt) | GET requires ACCESS_KEY_READ; POST/DELETE require ACCESS_KEY_WRITE. Delete checks organization ownership and refuses project-referenced keys. PUT lacks a Permitted annotation and is not exposed by this plan. Existing key controller methods also lack Operation summaries; no new backend endpoints or documentation claims are introduced. |
| [Key entity DTO](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/entity/AccessKeyEntity.kt) | Response contains numeric id, createAt, name, full key ID and partially masked Secret. UI projection must discard Secret and full ID. This does not remove them from the transport response. |
| [User controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/UserController.kt), [user entity](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/entity/UserEntity.kt) | List provides userId, identifier, name, mail and enabled, but no per-user role. PATCH/DELETE are empty implementations. Role catalog and current-user roles cannot establish a listed user's role. |
| [User service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/UserService.kt), [DAO](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/dao/UserDao.kt) | OWNER reads ADMIN/DEVELOPER/CUSTOMER groups; ADMIN reads DEVELOPER/CUSTOMER. Role lookup currently has no organization predicate. Preserve the existing endpoint and describe results as visible users, without claiming verified organization isolation. Backend isolation remediation is outside this frontend plan. |
| [HTTP](/source/pager-frontend/src/utils/http/index.ts), [error messages](/source/pager-frontend/src/utils/errorMessage.ts), [permission interceptor](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/security/UserPermissionInterceptor.kt), [exception handler](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/exception/CmsExceptionHandler.kt) | Global error toast, 403 redirect and existing one-time 401 refresh/replay. Permission rejection can be business error 20002 rather than HTTP 403. Do not add a competing global error policy. |
| [Unsaved changes](/source/pager-frontend/src/composables/useUnsavedChanges.ts), [registry](/source/pager-frontend/src/utils/unsavedRegistry.ts), [operation helpers](/source/pager-frontend/src/utils/operationReliability.ts) | Shared route/logout preflight and snapshot semantics exist. Reuse exported preflight for dialog close; generation and operation helpers already exist. |
| [Package](/source/pager-frontend/package.json), [theme](/source/pager-frontend/src/style/theme.scss), [configuration](/source/pager-frontend/public/platform-config.json) | Vue/Pinia/Element Plus/Vite/pnpm, primary #409EFF. pnpm openapi exists, but no regeneration is required for existing DTOs. |

Static source evidence is not runtime acceptance. The user-data isolation observation is a pre-existing backend limitation, not a capability granted or repaired by this UI. No broadening of routes, roles, queries or data sources is authorized.

## 1. Tables and submitted search

![Selected A tables](management-workspace-assets/selected-a-lists.svg)

The editable 1440px light-theme SVGs preserve the selected conversation artwork. All records/counts are illustrative. The textual contracts below govern implementation details not visible in a static image.

One toolbar contains an accessible search field, `查询`, `重置`, `刷新` and, for writable key management only, `新增密钥`. The input hint is `名称 / 密钥 ID 后四位` for keys and `姓名 / 用户标识 / 邮箱` for users. Submit through one form handler for Enter/button; reset returns to the complete current authorized array. Search submission is local, not another HTTP read.

Maintain draft input separately from submitted text. Match a trimmed, case-insensitive substring against name/masked suffix for keys, and name/identifier/mail for users; an empty query matches all. Never search the full key ID or Secret. Refresh reapplies the last submitted query rather than unsubmitted text. Counts distinguish matched count from returned count, e.g. `匹配 1 / 3 位可见用户`. A successful empty dataset and an unmatched query remain distinct. Preserve API order; no fabricated sort or server page parameters.

| Screen | Table columns | Internal identity |
|---|---|---|
| Keys | Name, masked key ID, creation time, `详情` | numeric `id` |
| Users | Name, identifier, mail, enabled/disabled text tag, `详情` | `userId` |

Keep the existing timestamp formatter/local time convention; invalid/missing timestamps display `—`. Status is derived only from `enabled`, with text `已启用` / `已停用` and green/neutral tags. Missing invalid values display `—`, not a guessed status. Name is first and emphasized. Row action is a real focusable button; the row itself is not a second navigation target. No selection checkboxes or bulk toolbar.

Names and mail are ellipsized in bounded columns with an accessible full-text tooltip; drawers wrap long text. Use a minimum-width table with contained horizontal scrolling at narrow widths. No fixed desktop height creates a page-sized empty area for short results. Large arrays use a bounded vertically scrollable table with sticky header, not invented server pagination. Performance for large responses is acceptance work; remote paging would need a separate backend contract.

```plantuml
@startsalt
{
密钥管理
{ "名称 / 密钥 ID 后四位" | [查询] | [重置] | [刷新] | [新增密钥] }
{# 名称 | 密钥 ID | 创建时间 | 操作
官网部署 | ****A7K2 | "2026-11-28 10:30" | [详情]
素材存储 | ****B9M4 | "2026-11-24 14:10" | [详情]
活动站点 | ****C3P8 | "2026-11-20 09:00" | [详情] }
"共 3 项密钥"
}
@endsalt
```

```plantuml
@startsalt
{
用户管理
{ "lin.xiao" | [查询] | [重置] | [刷新] }
{# 姓名 | 用户标识 | 邮箱 | 启用状态 | 操作
林晓 | lin.xiao | lin.xiao@example.com | 已启用 | [详情] }
"匹配 1 / 3 位可见用户"
}
@endsalt
```

## 2. Detail drawers and read lifecycle

![Selected A drawers](management-workspace-assets/selected-a-drawers.svg)

Use a right-side Element Plus drawer, desktop width 480px and maximum viewport width 100%. Details use only the selected loaded row; no per-row or new detail request. Key details show name, masked ID and creation time, with a separated `删除密钥` section only when writable. User details show name, userId (`用户编号`), identifier, mail and enabled state. Omit role and mutation controls entirely.

Drawer close button, Escape and backdrop dismiss read-only details; return focus to the invoking row action if it still exists. Preserve submitted search and list scroll on close. Capture row identity, never array index. Search submit/reset, reload, loss of permission, identity change and disposal close and clear details; delayed reads cannot reopen them. Refresh clears old rows before showing loading, and re-enables actions only after current success.

Reuse useReadList for its unpaged request ownership. Extend reload with a typed return outcome (`loaded`, `failed`, `forbidden`, `skipped` or `stale`) so mutation callers can distinguish acknowledgement from refresh failure. Existing callers may ignore the return value. Add an optional, default-off forbidden-error classifier to classify 20002 alongside 403 for these two callers; retain existing behavior for all other callers. Define it from `error.response.status` and `error.response.data.errorCode`, not envelope code alone. Reset local query, selection, form and operation-context ownership when username/roles/permissions change. A monotonically increasing view epoch owns local post-mutation callbacks; invalidate it on account/permission change and disposal. Transport cancellation alone is not ownership.

```plantuml
@startsalt
{
{ "Key table under backdrop" | {
密钥详情
官网部署
{ 密钥 ID | ****A7K2 }
{ 创建时间 | "2026-11-28 10:30" }
"Secret 不在此处展示。"
"项目引用中的密钥无法删除。"
[删除密钥]
[关闭]
} }
}
@endsalt
```

```plantuml
@startsalt
{
{ "User table under backdrop" | {
用户详情
林晓
{ 用户编号 | 102 }
{ 用户标识 | lin.xiao }
{ 邮箱 | lin.xiao@example.com }
{ 启用状态 | 已启用 }
[关闭]
} }
}
@endsalt
```

## 3. API adapters and display projection

Existing API shapes are unchanged:

| Method/path | Permission / payload | Response and interpretation |
|---|---|---|
| GET /v1/access_key | ACCESS_KEY_READ; no query/body | AccessKeyListResponse.accessKeys, full returned array |
| GET /v1/user | USER_READ; no query/body | UserListResponse.users, existing visible array |
| POST /v1/access_key | ACCESS_KEY_WRITE; AccessKeyUpsertRequest `{name, accessKeyId, accessKeySecret}` | EmptyResponse, inside PagerResponse with code 200; created row ID is not returned |
| DELETE /v1/access_key/{accessKeyId} | ACCESS_KEY_WRITE; captured numeric row `id`, no body | EmptyResponse; success means deletion, not refresh success |

Add typed `addAccessKey(request)` and `deleteAccessKey(id)` to the handwritten adapter. Keep getAccessKeys unchanged for project creation and any other callers. Validate mutation response envelope `code === 200` with an object `data` before acknowledgement; malformed responses are ambiguous and never reported as successful. Existing server response advice is the envelope owner; no new business success code is invented. GET uses the established client convention.

Project raw key responses immediately into a UI-only type `{id, name, createAt, maskedId}`. Retain numeric id internally and mask ID to `****` plus last four characters (missing ID becomes `—`); never spread raw rows into reactive table/detail state. Do not store/display/copy returned accessKeySecret or full accessKeyId. The transport still carries the existing backend response; this is display minimization, not a server-secret-removal claim. Credential entry exists only in the new-key form and its in-flight request, never in localStorage, route queries, logs, error text or persisted stores.

## 4. New-key form

![Selected A operation and state sheet](management-workspace-assets/selected-a-states.svg)

Use a viewport-bounded centered dialog, desktop width 676px, responsive maximum `calc(100vw - 32px)`, scrollable body and visible footer. It registers existing Aliyun credentials; it does not generate a pair or validate connectivity. Fields are name, Access Key ID and password-type Secret without a reveal/copy control.

| Field | Condition | Literal message | Timing |
|---|---|---|---|
| name | trim is nonempty | `请输入名称。` | blur and submit |
| accessKeyId | trim is nonempty | `请输入 Access Key ID。` | blur and submit |
| accessKeySecret | trim is nonempty for required validation | `请输入 Secret。` | blur and submit |

Trim name/ID in payload; preserve entered Secret bytes. No unsupported provider-format, length, duplicate or connectivity validation is claimed. Backend request fields are non-null strings but have no Bean Validation constraints; these required checks are a frontend usability contract. No organizationId is sent: the backend uses caller organization from JWT.

Submit acquires a synchronous operation guard before await; recheck role/read/write permissions and view epoch inside handlers. Freeze payload and target identity. While submitting disable fields, duplicate submit, cancellation, X, Escape and backdrop closure. Register a local busy route guard before the dirty guard and reject voluntary route navigation while submitting; no global editor-operation owner is repurposed for key operations. Identity/permission loss or forced auth logout clears sensitive fields and invalidates local callbacks; already sent operations cannot be revoked.

For a nonempty form, close/cancel and shell navigation reuse useUnsavedChanges / withUnsavedPreflight and the existing `继续编辑` / `放弃修改并离开` confirmation. Register one dirty source for this management route, active only while the dialog contains input. Its snapshot is a non-sensitive empty/nonempty marker, not credential text; no second registry or credential baseline is created. Initialize the shared snapshot against the empty form before opening for input. Successful save or explicit discard clears fields and resets that marker. A clean form closes immediately. Native reload warning follows the existing dirty behavior. In-flight request bodies must be released after settlement.

On acknowledged success: clear fields, close dialog, show `密钥已新增。` once, then reload with the submitted search preserved. Do not infer or select the new row from name/suffix; POST returns no ID and duplicates are not excluded by the backend. If search hides it, keep the match count accurate. Refresh failure reports `密钥已新增，列表刷新失败。`, with read-only retry, not resubmission.

On explicit business/validation rejection before acknowledgement, preserve inputs for correction and rely on the shared HTTP error message once. On timeout/network loss, HTTP 5xx or malformed acknowledgement, show persistent `结果未确认，请关闭并刷新列表核对。`; disable repeated save for this attempt until the form is closed and data reloaded. Allow explicit close with the existing discard preflight, then clear inputs. No idempotency key or duplicate-prevention guarantee exists. Do not automatically retry POST; preserve the existing global 401 refresh/replay contract, without adding another replay mechanism or changing HTTP globally. Test that authentication replay separately from page-level double-submit exclusion.

```plantuml
@startsalt
{
新增密钥
"填写已有的 Access Key 凭据。"
{ 名称 * | "官网部署" }
{ Access Key ID * | "输入 Access Key ID" }
"请输入 Access Key ID。"
{ Secret * | "••••••••" }
"Secret 仅用于本次提交，不提供回显或显示按钮。"
{ [取消] | [保存] }
}
@endsalt
```

```plantuml
@startsalt
{
{ "保存中…" | "正在提交，请稍候。" }
{ "结果未确认，请关闭并刷新列表核对。" | [关闭] }
{ "密钥已新增，列表刷新失败。" | [重试] }
未保存的修改
{ [继续编辑] | [放弃修改并离开] }
}
@endsalt
```

These are mutually exclusive dialog/feedback states, not simultaneous messages. Initial required validation focuses the first invalid input. Canceling discard restores focus and all input. Submission errors must not echo entered credentials.

## 5. Delete and recovery

Deletion is reached only from a readable key drawer with ACCESS_KEY_WRITE. The confirmation names the key and masked suffix, warns that deletion cannot be undone and project references prevent deletion, and initially focuses `取消`. Enter/Space confirmation acquires the same page-level key-mutation guard synchronously. Freeze numeric `id` and identity/epoch. Never interpolate masked ID or provider ID into the DELETE path.

Cancel/close is isolated from the API/reload pipeline with isConfirmationCancel. After confirmation, block repeated delete and target changes until completion. Reload and new-key actions are disabled during either mutation; reads cannot change its target. A dedicated controlled confirmation dialog is permitted to ensure loading and close blocking; no general confirmation framework is required.

Backend errors: 30001 means missing row, 30002 means another organization's key, 30003 means project reference prevents deletion, 20002 means permission denied; see [existing error references](../../doc/backend_error/access_key/README.md). Use shared HTTP toast once. For 30003 retain drawer/row and show inline `该密钥仍被项目使用，请先处理项目引用。`; do not invent a reference list/link. For 30001 offer read refresh to clear stale data. For 30002/20002 remove actionable details and reload only if read permission remains; classify business permission refusal as denied rather than repeatedly refetching. For 30002, permit at most one explicit authorized refresh; do not promise revoked data still exists. HTTP 403 follows existing global routing and clears local data.

Acknowledged success closes confirmation/drawer, removes the captured row locally and shows `密钥已删除。` once, then refreshes. Refetch failure does not restore the removed row or relabel deletion as failure; show `已删除，列表刷新失败。` and an explicit GET retry. Timeout/network/5xx ambiguity leaves result unconfirmed and blocks repeated deletion until a fresh GET; do not silently restore or automatically resend. Read refresh is the recovery path, and does not prove that the first request was never accepted.

```plantuml
@startsalt
{
"删除「官网部署」？"
"密钥 ID：****A7K2"
"删除后无法撤销。若仍被项目引用，删除将被拒绝。"
{ [取消] | [确认删除] }
}
@endsalt
```

```plantuml
@startsalt
{
{ "删除中…" | "请稍候。" }
{ "该密钥仍被项目使用，请先处理项目引用。" | [关闭] }
{ "结果未确认，请刷新列表核对。" | [刷新] }
{ "已删除，列表刷新失败。" | [重试] }
}
@endsalt
```

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Creating: Validated create
    Idle --> ConfirmingDelete: Delete action
    ConfirmingDelete --> Idle: Cancel
    ConfirmingDelete --> Deleting: Confirm once
    Creating --> Refreshing: Acknowledged success
    Deleting --> Refreshing: Acknowledged success
    Creating --> Idle: Explicit rejection
    Deleting --> Idle: Explicit rejection
    Creating --> Unconfirmed: Ambiguous result
    Deleting --> Unconfirmed: Ambiguous result
    Unconfirmed --> Refreshing: Close and explicitly read
    Refreshing --> Idle: Success or read failure
```

The visual disabled/loading state is derived from a reactive operation owner. Always release busy state in finally for the owned context; a stale operation cannot clear a newer account's state. Persistent unconfirmed/read-failure state remains separate from busy.

## 6. Read states, permissions and responsive behavior

The operation-state SVG above illustrates the independent states. Display precedence is denied, loading, failed, successful-empty, search-empty, populated. Do not flash an empty state during reads. Failure blocks old records and detail actions; retry uses current identity and the last submitted search, with one GET. Local filtering does not issue requests. No new permissions are inferred from list success.

```plantuml
@startsalt
{
{ "正在读取可见数据…" }
{ "尚无密钥" | "添加用于项目的接入凭据。" | [新增密钥] }
{ "尚无可见用户" | "当前没有可显示的用户。" }
{ "没有匹配结果" | "未找到与‘市场部’匹配的记录。" | [清空搜索] }
{ "读取失败" | [重试] }
{ "暂无查看权限" | [返回项目] }
}
@endsalt
```

These are mutually exclusive replacements for table content. Key-empty creation follows write permission; the user empty state never offers invitation/creation. Business denial 20002 must not become a successful empty response or generic retry loop. Existing 401/403 routing remains authoritative; denied rendering is a fallback for mounted/preflight states.

Route roles remain OWNER/ADMIN; exact reads are ACCESS_KEY_READ and USER_READ. Key creation/deletion require ACCESS_KEY_WRITE in both reactive rendering and handler checks. Read-only key drawers omit the entire deletion section and the create action, including empty-state create. Do not broaden management flyout visibility. Permission/identity changes close dialogs and drawers and invalidate pending results immediately.

At 1440px use the selected 128px shell, 24px body gutters, 32px controls, light Element Plus tokens and primary #409EFF. Preserve existing theme preference in implementation; SVG light presentation is not a theme migration. Wrap the toolbar before controls collide, retain visible accessible labels, use horizontal table scrolling rather than clipped actions, and fit drawers/dialogs within narrow viewports. At the shell's <=760px breakpoint use its existing drawer navigation; do not create a second navigation behavior. Long field values wrap in details. Dialog footer remains reachable at reduced height. Focus is trapped while modal, restored on close, and maintained on errors; status uses text as well as color. Chinese/English locales cover all added strings.

## Concrete frontend changes

All proposed new paths are relative to the frontend checkout; preserve concurrent edits.

| File | Responsibility |
|---|---|
| src/views/management/accessKeys.vue | Keep route wrapper, render the enhanced key component. |
| src/views/index/components/AccessKeys.vue | Table/toolbar, masked UI projection retaining numeric id, query, detail and create/delete integration; do not add this component back onto the homepage. |
| src/views/management/users.vue | Local query, enabled tags, visible counts and read-only detail drawer. |
| src/views/management/components/AccessKeyDetailDrawer.vue (new) | Key read fields and permission-gated delete entry. |
| src/views/management/components/AccessKeyCreateDialog.vue (new) | Sensitive draft, validation and controlled submitting/unconfirmed states; emit acknowledged success only. |
| src/views/management/components/UserDetailDrawer.vue (new) | Read-only user fields without fabricated roles. |
| src/composables/useManagementQuery.ts (new) | Draft/submitted local query, normalized matching and match counts over authorized arrays; no HTTP or global cache. |
| src/composables/useAccessKeyManagement.ts (new) | One reactive mutation owner, context epochs, captured targets, confirmation, acknowledgement vs reload feedback and recovery. |
| src/composables/useReadList.ts | Typed reload outcome and optional denial classifier for 20002; default callers retain their data/loading behavior, with no paging rewrite. |
| src/api/accessKey.ts | Add existing POST/DELETE adapters and checked mutation acknowledgement; keep GET shape unchanged. |
| locales/zh-CN.yaml, locales/en.yaml | Matching management labels, validation, counts, operation/unconfirmed/read states. |
| tests/management-workspace.test.mjs (new) | Behavioral checks using existing Node/Vite SSR testing conventions. |

No backend, generated schema, HTTP-global behavior, shell redesign, infrastructure or doc/ changes are required. Existing unsaved/operation utilities are consumed rather than rewritten. No release index exists for this POC directory, so none is created or changed.

## Implementation order and acceptance

1. Recheck instructions, HEADs and dirty work. Confirm shared shell/reliability exports before integration; preserve unrelated state and locales.
2. Add typed key mutations and pure projection/search helpers, then query-driven tables and user enabled tags without changing routes or other raw GET callers.
3. Add detail drawers with real modal/focus behavior; close them on read invalidation, submitted-query change and permission/identity loss.
4. Add new-key dialog and shared dirty preflight; wire one reactive mutation owner for create/delete. Complete ambiguous-result and refresh-failure recovery before exposing writes.
5. Add zh/en strings and responsive/focus behavior; run scoped behavioral checks and local browser acceptance with synthetic fixtures.

Planned checks (not executed during planning):

| Check | Required evidence |
|---|---|
| Local search | Enter/button invokes one handler and no GET; case/whitespace handling, name/suffix vs full-ID exclusion, mail/identifier match, reset and counts. Refresh applies submitted search, not draft text. |
| Projection/details | Numeric key row ID preserved; raw full ID/Secret absent from UI state and snapshots; details make no GET. All user fields including enabled map correctly; no role inference. Missing values/long names/mail remain legible. |
| Read ownership | Delay old account response past a new identity, dispose during pending read and revoke permissions; no stale records/dialogs/actions appear. Distinguish empty, unmatched, failure, 20002 and 403. Other useReadList callers retain default behavior. |
| Create | Required checks, original Secret bytes, exact three-field payload, caller organization used by existing API; double-click produces one component request. Valid/malformed response, explicit refusal, timeout, success followed by GET failure, search hiding new row. |
| Sensitive draft | X/Escape/backdrop/cancel/navigation/logout share existing dirty preflight; cancel keeps input, discard clears it. No secrets in browser persistence, logs or registry. Submitting blocks modal closure/voluntary routes; identity/forced-auth changes invalidate callbacks. |
| Delete | Numeric row ID, cancel with zero writes, repeated confirm with one request; 30001/30002/30003/20002/403, timeout and explicit recovery. Success then failed GET never restores deleted row or reports deletion failure. |
| Existing auth | One-time shared 401 refresh/replay remains unchanged; page does not add retries. Non-auth POST ambiguity never automatically resends. Replayed callbacks cannot duplicate UI success or apply across identities. |
| Browser | 1440px and narrow/short desktop, both locales/themes, keyboard-only modal focus/restore, long text, enabled/disabled tags, readonly views, empty/loading/retry/forbidden states and bounded table scrolling. |
| Regression | Existing homepage, key selector/project creation, management route/flyout gates and shared editor draft behavior retain their contracts. No new eager home reads or writes. |

At implementation start, verify the current test filenames before selecting regression commands. Run from the frontend checkout: `node --test tests/management-workspace.test.mjs`, relevant existing home/editor/navigation/workspace tests, `pnpm typecheck`, non-fixing scoped `pnpm exec eslint <changed-source-files> --max-warnings 0`, scoped `pnpm exec stylelint <changed-vue-style-files>`, and `pnpm build:staging`. Do not run whole-tree auto-fixing lint. Record unrelated baseline failures separately. No API generation or backend restart/build is required for unchanged APIs. Browser mutations use isolated local fixtures only; no staging/production acceptance writes are authorized by this plan.

## Rollout, rollback and remaining boundaries

Frontend-only rollout follows successful local checks. No schema, migration SQL or existing-data conversion is required. Reverting these scoped frontend changes restores the prior table screens but cannot undo a created/deleted key or recover discarded credentials. Existing backend authorization and transport response content are unchanged.

The bounded frontend design has no unresolved product choice. Existing user-list organization isolation, PUT authorization, user administration and secret-free transport would require separately scoped backend decisions; they are excluded rather than silently repaired or declared verified. A production security/tenant-isolation acceptance claim cannot be derived from this plan.

Plan verification is limited to owning-source inspection, asset preservation, local path/link checks, scoped diff review and Chinese-literal review. The selected SVGs were rasterized and visually inspected during design. No application build, service startup, test execution, authenticated E2E, deployed-runtime or human acceptance is claimed. The user subsequently authorized implementation of the bounded frontend scope. Reference-document synchronization remains excluded.


## Local implementation record — 2026-12-03

The selected frontend scope was implemented on existing `develop` at HEAD `8a1bf2c38596b1920c3032851301fb7759970d8e`; the plan remains on `master`. The backend was not changed by this topic. No branch switch, commit, push, schema generation, backend restart or deployment was performed. Concurrent plan, shell, authentication, onboarding and locale work was preserved.

Delivered:

- Key and user tables with submitted local search, visible/matched counts and controlled detail drawers; user enabled state is read-only and roles remain absent.
- Typed POST/DELETE adapters using existing APIs, numeric row IDs and validated acknowledgement envelopes. Raw GET remains compatible with project creation; the management UI retains only masked key display fields.
- One reactive key-operation owner with captured identity epochs, overlap exclusion, explicit ambiguity recovery and acknowledgement separated from subsequent refresh. Sensitive inputs are cleared on success, discard, context loss, deactivation and disposal.
- Existing dirty preflight integration for key entry, close blocking during writes, permission-aligned actions and shared HTTP error handling. No credential persistence or returned Secret display was added.
- A small `useReadListState.ts` extraction behind useReadList provides testable ownership and typed reload outcomes. The optional classifier and enabled predicate preserve default callers and add manager-role enforcement only for these callers. Shared toolbar/content components and `management.css` avoid duplicating responsive/read-state markup. Chinese/English management strings were appended without replacing other topics' locale edits.

Local verification:

- Fourteen management behavior tests passed. Coverage includes display projection and search exclusions, submitted queries, malformed acknowledgements, stale reads, default versus opt-in permission classification, immediate revocation clearing, mutation exclusion, Secret-byte preservation, refusal versus ambiguous outcomes, refresh failure after acknowledgement, numeric delete target, business errors and cross-account pending operations.
- Forty combined management/home/editor-reliability/navigation/workspace tests passed. No application acceptance claim is derived from these tests alone.
- `pnpm typecheck` and `pnpm build:staging` passed. Scoped non-fixing ESLint with zero warnings and scoped Stylelint passed; git whitespace checks passed. Initial local type/event and property-mutation lint failures were corrected before the passing checks. Build output was local only; existing Node/Browserslist toolchain warnings were non-blocking.
- Browser acceptance used a temporary loopback-only Vite frontend and synthetic API, never the CMS backend. Confirmed local substring search/counts, masked key details, project-reference delete refusal (30003), required form validation, preservation after canceling discard, successful key creation, user enabled/disabled rendering and details, Escape close with focus returned to the invoking detail button, read-only hiding of create/delete controls, desktop 1440px and narrow 720px drawer/table behavior, deletion success followed by GET failure with accurate feedback, explicit read recovery to successful empty state, and 20002 denied rendering.
- Synthetic request logs contained one key POST and two numeric key DELETE paths (one refused, one accepted), consistent with the explicit browser actions. No credential bodies were logged. No per-row detail endpoints were introduced.
- The first local Vite setup used a symlink root that failed to transform TypeScript; using the resolved checkout root corrected the temporary harness. During browser work concurrent shell edits briefly caused a duplicate-declaration hot-update failure and reset the test page. Those unrelated files were not edited here; after that concurrent edit settled the page was reloaded and acceptance continued. These interruptions were not counted as application passes.

The temporary services and browser tab were stopped/closed after verification; the viewport override was reset. Remaining unverified boundaries include authenticated real-backend E2E, full zh/en and dark-theme browser coverage, every browser-unload/cache/logout path, exhaustive 401 refresh/replay scenarios and deployed/human acceptance. The shared HTTP authentication behavior was not changed by this topic. Pre-existing backend ownership and response-content limitations remain as recorded above. No post-implementation independent review has been performed.
