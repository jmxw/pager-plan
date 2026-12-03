# Project Workspace and Left Navigation — Frontend POC

## Status and target

Implementation authorized on 2026-12-03 after the Copilot review; this section records the original planning baseline. Alternative B from the revised design discussion was selected by the user. The explicit destination is `plan/poc/`; no release is allocated. Local implementation and verification are recorded below. Copilot review corrections are recorded at the end; authenticated production acceptance, commits and deployment are not claimed.

The selected design uses one medium-width left sidebar with inline icons and short labels, grouped flyouts, and a master/detail article library. It replaces the earlier recommendation of direct, flat project links. The four-character label `文章列表` remains explicit inside the content flyout; it must not become an ambiguous abbreviation.

The existing [home workbench POC](home-workbench-fe.md) and its existing implementation are preserved. The [editor and operation reliability POC](editor-operation-reliability-fe.md) owns draft safety, mutation serialization, permission-aligned editor behavior and list request consistency. Those contracts must be integrated rather than reimplemented under a competing mechanism.

## Goal and boundaries

Unify the authenticated application frame around a left navigation rail, then redesign project detail, article library and article editing as a continuous workspace. All navigation destinations belong on the left; breadcrumbs identify location without forming a second menu.

In scope:

- One 128px desktop sidebar; icon plus text on the same row, normally two Chinese characters, up to four where needed. There are no narrow/medium/wide user-selectable presets.
- Global project entry, current-project identity, project groups, management and account utilities.
- Project overview, dedicated project publish/settings destinations, article library with selected-article preview, and article editor layout.
- Context resolution, permission gating, request states, keyboard interaction, translations and responsive layout.

Excluded: redesigning home cards, article-list/detail/template/navigation page bodies, new backend APIs or schemas, role expansion, project visibility expansion, publication pipeline changes, autosave, revision comparison/history, bulk article operations and reference-document synchronization. Existing template behavior remains governed by [template tags](../common/template-tags.md).

This is frontend-only. Existing APIs suffice for the selected behavior with the explicit unknown-project fallback below. Full owner resolution for arbitrary article deep links would require separate API work and is not silently assumed.

## Evidence baseline

Plan HEAD `4a4432a`; frontend HEAD `3045253`; backend HEAD `badcd88`. Frontend branch is `develop`, plan branch is `master`. The backend tree was clean. The plan tree already had `.gitignore` changes, skill entries, home assets and the reliability POC. The frontend contained home/management/router/locale edits and untracked read-list, management, home presentation and test files. These are existing working-tree evidence, not this plan's implementation. Recheck status before editing and preserve all unrelated changes.

| Owning source | Verified contract |
|---|---|
| [Layout](/source/pager-frontend/src/layout/index.vue), [layout initialization](/source/pager-frontend/src/layout/hooks/useLayout.ts), [configuration](/source/pager-frontend/public/platform-config.json) | Pure Admin supports vertical/horizontal/mix; stored layout overrides JSON defaults. Existing resize logic auto-collapses between 760 and 990px. Changing JSON alone will not migrate existing sessions. |
| [Vertical sidebar](/source/pager-frontend/src/layout/components/lay-sidebar/NavVertical.vue), [navbar](/source/pager-frontend/src/layout/components/lay-navbar/index.vue) | Existing sidebar is route-menu driven. Navbar owns account, language, fullscreen, notices, theme/settings and search affordances. |
| [Project routes](/source/pager-frontend/src/router/modules/project.ts), [management routes](/source/pager-frontend/src/router/modules/management.ts) | Project/content routes allow all declared roles, development routes use developer roles; management is OWNER/ADMIN with exact read permissions. Management routes are already in the working tree. |
| [Project detail](/source/pager-frontend/src/views/project/project.vue), [information](/source/pager-frontend/src/views/project/componets/ProjectInformation.vue), [functions](/source/pager-frontend/src/views/project/componets/ProjectFunctions.vue) | Overview, content links, publishing and destructive settings are currently stacked. Existing component path is literally `componets`. |
| [Articles](/source/pager-frontend/src/views/article/articles.vue), [article editor](/source/pager-frontend/src/views/article/article.vue) | Search is server-paginated; metadata precedes titles. Editor uses Quill full toolbar, bottom save and full reload after cover upload. |
| [Article adapter](/source/pager-frontend/src/api/article.ts), [article controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ArticleController.kt) | Search/detail require ARTICLE_READ; create/edit/delete/cover require ARTICLE_WRITE. Search response contains article metadata, not body content or cover. |
| [Article content DTO](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/entity/ArticleContentEntity.kt) | Detail has title, description, cover and content but no project ID. A successful article read does not establish project ownership. |
| [Template response](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/response/TemplateContentResponse.kt), [directory response](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/response/TemplateChildrenResponse.kt), [navigation response](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/response/NavigationChildrenResponse.kt) | Existing detail responses include the owning project, allowing contextual navigation without extra schema fields. |
| [Project adapter](/source/pager-frontend/src/api/project.ts), [project controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ProjectController.kt), [publish dialog](/source/pager-frontend/src/views/project/componets/Deploy.vue) | Existing detail/list/reset/delete and STAGING deployment calls are available. Deployment response reports template errors/submission, not final completion. |
| [Theme](/source/pager-frontend/src/style/theme.scss), [compatibility styles](/source/pager-frontend/src/style/pager-legacy.scss), [package](/source/pager-frontend/package.json) | Element Plus roles and brand #409EFF; pnpm/Vite/TypeScript. No schema changes, so no OpenAPI regeneration is required. |

