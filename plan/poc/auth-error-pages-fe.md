# Login, Organization Registration and Error Pages — Frontend POC

## Status and target

Created 2026-12-03. Alternative A (single-column forms and direct recovery actions) was selected by the user. The requested destination is `plan/poc/`; no release is allocated. Implementation was authorized on 2026-12-03 after the Copilot review returned Revise. The three Required findings are incorporated below. Implementation and verification evidence will be recorded separately; commit and deployment are not authorized.

The [workspace POC](project-workspace-fe.md) owns the 128px authenticated navigation frame and project context. The [operation reliability POC](editor-operation-reliability-fe.md) owns existing draft departure protection and mutation safety. Those contracts are reused without adding another draft registry or expanding authorization.

## Goal and scope

Unify login, organization registration, 403, 404 and 500 with the selected Pager light-theme visual language. Make field validation, submission, failure and recovery explicit while keeping existing API payloads and authentication semantics.

Included: `login/index.vue`, `register/index.vue`, the three `error/*.vue` pages, a shared public-page frame and status presentation, narrowly scoped HTTP feedback ownership, and safe in-memory recovery context.

Excluded: password recovery, verification codes, invitations, organization switching, new registration fields, automatic login after registration, role/project visibility expansion, backend or schema changes, changing token lifetime/storage, automatic mutation retries, publication changes, reference documentation synchronization and application implementation during planning. No backend companion or OpenAPI regeneration is required.

## Source evidence

Plan HEAD: `bacb153b7d168a11bcc9984e6ece357e2615a897`; frontend HEAD: `eeab930a14805279466121e50b5b9c2abb3c6042`; backend HEAD: `badcd88ede46a7b27cbe7bea6240e18817eb69fa`. These identify the baseline, not a clean tree. The plan tree already contains workspace edits and concurrent template plans/assets. The frontend contains workspace, locale, editor/reliability, resource-tree and template changes; the backend contains template service/DAO/error/test changes. Preserve all of them and recheck status before implementation.

| Owning source | Verified current behavior |
|---|---|
| [Login](/source/pager-frontend/src/views/login/index.vue) | Requires a user ID and password length of at least four; calls the user store, initializes routes and pushes `/home`. A single catch currently reports login failure for all phases. |
| [Registration](/source/pager-frontend/src/views/register/index.vue) | Five required fields; checks email syntax and four-character password minimum. Success reports registration and navigates to login. Loading alone is not a synchronous submission lock. |
| [User API](/source/pager-frontend/src/api/user.ts), [store](/source/pager-frontend/src/store/modules/user.ts), [auth](/source/pager-frontend/src/utils/auth.ts) | Login POST returns tokens; the store writes them and fetches `/v1/user/me`. Profile failure clears credentials. Remember-me uses the existing store/cookie behavior. |
| [Organization API](/source/pager-frontend/src/api/organization.ts), [controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/OrganizationController.kt), [request](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/request/OrganizationRegisterRequest.kt), [service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/OrganizationService.kt) | POST `/v1/organization/register` takes `organizationIdentifier`, `userIdentifier`, `name`, `mail`, `password`. Transactionally creates an organization and enabled OWNER user. `name` is assigned to both organization and user. Duplicate organization/user IDs are rejected. No idempotency key or registration-status endpoint exists. |
| [403](/source/pager-frontend/src/views/error/403.vue), [404](/source/pager-frontend/src/views/error/404.vue), [500](/source/pager-frontend/src/views/error/500.vue) | Each has a status illustration, message and root navigation button. |
| [Router](/source/pager-frontend/src/router/index.ts), [error routes](/source/pager-frontend/src/router/modules/error.ts), [remaining routes](/source/pager-frontend/src/router/modules/remaining.ts) | Only login/register are public. Error routes require authentication; fullscreen aliases `/access-denied` and `/server-error` reuse status views. `addPathMatch()` in `src/router/utils.ts` also registers a standalone catch-all 404; it uses the public brand frame when authenticated and retains the same login guard when unauthenticated. |
| [HTTP](/source/pager-frontend/src/utils/http/index.ts), [errors](/source/pager-frontend/src/utils/errorMessage.ts), [client](/source/pager-frontend/src/api/client.ts) | Central HTTP feedback maps `errorCode`, redirects 403 and manages refresh. Registration/login bypass token refresh. Business errors include 10002 and 20003 for duplicate IDs. |
| [Workspace context](/source/pager-frontend/src/composables/useProjectContext.ts), [context owner](/source/pager-frontend/src/utils/projectContext.ts) | Project context is cleared on unrelated destinations, including errors. It cannot simply be read after error navigation to recover the previous project. |

