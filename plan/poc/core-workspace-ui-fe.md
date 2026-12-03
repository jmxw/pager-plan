# Core Workspace UI Consolidation — Frontend POC

## Status and decision

Planning only, created on 2026-12-03. The explicit target is `plan/poc/`; no release is allocated. The user accepted the recommendation to retain alternative A from the three-way core-workspace discussion. A carries forward the previously selected B organization: one shared sidebar, overview/environment columns, article master/detail, and a wide editor with metadata on the right. The optional collapsed metadata editor from alternative C is not selected.

This document records the current visual decision and remaining consolidation work. It supplements [Project workspace](project-workspace-fe.md), preserving its implementation/review records, and reuses [Editor and operation reliability](editor-operation-reliability-fe.md). It does not reopen navigation architecture, introduce another operation owner, or mark existing implementation accepted. If an illustrative SVG caption conflicts with a behavioral contract, the contracts below and the owning companion apply.

![Selected alternative A](core-workspace-ui-assets/selected-a.svg)

The editable, 1440px light-theme SVG was rendered and visually inspected during design. It contains five screen examples followed by independent dialog/state examples; the latter are not permanent page sections. Data is illustrative. Button widths, whitespace, the simplified toolbar, and the sample title counter are illustrative rather than executable specifications. Keep the complete existing Quill toolbar and derive counters from actual input. Source-level permissions and internal recovery explanations in the state annotations are review notes, not product copy.

## Scope and ownership

In scope: shared navigation consistency, project overview, independent publish/settings destinations, article library, article editing, associated dialogs, responsive behavior and state presentation. Existing modules must be reused and only discrepancies repaired.

Out of scope: application implementation in this planning task; backend/schema/API changes; new production publication controls; task polling/history; autosave; bulk operations; role/project visibility expansion; home, management, authentication, article-list, template or navigation page-body redesign; `doc/` synchronization; commits, pushes and deployment. Existing template behavior remains governed by [Template tags](../common/template-tags.md).

[Project onboarding](project-onboarding-fe.md) owns ZIP setup/upload behavior and `ProjectSetup.vue`; retain its current overview integration. [Article-list workspace](article-list-workspace-fe.md) and [Template workspace](template-workspace-fe.md) own their respective page bodies. Shared files and locale additions require scoped edits against the latest working tree.

## Current source evidence

Static reinspection on 2026-12-03: plan HEAD `a566b4e`, frontend HEAD `8a1bf2c`, backend HEAD `e09506c`. Plan branch remains `master`; no branch/worktree change is requested. The plan already contains a modified project-workspace POC and concurrent design POCs/assets. The frontend contains extensive modified and untracked workspace, onboarding, management, authentication, API and test work. Backend status was clean. These are pre-existing work and are not owned or validated by this document.

| Owning source | Current behavior and planning consequence |
|---|---|
| [Project routes](/source/pager-frontend/src/router/modules/project.ts), [project view](/source/pager-frontend/src/views/project/project.vue) | Overview, publish and settings already share `project.vue` with route-derived modes; keep these routes and avoid duplicate wrappers. |
| [Project functions](/source/pager-frontend/src/views/project/componets/ProjectFunctions.vue) | Overview links/environment card, STAGING submission, reset/delete and `ProjectSetup` integration exist. `context.busy` is the shared operation lock. Consolidation should retain these integrations. |
| [Project information](/source/pager-frontend/src/views/project/componets/ProjectInformation.vue) | A legacy information component remains in the tree; the active workspace uses `ProjectFunctions`. Do not introduce a second live summary solely to use this component. |
| [Navigation](/source/pager-frontend/src/layout/components/lay-sidebar/components/WorkspaceNavigation.vue), [flyout](/source/pager-frontend/src/layout/components/lay-sidebar/components/WorkspaceFlyout.vue), [styles](/source/pager-frontend/src/style/workspace-navigation.scss) | 128px sidebar, 48px header, grouped flyouts, focus-aware delay and drawer styling exist. Preserve the previous review repairs. |
| [Articles](/source/pager-frontend/src/views/article/articles.vue), [preview](/source/pager-frontend/src/views/article/components/ArticlePreview.vue) | Paginated master/detail and selected-only plain-text preview exist. Verify gaps without replacing their request owners. |
| [Editor](/source/pager-frontend/src/views/article/article.vue) | Sticky save, wide body plus 342px metadata, full Quill toolbar, read-only controls, dirty snapshots and cover-only refresh exist. |
| [Project API](/source/pager-frontend/src/api/project.ts), [article API](/source/pager-frontend/src/api/article.ts) | Existing adapters suffice. No client regeneration is required for this UI scope. |
| [Project controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ProjectController.kt), [article controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ArticleController.kt) | Project read/write/deploy and article read/write remain separate permissions. Preserve server checks and existing payloads. |