The reference VR graduation frontend was inspected read-only at `src/composables/useSidebarPresentation.ts`, `src/constants/consoleNavigation.ts`, `src/style/console-navigation.css` and `src/layout/components/lay-sidebar/components/SidebarPrimaryMenu.vue`. Its current standard width is 90px with two-character labels and flyouts. Pager deliberately uses 128px to accommodate up to four characters without wrapping. Borrow interaction and hierarchy, not its business menus, density settings or complete implementation.

Evidence is static inspection. Only the SVG design was rendered and visually checked; no application checks were run for planning.

## Selected visual baseline

![Selected B](project-workspace-assets/selected-b.svg)

This editable 1440px-wide light-theme SVG contains project overview, article library, editor and independent state examples. Data and names are illustrative. The scope decisions below govern details not represented in the artwork. Dagger-marked safety states depend on the reliability POC; they are not current behavior.

## 1. Application frame and navigation

### Geometry and hierarchy

The desktop sidebar is fixed at 128px, full viewport height, white in light mode. Use 20px outline icons, 14px labels, approximately 40px minimum row height, 6px corners, theme-token muted icons and a primary-tinted selected row with a 2px left marker. Keep icon/label alignment consistent across direct links and group triggers. Long project names are ellipsized with an accessible full name; menu labels are not ellipsized in Chinese.

Sidebar order:

| Area / label | Destination or children | Gate |
|---|---|---|
| Brand / `项目` | `/home`, existing workbench | Existing home access; fetch only with PROJECT_READ |
| `当前项目` identity | Current project name; activation returns to overview | Resolved, readable project context |
| `概览` | `/project/{projectId}` | PROJECT_READ |
| `内容` | `文章`, `文章列表` | At least one permitted child |
| `站点` | `模板`, `导航` | PROJECT_DEV and existing developer-route roles |
| `发布` | New `/project/{projectId}/publish` | PROJECT_DEPLOY |
| `设置` | New `/project/{projectId}/settings` | PROJECT_WRITE |
| Bottom `管理` | Existing `密钥`, `用户` destinations | Existing manager roles and each exact read permission |
| Bottom `账户` | Username, language, theme/settings, fullscreen, existing menu search and logout | Existing action availability |

The current-project identity is not a new organization-wide selector. Use the global `项目` entry to return to existing project cards and choose a project. Do not populate a switcher using a backend list that intentionally returns no projects for some roles. Remove the illustrative dropdown chevron from the identity in implementation.

`内容` children resolve to `/project/{projectId}/articles` and `/project/{projectId}/articleLists`. `站点` children resolve to existing root template directory/navigation routes. Missing root IDs produce disabled children with `请先上传模板`, not broken URLs. Content links remain governed by their exact read permissions; parsing state alone does not prove articles are unreadable. Empty groups are omitted. Check every child separately; do not use the helper's all-of array semantics for an any-of group.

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

