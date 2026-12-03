# Home Workbench Redesign — Design POC

## Status and target

Implementation scope confirmed by the repeated explicit implement-plan request on 2026-12-02: alternative A, separate management destinations, omission of Secret display, and unchanged backend role visibility. The explicitly requested target is `plan/poc/`; no release is allocated. Alternative A is selected for implementation using the recommended scope stated immediately before that request. This document preserves the design discussion and defines the proposed frontend behavior; the scope resolutions are recorded below. Local implementation is recorded below; production acceptance is not claimed.

This proposal follows the [Pure Admin migration](frontend-pure-admin.md). The current source uses Pure Admin with Element Plus, rather than the older VAB shell described in the root repository guide.

## Goal and scope

The home screen should support identifying a project, opening its content, and understanding its current setup and deployment state. Project work should occupy the primary content area. Access keys and organization users should be reached through separate permission-gated management routes.

In scope: home information architecture, comparable design alternatives, search and state filtering, project shortcuts, state handling, and a proposed destination for displaced management panels. Out of scope: deployment pipeline changes, permission expansion, database changes, new analytics, content-change detection, template semantics, and application implementation. No backend companion plan is proposed until an actual backend change is selected.

## Source evidence

Inspected frontend HEAD: `3045253daffd1986d409980ffc543066112669bb`; backend HEAD: `badcd88ede46a7b27cbe7bea6240e18817eb69fa`. Both source working trees were clean at inspection. The plan checkout already had unrelated `.gitignore` edits and untracked `write-plan` skill entries; these are preserved.

| Source | Observed contract |
|---|---|
| [Home view](/source/pager-frontend/src/views/home/index.vue) | Welcome heading, projects and access keys in half-width columns, followed by a users table. Users are fetched on mount with `USER_READ`. |
| [Projects panel](/source/pager-frontend/src/views/index/components/Projects.vue) | Fetches the entire list; displays creation time before name, identifier, region and raw state. Creation is gated by `PROJECT_WRITE`. |
| [Access keys panel](/source/pager-frontend/src/views/index/components/AccessKeys.vue) | Renders `accessKeySecret` directly. |
| [Project routes](/source/pager-frontend/src/router/modules/project.ts) | Article lists and project detail already have direct routes. Add-project uses manager roles; content routes allow all declared roles. |
| [Project functions](/source/pager-frontend/src/views/project/componets/ProjectFunctions.vue) | Content buttons use `ARTICLE_READ`, `ARTICLE_LIST_READ`, and `PROJECT_DEV`. Publishing and destructive settings live within the project. |
| [Project API adapter](/source/pager-frontend/src/api/project.ts) | `getProjects()` wraps `GET /v1/project`. |
| [Project controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ProjectController.kt) | `GET /v1/project`, `@Permitted(UserPermission.PROJECT_READ)`, `@Operation(summary = "Get all projects of an organization.")`. |
| [Project service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/ProjectService.kt) | `getByPage` returns organization projects only for OWNER/ADMIN; other roles return an empty list. The method name does not establish server pagination. New projects use revision zero. |
| [Project DTO](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/entity/ProjectEntity.kt) | List data includes `projectId`, `name`, `identifier`, `state`, revisions, and nullable template/navigation roots. |
| [Configuration](/source/pager-frontend/public/platform-config.json), [theme](/source/pager-frontend/src/style/theme.scss) | Horizontal layout, blue `#409EFF`, configurable theme with dark mode enabled in current defaults. Concepts deliberately show the standard light palette. |
| [Package scripts](/source/pager-frontend/package.json) | Vite/pnpm, `typecheck`, `build:staging`, and `openapi` exist. No API schema change is proposed, so regeneration is unnecessary. |
| [Chinese locale](/source/pager-frontend/locales/zh-CN.yaml), [English locale](/source/pager-frontend/locales/en.yaml) | Existing localization destinations for new home labels. Current home copy is hard-coded Chinese. |

Evidence is static source inspection. No running UI, authenticated data, production behavior, builds, or acceptance writes were checked for this POC.

## Design alternatives