Evidence is static source inspection. Backend email uniqueness is not inferred from the presence of an error message mapping. No real registration or login requests were performed.

## Selected visual baseline

![Selected A](auth-error-pages-assets/selected-a.svg)

![Form states](auth-error-pages-assets/form-states.svg)

These editable SVGs were rasterized and visually inspected in the design discussion. The main sheet contains independent page/state examples, not one long product page. The prose below governs details omitted from the artwork, especially recovery gating and the shared registration name.

Use existing Element Plus roles: primary `#409EFF`, page `#f5f7fa`, white surfaces, primary text `#303133`, secondary text `#606266`, normal borders and 4–6px radii. Match the core B brand/type/control language. Public forms have no authenticated sidebar. Preserve the user's theme preference; the review assets use light mode.

At 1440px, center a card of approximately 504px with 32px padding and 400px-wide fields. Use 40px input/button heights, visible persistent labels and 24–28px titles. Allow a long registration form to scroll vertically; do not crop it through a fixed-height viewport. At smaller widths use a fluid card bounded by 16–20px page padding, with no horizontal scroll. Authenticated error bodies occupy the existing workspace frame without creating another sidebar; fullscreen aliases use the same status body in the public brand frame.

## 1. Login

Present `登录 Pager`, explanatory copy `已有组织成员，请使用自己的用户 ID 登录。`, user ID, password with visibility control, the existing remember-me checkbox, one full-width primary submit and `创建独立组织？ 注册新组织` linking to `/register`.

Retain `autocomplete="username"` and `current-password`; do not store entered passwords, include credentials in route/query/logs, or change remember-me persistence. Login does not take an organization ID.

```plantuml
@startsalt
{
  登录 Pager
  "已有组织成员，请使用自己的用户 ID 登录。"
  用户 ID
  "lin.chen"
  密码
  "********"
  [X] 记住我
  [登录]
  [注册新组织]
}
@endsalt
```

### Validation and submission

| Field | Condition | Literal feedback | Timing |
|---|---|---|---|
| User ID | Empty string | `请输入用户 ID` | Blur after interaction and submit |
| Password | Empty | `请输入密码` | Blur after interaction and submit |
| Password | Length below 4 | `密码不能少于4位` | Blur after interaction and submit |

Do not silently trim or normalize identifiers/passwords and thereby change current matching behavior. Use `el-form` rules and `el-form-item prop` for field feedback. Submit validates all fields, focuses the first invalid field and makes no request on failure. After a field has an error, changes revalidate it. Disable Element Plus automatic validation on rule-object changes; explicit submit/field validation owns failures so development rule-refresh diagnostics cannot print invalid field values. Server field errors clear when their field changes.

Use a synchronous operation guard acquired before asynchronous validation, with phases `idle`, `validating`, `authenticating`, `initializing`, `recovery`. Click and Enter share one submit handler. Disable inputs, checkbox, form-switch link and submit while validating/submitting; show loading copy only once a request starts. Release busy state in `finally` even on navigation/init failure. No automatic replay of a failed login POST.

Capture a plain payload snapshot before awaiting. Preserve inputs on login failure. Use a single persistent form-level error for credentials/network failures; field errors are reserved for locally verifiable validation. Do not add a second generic failure toast.

Separate authentication from workspace entry. If token/profile acquisition fails, preserve the store's credential cleanup behavior and display `登录未完成，请重试` or the existing mapped error. If authentication succeeds but `initRouter()` or navigation fails, display `已登录，但进入工作台失败。` with `重试进入工作台`; retry only initialization/navigation, never the login POST. An already-successful navigation ends the form's operation; stale callbacks from disposed instances must not change a later form.

```plantuml
@startsalt
{
  登录 Pager
  "用户 ID 与密码保持原值"
  "登录失败，请检查输入"
  [登录]
  --
  "登录中…"
  "输入与页面切换暂不可用"
  --
  "已登录，但进入工作台失败。"
  [重试进入工作台]
}
@endsalt
```