The right-hand cells illustrate a flyout, not permanent extra sidebar columns. Bind existing handlers for account utilities; do not add unsupported profile editing. Relocate only real existing actions, and do not promote demonstration notice content into a new feature.

### Interaction, frame migration and accessibility

- Flyouts open on pointer hover after 120ms or immediately on click/Enter/Space. Cancel the 180ms close timer while pointer or keyboard focus is in trigger/panel. Only one group is open at once.
- Use a focusable group button with expanded state and a labelled panel containing ordinary links. Tab reaches children; Escape closes and returns focus; outside click and completed navigation close it. Clamp panel position within the viewport and allow vertical scrolling. Do not rely on hover alone.
- A group remains selected while its child detail is active: article editor belongs to `内容`, template/navigation detail to `站点`. Selection is route/context-derived, never based on matching localized text.
- Top area contains breadcrumbs and an optional mobile drawer trigger only. Remove horizontal navigation, duplicated account controls and visible multi-tag tabs from this POC frame. Keep the underlying multi-tag store, tab metadata APIs and cache behavior compatible with existing views; do not bulk-clear tags/drafts as a cosmetic migration.
- Integrate the reliability POC's leave protection for every sidebar link, project return, logout, browser back and resource change. Hide the tab strip without introducing a second draft registry. Logout confirmation must precede credential clearing when a dirty editor is present.
- Force vertical layout for this workspace for both new and stored sessions. In `useLayout` initialization, migrate only the stored layout choice to vertical; retain language, theme, primary color and other unrelated preferences. Remove horizontal/mix and width-preset controls from the exposed settings panel. Prevent its handlers and resize logic from restoring the old layout.
- At widths greater than 760px retain the 128px sidebar; remove automatic icon-only collapse at 990px. At 760px and below show a left drawer with the same navigation, dismissed by selection/Escape/backdrop. Drawer focus is contained and restored. This is a responsive fallback, not a selectable narrow mode.
- Retain current theme preference. Light SVGs specify design review presentation, not a forced theme migration. Use Element Plus variables for both themes; add no VR-specific color tokens.

Home and management use this same frame with project groups absent, rather than leaving an unrelated previous project selected. Article-list/template/navigation bodies remain intact within the new frame.

### Project context and deep links

Add one `useProjectContext` owner with state keyed to the authenticated identity/permissions and the currently resolved resource. Clear it on logout, account/permission changes and unrelated global destinations. Async results require resource/generation checks.

1. Project/list routes containing `projectId` resolve through existing `getProject`, with PROJECT_READ. Validate a positive safe integer; errors never retain the previous project's identity/actions.
2. Existing template/navigation responses may report their project into the shared context after successful authorized reads. Article-list detail can use its existing `articleList.project` field. Do not add duplicate shell reads to these detail endpoints.
3. Article navigation from the current project's loaded search results records an in-memory association for that article ID and identity. Opening the editor through that exact association may retain the project context. A change to an unmapped article ID clears it immediately. The map is a navigation convenience, not authorization or proof for arbitrary article IDs.
4. Direct article URLs and refreshed editor URLs have no authoritative project owner in the current response. Show `项目未定位`, retain global `项目`, management/account controls and the current content indication, and omit project-specific destinations. Do not guess from the previous project, query string, cached last selection or browser referrer. The article itself still loads under ARTICLE_READ. Offer `返回项目` to `/home`; do not fabricate an article-library back link.
5. No project context or draft is persisted to localStorage. A 403 follows the existing HTTP/router policy; do not add an alternative authorization route. Missing project context does not grant or revoke article permission.

```plantuml
@startsalt
{
项目未定位
"当前文章链接未包含可验证的项目信息。"
[返回项目]
{ 内容 | 文章 }
{ 管理 | 账户 }
}
@endsalt
```

## 2. Project overview, publish and settings

Overview has a compact identity header, a main card with project ID/region/readable state, content/site links, and a separate environment card. Use the existing home presentation helper for state labels and revisions: zero means `尚未发布`, missing means `—`. Keep staging and production values distinct. Neither DEPLOYED nor mismatched revisions proves both environments are live or content is unpublished.