No build, service, authenticated E2E or remote mutation was run for this plan. Prior companion acceptance records are historical evidence, not a new pass for the current mixed tree.

## 1. Shared navigation

Retain the project-workspace contract: 128px sidebar with 20px outline icons beside 14px labels, selected tint and 2px marker; 48px breadcrumb-only header; no duplicate top menu or visible tag strip. Keep tag/cache lifecycle intact. Element Plus theme variables supply colors, spacing roles and borders; brand default is `#409EFF`. Light design review does not force a user's stored theme.

Order: global project entry, current project identity, overview, content, site, publish, settings; management/account at the bottom. Identity is an overview link, not a project selector. Content contains explicit article and article-list labels. Site requires existing developer roles and `PROJECT_DEV`; each other child uses its exact permission. Empty groups disappear. Missing roots disable site children with `请先上传模板` (upload a template first). Preserve management permission checks and existing account handlers.

```plantuml
@startsalt
{
{ 项目 | "项目 / 企业官网 / 文章库" }
{ 当前项目 | 企业官网 }
{ 概览 | . }
{ 内容 > | { [文章] | [文章列表] } }
{ 站点 > | { [模板] | [导航] } }
{ 发布 | . }
{ 设置 | . }
{ 管理 > | { [密钥] | [用户] } }
{ 账户 > | { [语言] | [外观] | [全屏] | [搜索] | [退出] } }
}
@endsalt
```

Hover opens after 120ms; click/Enter/Space opens immediately. Close after 180ms only when pointer and focus have left trigger/panel. Keep one group open. Escape returns focus; outside click and completed navigation dismiss. Preserve shared `transformI18n` breadcrumb translation, including literal titles and non-workspace keys. Do not restore title-prefix allowlists.

Project context is owned by `useProjectContext`: authorized project routes resolve through the existing read; known article navigation can use its in-memory association. A refreshed/direct article URL without authoritative owner shows `项目未定位` (project unresolved), omits project destinations, and offers `返回项目` (return to projects) to `/home`. Do not infer ownership from last selection, query/referrer or article-read success. Identity/permission/resource changes invalidate stale context and async responses.

## 2. Overview

Keep compact project heading and identifier, main overview/content column, and 342px environment card with a 20px gap. Show identifier, region and readable state without a duplicate legacy summary. Content links explain article storage versus article-list organization; site links retain their own gates. Environment revisions are independent: zero is `尚未发布` (not yet published), missing is `—`. A revision difference does not establish unsubmitted content or final deployment success.

```plantuml
@startsalt
{
企业官网
{
{ 项目概览 | 环境版本 }
{ "company / 华东 1（杭州）" | "测试环境 r24" }
{ 模板已就绪 | "正式环境 r21" }
{ 内容与站点 | [测试发布] }
{ [文章库] | . }
{ [文章列表] | . }
{ [模板文件] | . }
{ [导航栏目] | . }
}
}
@endsalt
```

Retain setup/upload entry on INIT with `PROJECT_WRITE`. Uploading/parsing shows named state and explicit refresh without invented percentages. Missing roots disable deployment without blocking independently permitted article reads. The overview quick publish and dedicated publish page share one operation owner.