The sections above are mutually exclusive states. Recovery remains operable if the public-route guard prevents re-entering `/login`; it is rendered by the still-mounted login component until navigation succeeds. Do not clear valid credentials merely to display it.

## 2. Organization registration

Keep the five fields in one column, in current order. Explain `创建新组织及首位所有者账户。已有组织成员请直接登录。` and show permanent help under the name field: `此名称同时用于组织名称和首位用户名称。`. Do not invent separate organization-name input or membership registration.

The password uses visibility toggle and `autocomplete="new-password"`; use `type="email"`/`autocomplete="email"` for email without excluding valid addresses beyond the current validation rule.

```plantuml
@startsalt
{
  注册新组织
  "创建新组织及首位所有者账户。"
  组织 ID
  "acme"
  用户 ID
  "lin.chen"
  用户名
  "林晨"
  "此名称同时用于组织名称和首位用户名称。"
  邮箱
  "lin@acme.cn"
  密码
  "********"
  [注册组织]
  [返回登录]
}
@endsalt
```

| Field | Condition | Literal feedback | Timing |
|---|---|---|---|
| Each of five fields | Empty | `请输入组织 ID`, `请输入用户 ID`, `请输入用户名`, `请输入邮箱`, `请输入密码` | Blur after interaction and submit |
| Email | Does not match current `^[^\s@]+@[^\s@]+\.[^\s@]+$` | `请输入合法的邮箱地址` | Blur after interaction and submit |
| Password | Length below 4 | `密码不能少于4位` | Blur after interaction and submit |
| Organization ID | Server errorCode 10002 | `组织 ID 已存在，请修改后重试` | Rejected submission |
| User ID | Server errorCode 20003 | `用户 ID 已存在，请修改后重试` | Rejected submission |

No speculative availability checks, stronger password policy, identifier grammar or length limits are introduced. Validate locally before the existing POST; server validation remains authoritative. Map only established field codes and use the existing error-message mapper for other known business errors.

Reuse the same synchronous lock discipline as login. Freeze the payload/fields and navigation while submitting. On a definitive rejected response release the lock, retain input, focus the affected field and allow explicit resubmission after correction. No timed or automatic retry.

Established business rejection codes (including 10002/20003) take precedence over status classification. For network failure without a response or HTTP 5xx without an established business rejection, classify the result as unconfirmed rather than definitively failed: `尚无法确认注册结果，请先尝试登录。`. Keep input in memory and offer `返回登录`. An explicit secondary `修改后重新提交` may return to the form only after copy warns `上次请求可能已创建组织；重新提交可能提示 ID 已存在。`; never claim this is idempotent. Do not persist passwords/drafts across routes or reloads. Switching to login disposes the registration form, so do not promise input retention after leaving it.

On acknowledged success, show `注册成功，请登录` and navigate to `/login`; no token is created by the frontend. If navigation fails, show a stable success state and `前往登录`, which retries navigation only. Prevent a second registration after acknowledged success. Distinguish this from unconfirmed-result state.

```plantuml
@startsalt
{
  "组织 ID 已存在，请修改后重试"
  "其他输入保持原值"
  [注册组织]
  --
  "注册中…"
  "表单与返回操作暂不可用"
  --
  "尚无法确认注册结果，请先尝试登录。"
  [返回登录]
  [修改后重新提交]
  --
  "注册成功，请登录"
  [前往登录]
}
@endsalt
```

## 3. Feedback ownership and security policy

Add optional HTTP request metadata `errorPresentation: "global" | "inline"` (default global) in [HTTP types](/source/pager-frontend/src/utils/http/types.d.ts) and the Axios config typing used by the interceptor. The inline option suppresses central request-error toasts and HTTP 403 navigation for that request; the calling form owns the visible failure. It never suppresses credential cleanup, refresh policy or rejection. Refresh failure always clears credentials; shared refresh owns exactly one session-expired warning, including when initiated by an inline request. The waiting form suppresses its own error if the refresh handler has already presented that warning. Other callers retain existing HTTP 403 navigation and feedback. Backend `UserNotPermitted` (20002) is a business HTTP 400 under `CmsExceptionHandler`, not HTTP 403: preserve its existing mapped feedback without globally redirecting it. HTTP 403 capture applies only to an actual 403 response (including mocked acceptance); it is not evidence of a verified backend 403-producing endpoint.