All SVGs are editable 1440px desktop concepts, rendered and visually inspected during the preceding design discussion. Names, states and revisions are illustrative. The management menu is proposed, not an existing route. Raw values, progress percentages and production availability must not be inferred from the illustrations.

### A — Project cards (recommended)

Each project provides its identity, readable state, separate revision values and an applicable primary action. This favors a modest number of visually identifiable projects. At narrower desktop widths, reduce the number of columns while preserving card content and action order. Use at most three columns rather than stretching cards indefinitely.

![Alternative A](home-workbench-assets/alternative-a.svg)

```plantuml
@startsalt
{
{ 首页 | 管理设置 | 账户 }
{ 项目工作台 | [新增项目] }
{ "搜索项目名称或 ID" | ^全部状态^ }
{
{ 企业官网 | 品牌展示站 | 产品资料中心 }
{ 已发布 | 模板解析中 | 待上传模板 }
{ "测试版本 r24 / 正式版本 r21" | 尚未发布 | 尚未发布 }
{ [管理内容] | [查看项目] | [进入项目] }
}
}
@endsalt
```

Ready projects use a content shortcut when the actor has content permission; otherwise use project detail. Setup/in-progress projects use project detail with explanatory status. A content shortcut must resolve to a concrete existing route, not an unspecified new content hub.

### B — Compact project list

The same projects and actions are presented as rows for fast scanning across a larger portfolio. Name precedes operational state and revisions; technical metadata is secondary. Search and filtering remain above the list. Any initial pagination is client-side over the returned list; no server pagination contract exists here.

![Alternative B](home-workbench-assets/alternative-b.svg)

```plantuml
@startsalt
{
{ 项目总览 | [新增项目] }
{ "搜索项目名称或 ID" | ^全部状态^ }
{#
项目 | 当前状态 | 测试版本 | 正式版本 | 操作
企业官网 | 已发布 | r24 | r21 | [管理内容]
品牌展示站 | 模板解析中 | 尚未发布 | 尚未发布 | [查看项目]
产品资料中心 | 待上传模板 | 尚未发布 | 尚未发布 | [查看项目]
}
}
@endsalt
```

### C — Selected-project workspace

A project selector remains visible beside content actions and revision information. This favors sustained work on one project. Selection persistence is optional and requires a decision: a stored ID must be scoped to account/organization and checked against the current response, with no stale project data shown after an account switch. The workspace and project detail responsibilities must be resolved before implementation.

![Alternative C](home-workbench-assets/alternative-c.svg)

```plantuml
@startsalt
{
{ 继续工作 | 管理设置 }
{
{ 我的项目
"搜索项目"
[企业官网]
[品牌展示站]
[产品资料中心]
[新增项目]
} |
{ 企业官网 | [项目详情]
已发布
{ [文章] | [文章列表] }
"测试版本 r24"
"正式版本 r21"
}
}
}
@endsalt
```

For an INIT selection, replace the content area with the upload-template guidance and project-detail action. For ZIP_UPLOADING or ZIP_ANALYSING, show the named state and a detail action; do not invent measurable progress.

## Proposed shared behavior

### Data, search and permissions

Use the existing `{ projects: ProjectEntity[] }` list response without extra per-project detail calls. Apply trimmed, case-insensitive substring matching against `name` and `identifier`; combine with exact state filtering. Empty search is unrestricted. Preserve the response order; do not label it as recent activity. The illustrative `r24` means a display prefix plus numeric revision, never a new API string field.

Fetch only with `PROJECT_READ`. Creation requires `PROJECT_WRITE` and the existing add-route role constraints. The primary content shortcut resolves first to `/project/{projectId}/articles` with `ARTICLE_READ`, then `/project/{projectId}/articleLists` with `ARTICLE_LIST_READ`; otherwise fall back to `/project/{projectId}`. Content readiness additionally requires `rootTemplateId` and a state at or after TEMPLATE_READY. This is a navigation rule, not a backend authorization grant; backend checks remain authoritative. C may expose both permitted content links explicitly.

There is no publish, delete or reset mutation on home. Upload guidance opens project detail. Existing project-level publish behavior is preserved. No RabbitMQ, consumer, rendering, OSS, CDN, retry/idempotency or schema change is proposed.