## 3. Publish and settings

Publish uses `/project/:projectId/publish`, requires `PROJECT_DEPLOY`, and reuses the project context and existing deploy component. Show separate staging/production revision rows and one STAGING action. No new confirmation step or production/force-deploy action is introduced. Disable conflicting mutations while busy. Template validation errors retain the existing dialog; template links require developer authorization. Use actual returned error data, not invented error codes from the SVG.

```plantuml
@startsalt
{
发布
{ 测试环境 | r24 | [测试发布] }
{ 正式环境 | r21 }
"已提交测试发布，请刷新查看项目状态。"
[刷新]
}
@endsalt
```

Submission is not completion. On accepted submission refresh project data; a refresh failure reports refresh failure rather than failed publication. Timeout does not automatically resubmit. Template validation blocks submission success feedback and offers correction through authorized links.

Settings uses `/project/:projectId/settings`, requires `PROJECT_WRITE`, and presents reset/delete as separate full-width rows with impact copy and right-aligned actions. Always show the destructive consequences before opening confirmation; C's collapsed danger sections are not selected.

```plantuml
@startsalt
{
设置
{ 重置项目 | "清空模板、文章列表及文章" | [重置项目] }
{ 删除项目 | "删除后无法恢复" | [删除项目] }
}
@endsalt
```

Confirmations identify the project and consequence, start focus on cancel, and preserve state on cancellation/Escape. Reuse the shared operation lock. Successful reset invalidates roots/associations and reloads; successful deletion invalidates project context and returns home. Failure stays on the destination with accurate error feedback. Mutation success followed by refresh/navigation failure must not be reported as cancellation or rolled back mutation.

## 4. Article library

Retain one title search/query/reset/create toolbar, title-first server-paginated list and selected article preview; approximate master/detail ratio 1.2:1 at 1440px. Metadata remains secondary and long titles wrap. Use actual server totals, one-based UI/zero-based API pages, default size 20. Do not add sort/filter APIs or client-side pagination.

```plantuml
@startsalt
{
文章库
{ "搜索文章标题" | [查询] | [重置] | [新文章] }
{
{ 品牌故事 | "12-03 10:30" }
{ 冬季产品发布与客户服务安排 | "12-03 10:30" }
{ 联系我们 | "12-03 10:30" }
|
{ 文章速览
品牌故事
"用心服务，与客户共同成长。"
"让服务成为品牌最好的表达…"
{ [编辑文章] | [更多] }
}
}
{ "共 3 篇" | "20 条/页" | [上一页] | [下一页] }
}
@endsalt
```

Search/reset/size return to page 1 with exactly one request; pagination retains the submitted query. Clear stale selection/detail during resource/query/page changes. Select the first returned article or retain an ID only if present in current results. Fetch only the selected detail. Latest live generation owns list and preview independently. Preview is plain text extracted without inserting untrusted HTML and must not imply rendered-site appearance.

Keep `ARTICLE_WRITE` creation and delete guards in UI and handlers. Place delete in the preview's `更多` (more) menu, without adding bulk actions. Without write permission, show `查看文章` (view article). Reuse the existing create dialog: required title up to 50 characters, optional description up to 250, existing article-list selection and pagination only when readable. Creating with list IDs retains `ARTICLE_WRITE`; do not invent an additional list-write requirement. Creation refreshes the library and does not assume an article ID is returned. Delete requires confirmation, invalidates matching preview and clamps an empty last page before refetch.

## 5. Article editor

Keep sticky action header with back link, dirty/read-only/save state and save action; wide title/body card with a 342px metadata card on the right. Description and cover remain visible at desktop size. No metadata collapse or editor replacement is selected. Preserve full Quill capabilities and existing HTML compatibility, even though the SVG abbreviates the toolbar.