Pass the option explicitly from the login and registration API adapters; extend the generic `call` helper with an optional final request-config argument for registration, preserving all existing calls. Propagate optional presentation to `getMe` only for the login store flow; other profile reads retain defaults. Keep error objects/status/errorCode intact for the page classifier. Do not change refresh/logout behavior or retry semantics. Remove page-level duplicate generic toasts from login and registration; success feedback must have one owner as well.

## 4. Error pages and safe recovery

Use a shared `StatusPage.vue` status body: large blue status number, concise heading/message and adjacent primary/secondary actions as selected in A. No permission application, support ticket, search or organization switcher is added.

| Status | Heading / body | Primary | Fallback |
|---|---|---|---|
| 403 | `没有访问权限` / `当前账户无法访问此页面。请联系组织管理员确认权限。` | `返回项目概览` only with verified readable context | `返回项目` to `/home` |
| 404 | `找不到这个页面` / `链接可能有误，或页面已被移除。` | `返回项目` to `/home` | None |
| 500 | `服务器暂时无法响应` / `本次页面读取失败，请稍后重新读取。` when safe source exists; otherwise `服务器暂时无法响应，请稍后返回项目重试。` | `重新读取` only with a known safe read destination | `返回项目概览` if verified; otherwise `返回项目` |

```plantuml
@startsalt
{
  { 403 | 没有访问权限 }
  "当前账户无法访问此页面。请联系组织管理员确认权限。"
  [返回项目概览]
  --
  { 404 | 找不到这个页面 }
  "链接可能有误，或页面已被移除。"
  [返回项目]
  --
  { 500 | 服务器暂时无法响应 }
  "本次页面读取失败，请稍后重新读取。"
  { [重新读取] | [返回项目概览] }
  --
  "服务器暂时无法响应，请稍后返回项目重试。"
  [返回项目]
}
@endsalt
```

These are separate pages/fallback states. No automatic countdown, browser-history back or `location.reload()` is used. Direct visits to `/error/500` and `/server-error` have no read target, so show only the safe fallback. Current HTTP 5xx/network errors remain inline in the owning page; do not globally redirect them to 500 and lose drafts.

### Recovery context ownership

Add `src/utils/errorRecovery.ts` with a small in-memory, one-transition context, not browser persistence. Its fields are `{ sourcePath, project?, identityVersion, destination }`, where `project` is a copy of a previously verified project descriptor. `identityVersion` belongs to the recovery owner itself, not `useProjectContext().identity()`: increment and clear it on login/logout or username/role/permission changes, never on ordinary/error navigation. Stage a candidate before navigation, commit only in successful router `afterEach`, and discard staged candidates on cancelled/failed navigation. Capture only when a router permission denial or existing authenticated HTTP 403 transitions to an error route. Read the already-resolved workspace project before routing clears it, and retain it only with `PROJECT_READ`. Do not infer ownership from the rejected request URL, query, referrer or stale last-selected project. The captured project is a convenience; destination reads remain server-authorized.

For guard denials capture the last successfully entered route, not the denied `to` destination. For HTTP denials capture the current route before navigation. Clear the committed context on logout/identity change, successful unrelated navigation or the next successful error transition that provides no verified context. Navigation cancellation preserves the current page and existing committed context. A direct URL/reload starts empty. Do not change `resolveWorkspaceRoute` to retain arbitrary stale project data through all errors; pass the validated error-only project descriptor to the shell, gate its links by existing permissions and never restore it into the general project association map.

For 500, a retry target may be set only by a future explicit read-failure caller using this helper, never from a mutation or an arbitrary string. In this POC the helper accepts only a typed project-overview destination created from a positive safe integer and an already-authorized project context. Retry navigates to `/project/{projectId}` to perform its normal reads; it never invokes a stored callback or repeats a POST. No new 500 redirect caller is required: direct 500 pages deliberately use the fallback. If a captured context is stale or absent, omit retry rather than displaying an inert control.

After a failed recovery navigation retain the error page, release its navigation lock and display `暂时无法返回，请稍后重试`. Prevent repeat clicks while navigating. If target navigation yields 403, replace the recovery record and fall back to `/home` to prevent a retry loop. Reuse existing route/draft departure protection for every action; do not bypass dirty-editor confirmation to show a cosmetic error page.

### Authentication and permissions