```plantuml
@startsalt
{
企业官网
{
{ 项目概览 | 环境版本 }
{ "company / 华东 1（杭州）" | "测试版本 r24" }
{ 模板已就绪 | "正式版本 r21" }
{ 内容与站点 | [测试发布] }
{ [文章库] | [文章列表] }
{ [模板文件] | [导航栏目] }
}
}
@endsalt
```

Preserve upload-template access on INIT with PROJECT_WRITE. Move the upload component to an overview setup section or keep a compatible instance there. On ZIP_UPLOADING/ZIP_ANALYSING show named progress state without invented percentages. Missing template disables deployment; neither state nor disabled publication blocks permitted article reads. Overview's quick STAGING action and the dedicated publish page reuse one extracted publish panel and operation owner.

New publish route displays separate revision fields, STAGING submission action and the current template-error dialog. There is no new production publish action. Preserve error-template links under existing developer authorization. Submission success means `已提交测试发布`; refresh project data explicitly after submission. Do not announce completion from the response or introduce polling/task history.

New settings route contains the existing reset and delete actions, removed from the overview's vertical stack. Retain confirmations, busy exclusion and actual error feedback from the reliability POC. Reset warns that templates, article lists and articles will be removed. Delete warns that it cannot be undone. Successful reset invalidates project context/root links and reloads; successful delete invalidates this project, removes its stale navigation context and returns home only after success. Cancellation leaves state intact; failure retains the destination and offers an explicit retry.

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

```plantuml
@startsalt
{
设置
{ 重置项目 | "清空模板、文章列表及文章" | [重置项目] }
{ 删除项目 | 删除后无法恢复 | [删除项目] }
}
@endsalt
```

Both new routes require the exact permission in route metadata and a runtime check before mutation; preserve role definitions. Do not duplicate existing component instances that could submit concurrent operations.

## 3. Article library and preview

One toolbar contains title search, query, reset and permission-gated creation. Explain that the article library stores all project articles while article lists organize articles and bind templates. Use existing AddArticleDialog and response semantics; do not assume creation returns an article ID.

The left pane presents title first, then update time and secondary author/creation metadata. Use the existing server pagination: UI page 1 maps to API page 0, size defaults to 20, total comes from the response. Search/reset/page-size changes return to page 1 under the reliability POC contract. No new sorting/filtering or client-side substitute for server pagination.

The right pane shows selected-article title, description and a short rendered content preview, then `编辑文章` and `更多`. Fetch only the selected article using `getArticle(articleId)`; do not fetch details for all rows. Select the first returned row after a successful new page/query, or retain selection by ID only while it remains in those results. Clear selection/details immediately when query/page/project changes. Apply separate generation checks to search and preview; stale responses must not replace the selected article. Deletion invalidates a matching preview and follows the reliability POC's page-clamp/refetch behavior.

Render user HTML through the existing safe rendering policy if available; otherwise use text extracted without inserting unsanitized HTML and render plain-text preview. Never use raw `v-html` as an implementation shortcut. Preview is CMS content, not a template-rendered site preview. It must not claim published appearance. Cover is optional detail data and must not trigger per-row requests.