```plantuml
@startsalt
{
{ [文章库] | 编辑文章 | 未保存 | [保存] }
"保存更新文章内容；站点更新仍需项目发布。"
{
{ 标题 | "品牌故事：把每一次服务做到更好" }
{ "正文 / 完整格式工具栏" }
{ "让服务成为品牌最好的表达…" }
|
{ 文章信息
描述
"用心服务，与客户共同成长。"
封面
[更换封面]
"JPG / PNG / GIF，小于 2MB"
}
}
}
@endsalt
```

Required title/content validation stays adjacent to fields; title/description limits remain 50/250. Cover accepts JPEG/PNG/GIF strictly below 2 MiB as implemented. Cover persists independently; success refreshes only cover and preserves text/dirty state. Save sends the captured title/description/content through the existing adapter. Acknowledgement advances only the submitted snapshot baseline; newer input stays dirty. Failure retains input. Disable writes during initial load/error, without `ARTICLE_WRITE`, or conflicting save/upload. Do not add autosave or a second draft registry. Back uses the known project's library or `/home` for unresolved context.

## 6. State, dialogs and responsive contract

Reuse reliability behavior for sidebar/back/logout/resource changes and browser unload. Product copy must express user outcomes without exposing permission names or request-generation mechanics. Use existing HTTP feedback once; inline status may retain a retry action without a duplicate generic toast.

```plantuml
@startsalt
{
{ 项目加载中 | "正在加载项目…" }
{ 项目读取失败 | [重试] }
{ 待上传模板 | [上传模板] }
{ 模板解析中 | [刷新] }
{ 提交中 | [提交中] }
{ 权限不足 | "暂无查看权限" }
{ 文章加载中 | "正在加载文章…" }
{ 尚无文章 | [新文章] }
{ 没有匹配结果 | [清空搜索] }
{ 速览读取失败 | [重试速览] }
{ 只读文章 | "仅有读取权限" }
{ 保存失败 | "当前输入已保留" | [重试保存] }
}
@endsalt
```

These are mutually exclusive state examples. Do not flash empty success or previous-resource content during loading/failure. Preview failure leaves the list usable. Pagination is disabled when its data is unavailable; retry uses the submitted filter. Empty-state creation is permission gated.

```plantuml
@startsalt
{
未保存的修改
"离开后将丢失未保存的修改。"
{ [继续编辑] | [放弃修改并离开] }
}
@endsalt
```

```plantuml
@startsalt
{
{ 重置项目 | "企业官网 / company" }
"将清空模板、文章列表及文章。"
{ [取消] | [确认重置] }
}
@endsalt
```

Delete confirmation substitutes irreversible-delete copy and its corresponding confirm action. Keep the existing create/template-error dialogs and ZIP setup flow; no second independent dialog system is introduced.

At desktop widths keep the sidebar 128px; at 760px and below use the existing focus-contained drawer. Keep the current overview stacking threshold at 1100px, editor at 1200px, and article preview below list at 1226px viewport width. Toolbar/actions wrap and dialogs fit the viewport. Check long bilingual labels and titles without shrinking text. Metadata stacks below body on reduced widths. Preserve stored theme/language and both theme token mappings; do not expose new navigation width presets.

## Concrete implementation map

| Frontend module | Consolidation responsibility |
|---|---|
| `src/layout/index.vue`, `src/layout/hooks/useLayout.ts`, `src/layout/components/lay-content/index.vue` | Preserve one frame, sticky-header scroll geometry, hidden tag lifecycle and translated breadcrumbs. |
| `src/layout/components/lay-sidebar/components/WorkspaceNavigation.vue`, `WorkspaceFlyout.vue`, `WorkspaceIcon.vue`, `src/layout/workspaceNavigation.ts` | Retain permission gates, local icons, focus-aware menus and existing account utilities; repair only demonstrated discrepancies. |
| `src/composables/useProjectContext.ts`, `src/utils/projectContext.ts` | Reuse context/request ownership and shared busy state; no second store or persisted ownership guesses. |
| `src/views/project/project.vue`, `src/views/project/componets/ProjectFunctions.vue`, `Deploy.vue` | Align overview/publish/settings with A, keep shared route mode and deploy owner; retain onboarding's setup integration. |
| `src/views/article/articles.vue`, `src/views/article/components/ArticlePreview.vue` | Retain selected-only reads/pagination; align title-first layout and permission-gated more menu. |
| `src/views/article/article.vue`, `src/style/workspace-navigation.scss` | Preserve body/right-metadata layout, complete toolbar, sticky save and responsive thresholds. |
| `src/composables/usePagedQuery.ts`, `useSelectedRead.ts`, `useUnsavedChanges.ts` | Existing reliability owners; alter only when a concrete acceptance failure requires an in-scope repair. |
| `locales/zh-CN.yaml`, `locales/en.yaml` | Add only missing matching UI keys; no source permission names in user flows. |