Keep the router public whitelist unchanged. Unauthenticated or expired-session requests to normal/fullscreen error routes go to login under the existing policy. Do not add public data reads or project enumeration. Global home remains the fallback even for roles whose project list is intentionally empty. Error rendering never implies access to the rejected resource or changes OWNER/ADMIN/DEVELOPER/CUSTOMER visibility.

The normal `/error/*` routes use the authenticated workspace. The standalone catch-all `PageNotFound` route and `/access-denied` / `/server-error` use the public brand frame without duplicating navigation. No catch-all route or authentication-policy change is required.

## 5. Accessibility and other states

Use real forms, associated persistent labels, `aria-invalid` and `aria-describedby` for field errors. Form summaries use a polite live region; do not repeatedly announce each keystroke. Focus first invalid input after submit; do not trap focus during an async request. Give status headings programmatic focus after navigation, preserve visible keyboard focus, and respect reduced motion. Decorative status numbers/illustrations must not duplicate accessible messages.

An untouched form is the empty state; no generic empty-data card is needed. Required/error messages occupy normal layout flow. While validating/submitting preserve geometry and show disabled controls. Long translated messages wrap; buttons stack at narrow widths. Test light mode and compatibility with existing theme preference without changing stored preferences.

## Concrete file changes and sequence

1. Add `src/components/AuthPageFrame.vue`, `src/views/error/components/StatusPage.vue` and scoped styles; reuse theme variables and the existing authenticated frame.
2. Add pure validation/outcome helpers in `src/utils/authForm.ts` and `src/utils/errorRecovery.ts`. Keep state page-local unless actual shared logic warrants extraction; no generic workflow framework.
3. Extend HTTP typing/feedback metadata, `src/api/client.ts`, `src/api/user.ts`, `src/api/organization.ts` and the login store flow only as described above. Preserve compatibility for existing callers.
4. Replace the two public page layouts with A; add form rules, operation locks, phase-specific recovery and registration outcome handling.
5. Replace the three error bodies; integrate narrow recovery capture in `src/router/index.ts` and `src/utils/http/index.ts`, with identity clearing from the existing user logout action. Integrate error-only shell context in `src/composables/useProjectContext.ts` and `src/layout/components/lay-sidebar/components/WorkspaceNavigation.vue` without weakening the workspace context rules. Recheck concurrent workspace edits before touching them.
6. Add all new literals to `locales/zh-CN.yaml` and `locales/en.yaml`; preserve concurrent additions. Add focused behavioral checks and run local acceptance below.

No data migration or backend rollout is involved. Frontend rollback restores the old layout/feedback but cannot undo organization registration or token issuance. It must not clear unrelated user theme/language/remember-me settings.

## Verification and acceptance

The following checks are required during implementation, not performed for this plan:

| Check | Required evidence |
|---|---|
| Validation | Empty fields, short password and invalid email send zero requests and focus the correct field; valid existing values are sent unchanged. |
| Concurrency | Rapid Enter/click before and during async validation sends one request; failure releases the guard and inputs remain. |
| Authentication | Login rejection, profile rejection/cleanup, successful login, route-init failure and navigation failure have distinct copy. Entry retry sends no new login POST. Remember-me retains current behavior. |
| Registration | Exact five-field payload; duplicate organization/user errors map to correct fields. Unknown business errors remain visible without a second toast. Success returns to login with no automatic authentication. |
| Uncertain result | Timeout, no-response and 5xx do not auto-resubmit. Explicit return-to-edit warns about possible prior creation; acknowledged-success navigation retry never repeats registration. |
| Feedback policy | Inline auth failures preserve HTTP rejection and security cleanup; unrelated requests retain global feedback/403 behavior. |
| Recovery | Direct error URL/reload, unknown project, forbidden project, identity change and stale context use `/home`; verified context uses the authorized project. Retry target never comes from URL/query or mutation. No history-back loops. |
| Routing | Both fullscreen aliases and all three error routes obey existing authentication policy. No project visibility expansion. Dirty editor departure cancellation preserves the editor/draft. |
| Presentation | Compare with selected A at 1440px; check shorter viewport and narrow width, long English/Chinese errors, password visibility, keyboard-only operation, disabled controls and accessible error announcements. |