```plantuml
@startsalt
{
文章库
"全部文章由文章库维护；文章列表负责组织与模板绑定。"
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

`更多` contains delete only with ARTICLE_WRITE and retains the existing confirmation. Without write permission, the title and preview remain readable; replace editor action wording with `查看文章`, opening the same detail in read-only mode. Never fetch or expose mutation actions when forbidden. Creation refreshes existing results; it does not invent a new draft lifecycle or publish automatically.

At desktop content widths below 1050px, show the selected preview below the list instead of squeezing both panes. The sidebar remains 128px. On mobile stack toolbar and panes, retaining selected-row indication and reachable actions. Long titles wrap without colliding with dates/actions; do not shrink font size to fit.

## 4. Article editing

Preserve title (50-character maximum), description (250-character maximum), cover and Quill HTML content contracts. Layout: top breadcrumb/back link, page action header with dirty/save state and a sticky `保存` action, wide title/body card, and a 342px metadata card with description and cover. At reduced content widths stack metadata below body. The save action remains reachable while scrolling without covering the editor or validation messages.

Keep Quill's existing format capabilities; visible toolbar can group advanced commands in `更多`, but must retain the original commands, keyboard reachability and stored HTML compatibility. If grouping is not feasible with the existing Quill integration, retain full toolbar wrapping within the new body card rather than removing capabilities. No editor replacement or HTML normalization is authorized.

```plantuml
@startsalt
{
{ [文章库] | 编辑文章 | 未保存 | [保存] }
"保存更新文章内容；站点更新仍需项目发布。"
{
{ 标题 | "品牌故事：把每一次服务做到更好" }
{ "正文 / 格式工具栏" }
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

Use the reliability POC for load ownership, save snapshot baselines, dirty detection, leave confirmation, cover-only refresh and read-only behavior. Do not create a second implementation in this plan. Cover upload persists separately from text saving: never label a successful cover upload as all changes saved. Save uses existing `editArticle(articleId,title,description,content)`; cover uses the existing multipart endpoint and EmptyResponse. Validate required title/content as today, show feedback near the relevant field, and preserve drafts on failure. No autosave or cross-user locking is implied.

The back link uses only resolved project context. With unknown context it becomes `返回项目`, preserving the direct-link fallback above. Interactions in the shell must use the same leave confirmation as in-page back.

## 5. State coverage

The following are mutually exclusive state examples, not extra permanent panels. Loading/permission states must not flash successful empty results or stale content. Existing global 401/403 handling remains authoritative.

```plantuml
@startsalt
{
{ 项目加载中 | "正在加载项目…" }
{ 项目读取失败 | [重试] }
{ 待上传模板 | "测试 — / 正式 —" | [上传模板] }
{ 模板解析中 | "请稍后刷新项目状态" | [刷新] }
{ 发布提交中 | "正式版本 r21" | [提交中] }
{ 权限不足 | "暂无查看权限" }
}
@endsalt
```

```plantuml
@startsalt
{
{ 文章加载中 | "正在加载文章…" }
{ 尚无文章 | [新文章] }
{ 没有匹配结果 | [清空搜索] }
{ 文章读取失败 | [重试] }
{ 速览加载中 | "正在读取所选文章…" }
{ 速览读取失败 | [重试速览] }
{ 只读文章 | "仅有读取权限" }
{ 保存中 | [保存中] }
{ 保存失败 | "当前输入已保留" | [重试保存] }
}
@endsalt
```

```plantuml
@startsalt
{
未保存的修改
"离开后将丢失未保存的修改。"
{ [继续编辑] | [放弃修改并离开] }
}
@endsalt
```

Creation is shown in the empty state only with ARTICLE_WRITE. An empty successful response for a non-manager's project list remains empty; do not bypass backend visibility. Preview failure must not remove the list or disable selecting another article. Search, selection and retry controls require accessible labels and visible focus; status uses text as well as color.

## Concrete frontend changes

All paths below are relative to the frontend checkout. New names are proposed, not existing files.

| File | Responsibility |
|---|---|
| `src/layout/index.vue`, `src/layout/hooks/useLayout.ts` | Vertical-only POC frame, stored-layout migration, stable 128px desktop sizing and drawer breakpoint; omit visible tag strip without breaking stores. |
| `src/layout/components/lay-sidebar/NavVertical.vue` | Integrate workspace sidebar without exposing duplicate route menus. |
| `src/layout/components/lay-sidebar/components/WorkspaceNavigation.vue` (new) | Brand/global entry, context identity, group triggers, management/account anchors. |
| `src/layout/components/lay-sidebar/components/WorkspaceFlyout.vue` (new) | Shared pointer/keyboard/focus/positioning behavior for grouped links and utilities. |
| `src/layout/workspaceNavigation.ts` (new) | Typed group definitions, route ownership and permission predicates; reuse existing roles and auth helper. |
| `src/composables/useProjectContext.ts` (new) | Context ownership, trusted navigation associations, explicit unknown state and invalidation. |
| `src/style/workspace-navigation.scss` (new), `src/style/index.scss` | Scoped sizing/tokens; replace conflicting fixed sidebar offsets, not global Element Plus defaults. |
| `src/layout/components/lay-navbar/index.vue`, `src/layout/components/lay-setting/index.vue` | Breadcrumb-only top region, account utility relocation, remove conflicting layout/preset controls. |
| `public/platform-config.json` | Vertical layout and hidden visible tags defaults; preserve theme choice. |
| `src/router/modules/project.ts`, `types/router.d.ts` if required | Publish/settings routes and typed workspace ownership metadata; no duplicate management routes. |
| `src/views/project/project.vue`, existing `componets/ProjectInformation.vue`, `componets/ProjectFunctions.vue` | Overview redesign and extraction of reused setup/publish/settings panels. |
| `src/views/project/project.vue` (shared route component) | Overview/publish/settings route modes consume the same context and extracted panels; separate wrapper files are unnecessary. |
| `src/views/article/articles.vue`, `src/views/article/components/ArticlePreview.vue` (new) | Unified toolbar, title-first rows, one selected-detail request and responsive master/detail view. |
| `src/views/article/article.vue` | Header save, body/metadata layout; consume reliability behaviors. |
| `src/views/article/articleList.vue`, template directory/editor, navigation detail | Minimal context publication/navigation integration only; preserve body design and unrelated logic. |
| `locales/zh-CN.yaml`, `locales/en.yaml` | Matching navigation, state, validation and accessibility keys; English labels remain readable without forced Chinese-style character spacing. |

Shared routing/locale/layout files already contain unrelated edits. Apply scoped changes against the current working tree, without rewriting or staging the other topic's work. No backend, generated schema/client or `doc/` file changes are proposed.

## Implementation order and acceptance

1. Recheck current branches/status and reliability POC progress. Implement/reuse its draft and list consistency contracts before enabling the new shell navigation and editor. Do not duplicate its registry or silently mark it complete.
2. Add typed navigation/context helpers and unit checks for permission any-of behavior, route ownership, unknown deep links, identity invalidation and stale responses.
3. Add the shared sidebar/flyout/account frame and layout-preference migration. Keep existing home and management behavior accessible. Preserve existing themes and utility handlers.
4. Extract project publish/settings panels, register exact-permission routes, then remove duplicate stacked sections from overview. Verify template-error links and reset/delete outcome handling locally.
5. Add article list/preview ownership and responsive layout, then editor body/metadata/header styling using the shared reliability behavior.
6. Run `pnpm typecheck`, scoped ESLint/stylelint in non-fixing mode, and `pnpm build:staging` from the frontend. Avoid whole-tree auto-fix commands because unrelated work is present. Run focused tests for behavior, not decorative snapshots.
7. Use a controlled local API fixture to verify populated/loading/empty/search-empty/error/retry/403, latest-query and latest-preview wins, long titles, missing roots, zero revisions, preview HTML safety, read-only controls and navigation during dirty/save/cover operations. Do not send remote writes.
8. Browser-check 1440px and narrower desktops plus the mobile drawer, pointer/keyboard flyouts, Escape/focus recovery, sidebar scrolling with bottom controls, sticky save, both themes and both locales. Verify existing stored horizontal/mix settings migrate without losing theme/language and do not return on resize.
9. Exercise project-to-articles-to-editor-to-back; browser refresh/direct article URLs; template/navigation deep links; account/permission changes; failed preview; deleting the selected row; and switching projects during pending reads. No previous project's actions may remain attached to an unresolved resource.
10. Confirm no eager per-row detail reads, no new home users/key reads, no secret display, no duplicate publish submission, no production publish action and no new backend authorization capability. Real-role authenticated read-only acceptance remains distinct from fixtures; production completion/human acceptance must be recorded separately if later performed.

At the original planning stage, no application checks had been executed. The selected SVG was already rasterized and visually inspected. Plan validation consists of source/path/link checks, Chinese-copy review and scoped diff review.

## Rollout, rollback and remaining boundaries

Ship as a frontend workspace POC after local acceptance, preserving the separately implemented home cards. No release-index entry is required because `plan/poc/` has no index. GitHub Copilot returned Revise; the corrections below supersede the ambiguous original wording.

Rollback restores the prior frame/routes and the scoped layout preference migration; there is no database migration. Avoid clearing unrelated local preferences, editor content or auth data. Existing route URLs remain valid; new publish/settings bookmarks need a safe project-overview redirect if those routes are later removed.

No material design decision remains open for this frontend scope. Known limitations are explicit: arbitrary article deep links cannot resolve their project after refresh with the current DTO; publication submission cannot establish final environment completion; reliability-dependent behavior requires the companion work. Extending any of these contracts requires separately scoped work, not invented client certainty.


## Copilot review corrections and implementation contract

- The shell enforces vertical layout in both reactive storage and appStore, `hideTabs=true`, expanded desktop sidebar and cleared `isClickCollapse`. Content/header offsets are explicitly 48px; resize never restores a cached horizontal/mix choice or icon-only desktop mode. The hidden LayTag remains mounted to preserve its cache/registration lifecycle; route leave guards protect navigation. Only its visual strip is suppressed. Settings exposed by the workspace cannot change layout, sidebar width or tag visibility.
- A single shared `useProjectContext` owns project detail, in-flight deduplication, generations and refresh. Overview, publish and settings consume its same project ref. Successful submission refreshes it, reset clears stale roots before refresh, deletion clears the project and related associations before returning home. New routes declare ALL_ROLES plus their exact PROJECT_DEPLOY / PROJECT_WRITE permission. Existing development route roles remain DEV_ROLES.
- Sidebar links use ordinary router navigation and existing per-editor route guards. User-initiated logout runs `withUnsavedPreflight` for all registered dirty keys before calling the existing server logout or clearing credentials; forced authentication expiry remains existing behavior. No duplicate registry is introduced.
- Behavioral tests live at `tests/project-workspace.test.mjs` and run with `node --test tests/project-workspace.test.mjs`; existing regression checks run with `node --test tests/home-workbench.test.mjs tests/editor-reliability.test.mjs tests/pager-navigation.test.mjs`. Use the existing Node/Vite SSR test technique for composables. Explicit non-fixing validation is `pnpm exec eslint <changed source files> --max-warnings 0` and `pnpm exec stylelint <changed Vue/style files>`, followed by `pnpm typecheck` and `pnpm build:staging`. Required automated cases cover navigation permission predicates, unknown article context, identity invalidation, latest-response ownership, request deduplication and layout migration.
- Implementation baseline was refreshed: frontend HEAD `10dccff`, plan HEAD `0d18866`; both working trees were clean at implementation start. Home/reliability changes are now committed baseline and will be reused without rewriting their history. No API/schema changes or backend service restart are needed for this frontend-only work.


## Local implementation and verification — 2026-12-03

Implemented on frontend `develop`, with plan updates on `master`, without switching branches. Backend and reference documentation remain unchanged. No schema/client generation, backend restart, remote writes, commits, pushes or deployment were performed. Home and reliability code were reused from the clean committed baseline identified above.

The workspace now provides the 128px left sidebar, short grouped labels, local bundled outline icons, hover/click/keyboard flyouts, bottom management/account controls and the mobile drawer. Vertical layout, hidden tabs and expanded desktop state are enforced for old preferences while theme/language are retained. The old navbar/settings components remain available as source but are not mounted by this frame; only compatible account utilities are exposed. Hidden LayTag remains mounted, while content/header offsets and sticky-editor scrolling are handled by the new frame.

Project overview, publish and settings use the existing `project.vue` as a shared route component rather than introducing duplicate wrappers. `useProjectContext` and `utils/projectContext.ts` own project reads, deduplication, request generations, identity versions and the shared operation lock. Late publications from detail views or destructive operations cannot restore a previous account/project context. Project reset/deletion clears relevant article associations and stale roots. The existing STAGING submission and template-error dialog are retained; error-template links require PROJECT_DEV.

The article library uses server pagination and one selected detail request through `useSelectedRead`; obsolete preview results are discarded. Preview is plain text, with no insertion of untrusted HTML. The editor has a sticky action header, a body card and metadata card, retains the full Quill toolbar, and reuses existing dirty snapshots, cover-only refresh and permission checks. User-initiated account logout runs the shared all-draft preflight before invoking server logout or clearing credentials.

Verification evidence:

- `pnpm typecheck` passed.
- Scoped non-fixing ESLint and stylelint passed after repairing the initially reported formatting findings. An initial Sass build failure caused by an incorrectly positioned `@use` was fixed; the final staging build passed.
- `node --test tests/project-workspace.test.mjs tests/home-workbench.test.mjs tests/editor-reliability.test.mjs tests/pager-navigation.test.mjs` passed all 26 checks. New tests cover permission any-of groups, missing roots, route ownership, stored-layout migration, duplicate and stale project reads, unknown article context, identity invalidation, late deletion, selected-preview races and all-draft logout preflight.
- Browser validation used only a synthetic local API at loopback port 19191 and a local Vite process at 19190. Observed home preservation; project overview; content flyout and keyboard entry; article list/preview/editor navigation; retained project context; sidebar leave confirmation and cancellation preserving input; successful article save; direct article refresh showing unknown-project fallback; separate publish/settings pages; STAGING submission feedback; both light/dark rendering; and the 720px drawer with Escape dismissal. A 1440px desktop override was also exercised and reset afterward.
- Local fixture logs recorded article saves and one STAGING submission only against that disposable fixture. No deployed backend, OSS/CDN or production behavior was exercised. Local processes were stopped after verification.

Remaining acceptance boundaries: real-role authenticated behavior, the full role/state/locale matrix, cover upload within the new layout, reset/delete against actual data, and production completion remain unverified. These are not inferred from unit tests, local fixture responses or compilation. Arbitrary refreshed article links still intentionally use unknown-project fallback because the existing DTO has no project ID.


## Review repair contract — 2026-12-03

Two integration defects from the post-implementation UI review are included in this scope:

1. Breadcrumb titles must use the shared `transformI18n` function from `src/plugins/i18n.ts` for every route title, including `onboarding.title`; do not maintain a prefix allowlist. Existing literal titles must remain readable and language changes must update translated titles.
2. Flyout delayed closing must check the current active element when the 180ms timer fires. Keep the panel open while focus remains in either the trigger or panel, including when the pointer leaves after keyboard focus entered. Once both pointer and focus leave, close normally; explicit Escape, outside click and successful navigation retain their current dismissal behavior.

Repair order: update this contract, then change the layout title binding and flyout close policy. Add focused regression coverage for trigger focus, descendant focus, outside focus and focus moving during the delay. Re-run frontend type checking, non-fixing ESLint, focused stylelint, all Node tests with `--experimental-vm-modules`, and staging compilation. Preserve earlier local acceptance evidence and its real-data/production limitations. Commit and push the coherent UI work only under the user's explicit authorization; pushing is not deployment or production acceptance.


### Review repair verification and publication

Both review repairs were implemented on frontend `develop` on 2026-12-03. Breadcrumbs now use the existing shared translator for all title namespaces and literals. The actual flyout delayed callback checks active focus before closing. Regression tests cover trigger/descendant/outside/null focus and moving focus during the delay.

Frontend type checking, whole-source/build ESLint, staging compilation and all 76 Node tests passed (`node --experimental-vm-modules --test tests/*.test.mjs`). Backend offline domain/CMS verification passed with unchanged compile/test tasks up-to-date; CMS has no test sources. No backend changes were needed for these two repairs. The earlier Gradle attempt was blocked by sandbox cache locking; the authorized offline retry passed. All prior fixture/browser evidence and explicitly unverified real-role/production boundaries remain as recorded above. These repairs were verified locally by static/type/build and executable regression tests, without claiming new browser acceptance.

The user explicitly authorized committing and pushing all related UI work across the plan and implementation repositories. Current branches are preserved (plan `master`, frontend/backend `develop`); pushing does not deploy the application.

The final expanded Stylelint check found 44 formatting-only findings in pending UI components; these were corrected before commit. The newly selected [core UI consolidation POC](core-workspace-ui-fe.md) is included as a related design artifact; its additional acceptance scope is not claimed complete by these two repairs.

Frontend commit `a82f35d` contains the remaining related UI implementation and both review repairs. Normal pre-commit Prettier/ESLint/Stylelint hooks passed; post-hook verification is run before push. The backend worktree has no new changes; its existing related commit `e09506c` is included in the requested push.