No new backend endpoint, database migration, API regeneration or service restart is required. Keep `ProjectInformation.vue` untouched unless a confirmed active caller requires a scoped adjustment. Do not remove it merely because the primary route no longer uses it.

## Implementation sequence and acceptance

1. Recheck working-tree ownership/HEADs and companion changes. Compare the selected A contract against current source; retain already satisfied behavior and record concrete gaps rather than reimplementing it wholesale.
2. Apply only necessary page/layout/menu/copy changes. Keep setup/onboarding, sidebar context and reliability modules integrated with their current owners. Do not create a second deploy or dirty-state owner.
3. Verify project modes, state feedback, article selection and editor safety in an isolated local fixture. No mutation requests to real staging/production.
4. Run focused Node behavior tests using the existing test harness: `node --experimental-vm-modules --test tests/project-workspace.test.mjs tests/editor-reliability.test.mjs tests/home-workbench.test.mjs tests/pager-navigation.test.mjs`. Add behavior coverage only for changed or missing contracts, particularly selection/delete menu interactions and draft preservation.
5. Run `pnpm typecheck`, non-fixing scoped ESLint/stylelint on changed files and `pnpm build:staging`. Record unrelated baseline failures without expanding the change scope.
6. Browser-check 1440px plus reduced desktop/mobile: flyout focus and Escape; long titles; no overlapping save/editor; complete toolbar; metadata stacking; independently scrollable preview; bilingual labels and both theme mappings.

| Acceptance scenario | Required evidence |
|---|---|
| Roles and routes | Independently exercise PROJECT_READ, PROJECT_DEPLOY, PROJECT_WRITE, ARTICLE_READ/WRITE and developer/site access. No unauthorized controls, extra project visibility or hidden-handler mutations. |
| Overview/setup | INIT/uploading/parsing/ready, missing roots, zero/missing revisions; setup integration remains available and article reads remain independent. |
| Publication | One STAGING request, busy exclusion, template errors, success then refresh failure, timeout without automatic retry. No final-success claim. |
| Settings | Cancel and error retain context; reset invalidates roots; delete navigates only after success; refresh/navigation errors are separate. |
| Library | Populated/empty/search-empty/loading/error/forbidden; latest search and preview win; one selected-detail read; create refresh; selected delete and last-page clamp. |
| Editor | Read-only, required validation, save failure, newer edits during save, cover success/failure, leave/logout cancel and discard using one registry. |
| Deep link | Known navigation retains context; refreshed/unmapped article clears project controls and offers global return. |
| Navigation regression | Translation accepts all route keys/literal titles; focused flyout stays open after pointer exit; stored preferences do not restore old layout. |

## Delivery and rollback

This plan and its selected SVG are the only additions of this planning task. No POC index exists that requires an entry. No formal independent readiness review has been performed. No material design choice remains open; authenticated role coverage and production completion remain acceptance boundaries.

Future rollout is frontend-only after scoped local acceptance, coordinated with the companion POCs. Roll back only the consolidation patch; do not revert shared companion work or wipe preferences/drafts. UI rollback cannot restore intentionally discarded input, undo reset/delete or cancel an already submitted publication. Existing routes, payloads and authorization remain compatible.