Use isolated local mocks and synthetic fixtures for request counts and failures; never create real organizations or mutate staging/production for UI acceptance. Add focused asynchronous tests (for example `tests/auth-error-pages.test.mjs`) around payload snapshots, locks, outcomes and context invalidation; source-regex assertions alone are insufficient. Run `pnpm typecheck`, `pnpm build:staging` and non-mutating scoped `pnpm exec eslint <changed-files> --max-warnings 0`; do not use the repository's fixing lint scripts on unrelated work. Record baseline failures separately.

Original planning verification: owning sources, selected SVG assets and scope were inspected; only plan-local assets and this document were created at that stage. No application services, builds, automated acceptance tests, authenticated E2E or production checks were run. No material product decision remains open; implementation must verify router/feedback/context integration against the concurrent workspace changes. Formal independent review has not been requested.

## Local implementation record — 2026-12-03

The user authorized correction and implementation after the Copilot review. All three Required findings were incorporated: inline feedback explicitly owns both toast and HTTP 403 navigation policy while preserving authentication cleanup; error recovery uses its own identity epoch and commits only after successful navigation; the authenticated error routes, fullscreen aliases and standalone catch-all 404 have explicit shells. Business permission error 20002 remains HTTP 400 feedback; an actual HTTP 403 is handled separately.

Implemented on the existing frontend `develop` and plan `master` branches. Other chats continued work concurrently; final observed HEADs were frontend `8a1bf2c38596b1920c3032851301fb7759970d8e` and plan `a566b4ebcd9c943eb9bce38f4fa63067e5b89729`. Those are concurrent baseline commits, not commits created for this topic. This topic's changes remain uncommitted, unpushed and undeployed. The backend was not changed by this work; no schemas, generated clients, infrastructure or `doc/` files were edited.

Delivered: the shared brand frame, A's single-column login/registration pages, field validation/focus, synchronous submit exclusion, phase-specific login entry recovery, duplicate-ID field errors, unconfirmed registration outcomes and success navigation without resubmission. Registration success has one toast owner so confirmation remains visible after navigation. Error bodies share presentation and translated route titles; error-only project descriptors never repopulate the ordinary project context. The public whitelist and role/project visibility remain unchanged. Added `authPages` and `errorPages` keys in both locales while retaining concurrent additions.

Passed local checks:

- `pnpm typecheck`.
- `pnpm build:staging` (local output only); dependency age and Node experimental/deprecation warnings were non-fatal.
- Scoped non-mutating ESLint with zero warnings on the changed auth, error, API, HTTP, store, router and workspace integration files.
- `node --test tests/auth-error-pages.test.mjs tests/project-workspace.test.mjs`: 17 passing cases (seven new auth/recovery cases and ten existing workspace regression cases).
- `node --experimental-vm-modules --test tests/auth-http-feedback.test.mjs`: four passing cases exercising the actual transpiled HTTP interceptor with isolated dependency fixtures. Covered inline 403 rejection, global 403 recovery versus business 400, shared refresh failure warning ownership, and terminal inline profile 401 cleanup.
- Frontend and plan diff whitespace checks. Referenced source/asset paths were checked while planning.

Local Chrome verification used a loopback-only frontend at port 19066 and synthetic mock API at port 18866, with the API base explicitly overridden for that process. Confirmed required-field and email feedback, focus on the first invalid field, duplicate organization-ID feedback with retained input, acknowledged registration returning to login without authentication, login reaching the workbench, direct 403 fallback returning home, direct 500 showing no unsupported retry, standalone catch-all 404 using the public brand frame, logout followed by a protected error URL returning to login, and theme preference compatibility. At a 390px viewport the registration document width equaled the viewport width with no horizontal overflow; the long form remained vertically scrollable. The temporary viewport was restored and the verification tab closed.

Browser checking found and repaired a focus-timing issue: fields had to be visually re-enabled before focusing after failed validation, while retaining the synchronous lock until the operation exits. Concurrent HMR updates reset intermediate form state during inspection; only completed observed states and fixture request counts were accepted as evidence. An intermediate unrelated `AccessKeys.vue` type error disappeared after its owning concurrent work changed; the final typecheck passed without this topic repairing that file.

Acceptance limits: no authenticated real-backend E2E, real organization creation, exhaustive role combinations, browser-triggered init/navigation failure injection, end-to-end dirty-editor cancellation through every error path, production or human acceptance. Registration timeout classification and navigation/context cancellation were verified through focused tests rather than every browser scenario. A fresh independent review of the revised plan or final implementation has not been performed. Temporary local services were stopped after verification.