### State and revision presentation

| Existing value | Literal label | Home action family |
|---|---|---|
| INIT | `待上传模板` | Project detail/setup guidance |
| ZIP_UPLOADING | `模板上传中` | Project detail |
| ZIP_ANALYSING | `模板解析中` | Project detail |
| TEMPLATE_READY | `模板已就绪` | Permitted content shortcut or detail |
| WAIT_FOR_DEPLOY | `等待发布` | Permitted content shortcut or detail |
| DEPLOYING | `发布中` | Permitted content shortcut or detail |
| DEPLOYED | `已发布` | Permitted content shortcut or detail |
| Unknown value | `未知状态` | Project detail only |

Show `stagingRevision` and `productionRevision` separately. Zero means `尚未发布`; missing data is `—`, not zero. A revision mismatch must not be called unpublished content. DEPLOYED must not be interpreted as proof that both environments are published. A single global state cannot establish environment-specific completion. Pending state refresh is manual in this POC; automatic polling would require an explicit lifecycle and interval decision.

### Loading, empty, error and restricted states

Keep the heading and toolbar stable during loading; show skeleton cards/rows (or the selected-project panel skeleton for C). Never display zero projects as a completed result before the request resolves. A failed request replaces the data region with an inline error and `重试`; no automatic retry loop is proposed. Ignore obsolete results after a refresh, navigation or account change, and suppress duplicate in-flight refreshes. A 403 uses a restricted message with no retry affordance.

```plantuml
@startsalt
{
项目工作台
{
加载中 | "正在加载项目…"
请求失败 | "项目加载失败" | [重试]
没有项目 | "暂无可访问项目" | [新增项目]
筛选为空 | "没有匹配的项目" | [清除筛选]
权限不足 | "暂无项目查看权限"
}
}
@endsalt
```

Rows above represent mutually exclusive states. The create button appears only when authorized; without creation permission, no implied invitation or assignment workflow is introduced. With the current backend, DEVELOPER/CUSTOMER may receive an empty result even when they have PROJECT_READ; this must not be represented as an error or silently fixed by a client-side fallback.

At smaller widths, A becomes two then one column; B wraps secondary metadata beneath the name and keeps actions reachable; C stacks selector above workspace. Long names wrap to two lines with an accessible full label. State always has text, not color alone. Keyboard focus and control labels are required. Dark-theme verification is required during implementation even though these design images use light mode.

### Management destinations

Proposed routes are `/management/access-keys` and `/management/users`, registered in a new `src/router/modules/management.ts`. They are not implemented routes. Show each menu entry only for its exact read permission and constrain route roles using existing OWNER/ADMIN definitions; on direct access, recheck permission before fetching. Unauthorized actors must not trigger the corresponding request.

Move the current panels out of home only when their destinations are reachable. User management initially remains a read-only list with the current columns. The access-key page should show name, creation time and masked key identifier; omit the Secret column and do not add reveal/copy-secret actions. This is a frontend display reduction only: it does not guarantee that secrets are omitted from existing API responses. Backend response hardening, if selected, needs its own backend plan.

```plantuml
@startsalt
{
{ 管理设置 | [密钥] | [用户] }
{#
密钥名称 | 创建日期 | 密钥标识
示例密钥 | 2026-12-02 | ****1234
}
}
@endsalt
```

```plantuml
@startsalt
{
{ 管理设置 | [密钥] | [用户] }
{#
用户名 | 用户ID | 邮箱
示例用户 | example-user | example@example.invalid
}
}
@endsalt
```

The same loading/error/retry/permission patterns apply to these read-only destinations. Their final navigation placement and inclusion remain subject to selection below.

## Proposed file changes after selection

| File | Proposed responsibility |
|---|---|
| `src/views/home/index.vue` | Workbench layout; remove eager users and keys loading. |
| `src/views/index/components/Projects.vue` | Selected project presentation, filtering and explicit request states; avoid a second list fetch. |
| `src/views/home/projectPresentation.ts` (new) | Shared labels, revision formatting and primary-route selection. |
| `src/router/modules/management.ts` (new) | Permission-constrained management destinations. |
| `src/views/management/accessKeys.vue`, `src/views/management/users.vue` (new) | Read-only management wrappers and request states. |
| `src/views/index/components/AccessKeys.vue` | Remove plaintext Secret presentation; reuse from management wrapper. |
| `locales/zh-CN.yaml`, `locales/en.yaml` | Matching keys for new labels, empty/error states and accessibility text. |

Existing `src/router/modules/home.ts`, auth helpers and API modules should be reused without schema changes. The unselected C would additionally need a selected-project state module/helper; its location and persistence contract must be specified once C is selected. Code changes are limited to the selected scope recorded above.

## Implementation order and acceptance

1. Apply the scope resolutions below; retain B/C as comparison artifacts.
2. Add reachable management destinations and secret-display reduction before removing the home panels.
3. Implement one project-list request owner, explicit request states and presentation helpers.
4. Add selected layout, state-aware actions, filters, translations and responsive behavior.
5. Verify local `pnpm typecheck` and `pnpm build:staging`. Add focused tests for state/permission route selection, zero revisions, and combined filters; avoid snapshot tests of decorative layout.
6. Use controlled local fixtures for loading, populated, empty, no matches, failure/retry, 403, unknown state, long names and stale responses. Check keyboard navigation and both themes.
7. Perform authenticated read-only acceptance for OWNER, ADMIN, DEVELOPER and CUSTOMER against their actual visible projects. Verify home makes no users/access-key request, management requests are gated, and the moved pages remain reachable. Confirm no home action performs deployment or destructive writes.

The local implementation verification is recorded below. Authenticated real-data E2E, deployed runtime and human acceptance remain open. Rollback of a later frontend implementation restores the previous routes/layout without a database migration; removing destinations must not leave broken menu links. No release/index entry is added because `plan/poc/` has no established index file.

## Scope resolutions

- Implement A; B and C remain comparison artifacts.
- Implement the proposed management destinations and masking/omission behavior.
- Preserve DEVELOPER/CUSTOMER project visibility; any expansion requires a separate backend plan.
- C selection persistence is out of scope.

Implementation is proposed for the selected A scope. No backend/schema or deployment change is authorized.


## Local implementation evidence — 2026-12-02

Alternative A was implemented on frontend branch `develop`; this plan remains on `master`. Backend `develop` is unchanged. No API/schema/client generation changes were needed. Existing unrelated plan/skill changes were preserved; no commits or remote writes were performed.

- Home now owns only the project-list read, with local name/identifier search and exact state filtering, state-aware navigation, revision presentation, loading/error/empty/restricted states, and responsive theme-token styling.
- Read-only management routes, exact-permission menu filtering and navigation guards were added. Access-key rows retain only name, time and masked ID for display; Secret is omitted. Existing backend response contents remain unchanged.
- A shared `useReadList` composable invalidates obsolete results on account/permission changes and disposal and suppresses duplicate refreshes. `types/router.d.ts` now declares `requiredPermission` and top-level route roles.
- Current tooling supersedes the older skill examples: Vue/Vite/pnpm, `src/router/modules/`, `src/utils/http/`, and `locales/{zh-CN,en}.yaml` were used. Existing HTTP-wide 403 redirection to `/error/403` was preserved; local restricted-state handling does not override that redirect.
- Type checking, whole-source/build ESLint, scoped stylelint, staging compilation, and seven Node tests passed before the final review. Initial type/style findings were repaired. The final repeat after the last display adjustment also passed.
- Local Vite served successfully after the sandbox initially denied binding a loopback port. It was pointed only to a synthetic local API at loopback port 18080. No real credential or production data was used.
- Browser observations covered populated cards with three existing states, light and dark theme rendering, name/identifier search, combined search/state filtering, no matches and clearing, failed read and successful retry to empty, and both management pages. The key table showed only a masked identifier. The local request log confirmed no key/user list reads during initial home loading.
- Real-role/backend authorization, browser navigation into article editing, all responsive breakpoints, stale-response timing, and production acceptance remain unverified. No backend service, schema, deployment worker, OSS/CDN or remote environment was changed.

The Vite and synthetic API processes started for local verification were stopped at closeout. Final scoped diff whitespace checks passed.
