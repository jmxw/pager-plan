# Template Tree Workspace and Fullscreen Editor — Frontend POC

## Status and decisions

Created 2026-12-03; implementation authorized after the GitHub Copilot review corrections. Alternative B (tree plus direct editing) was selected; an editor fullscreen mode was explicitly requested. No release is allocated. GitHub Copilot returned Revise; the two required rename-storage and recycle-deletion corrections are incorporated in the companion and this contract. Implementation/verification evidence is recorded separately below; no deployed acceptance is inferred.

The [selected editable concept](template-workspace-assets/selected-b.svg) records the selected direction, not implemented behavior. The detailed contracts below supersede illustrative omissions in that SVG. Fullscreen is specified below with a Salt wireframe. The [workspace frame](project-workspace-fe.md) owns the 128px sidebar, grouped flyouts and location-only breadcrumbs. The [reliability POC](editor-operation-reliability-fe.md) owns draft protection, operation serialization and response ownership. Neither mechanism is replaced here. Shared rendering semantics remain in [template tags](../common/template-tags.md).

## Goal and boundaries

A persistent project template tree is used as the primary file entry. A file click opens its existing editor route directly in the right pane. A directory click opens its directory route with a compact child summary and creation/upload actions; a second compulsory preview-to-edit step is not introduced. Navigation menus use the same tree interaction language with ordered child rows.

Included: lazy trees, contextual new file/directory, rename, cut/paste, deletion confirmation, single-file upload, current-file replacement, code editor, fullscreen, navigation hierarchy and sibling ordering, existing publication validation links.

Excluded: file copy/duplicate, drag sorting or moving, new navigation creation, navigation metadata editing, recycle-bin management, ZIP initialization, publication-page redesign, autosave, durable draft storage, collaboration/history, global replacement, permission expansion and final deployment tracking. Backend changes are limited to the correctness prerequisites in the [companion](template-workspace-be.md); no endpoint/schema changes are planned.

## Source baseline

Plan HEAD `0d18866`, frontend HEAD `10dccff`, backend HEAD `badcd88`. Working-tree source was inspected. The plan already contained a modified workspace POC and untracked article-list POC/assets. The frontend had concurrent workspace/reliability changes in routes, layout, project context, templates, navigation, deployment and locales, including untracked workspace components/tests. The backend was clean. Preserve this work and recheck before implementation; HEAD alone does not describe the inspected frontend.

| Owning source | Current contract and consequence |
|---|---|
| [Directory](/source/pager-frontend/src/views/template/directory.vue), [editor](/source/pager-frontend/src/views/template/editor.vue), [routes](/source/pager-frontend/src/router/modules/project.ts) | Separate full-path routes; tables, PrismEditor, line numbers, Ctrl/Meta+S, literal replaceAll and shared draft/operation helpers already exist. Keep route names/URLs and cache compatibility. |
| [Layout content](/source/pager-frontend/src/layout/components/lay-content/index.vue) | Full-path component keys mean that a route switch can remount. Tree state must outlive an individual file route without retaining drafts in a new store. |
| [Template adapter](/source/pager-frontend/src/api/template.ts), [controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/TemplateController.kt) | Directory/content/binary reads and all writes require PROJECT_DEV. Existing APIs suffice for tree reads. |
| [Template entity](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/entity/TemplateEntity.kt), [type enum](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/enum/TemplateType.kt) | No child count. ROOT/DIRECTORY are expandable; a successful child read establishes empty state. Text types include XML as well as HTML/HTM/CSS/JS. Existing directory UI incorrectly sends XML to binary read; route XML to its supported text editor. |
| [Service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/TemplateService.kt) | Rename currently derives all types from the new extension, including directories. Move checks target kind/project but not ancestry. Companion fixes are prerequisites for safe folder operations. Copy remains TODO and is excluded. |
| [Uploader](/source/pager-frontend/src/views/template/component/UploadTemplate.vue), [clipboard](/source/pager-frontend/src/store/modules/templateClipboard.ts) | One file, at most 100 MiB, captured parent ID; existing clipboard holds source/project/move flag. Extend metadata without creating another clipboard. |
| [Navigation](/source/pager-frontend/src/views/navigation/navigation.vue), [adapter](/source/pager-frontend/src/api/navigation.ts), [service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/NavigationService.kt) | Children API returns project/self/parents/children; up/down swap adjacent sequences. No child-count field; no new detail endpoint is needed. |
| [Deploy](/source/pager-frontend/src/views/project/componets/Deploy.vue) | Validation errors already include template IDs and line numbers; links are developer-gated. Submission outcome is not final publication. |

OA inspiration was inspected in the local `oa-frontend` files `src/views/article/component/ArticleTreePanel.vue`, `ArticleTreeContextMenu.vue`, `src/views/article/articleTreeMenu.ts` and `src/views/article/article.vue`: persistent lazy tree, separate expand/click actions, current/context targets, resizable split, keyboard context menu. The OA CLI failed DNS resolution; online UI was not verified. Only interaction structure is reused, not OA tokens, permissions, copy or drag capabilities.

## 1. Tree and route state

Create a project-keyed in-memory tree owner shared by directory/editor route instances, with reference-counted consumers and generation checks. Keep the owner through same-project route remount gaps; zero consumers disposes listeners but does not immediately drop branch metadata. Cache metadata and expanded IDs only; content/drafts remain owned by the existing editor. Key by authenticated identity plus authoritative project ID; clear on identity change/logout and invalidate on permission change. Bound the cache to the currently active project; do not persist it.

Bootstrap a deep link with the existing directory/content response, adopt its authoritative project via the current project-context helper, and use `project.rootTemplateId` plus `parents` to seed the path. Load ancestor child lists only as required to reveal that path. Do not guess a parent from a URL or issue one request per descendant. A missing root disables the tree with `请先上传模板`; no ZIP flow is added.

- Tree keys use template IDs, never paths/names. Each branch tracks unloaded/loading/loaded/failed independently. Deduplicate concurrent reads of the same branch; responses belong to an identity/project/branch generation.
- Directory arrows expand/collapse without route changes or draft checks. Node labels navigate; selecting the current file does nothing. ROOT is a normal directory destination with no destructive menu.
- Keep expanded ancestors, selected ID, tree scroll and split width across same-project file routes. Deep-link reveal scrolls the selected node into view without collapsing other branches. Route-read failure clears the content pane and disables writes; it must not show the previous file as current.
- Binary nodes offer `打开文件` using the existing binary URL call, not code editing. Do not cache signed URLs. Text nodes open the existing editor route directly, including XML. Retain syntax highlighting, line numbers, keyboard save and current replacement capability; no editor-engine migration is required.
- Directory pane shows current path, child names/type/update time, `新建文件`, `新建目录`, `上传文件`, refresh and applicable paste action. No duplicate compulsory full file table is required in B. Root-back is disabled; nested back uses verified parents.
- Refresh a branch without reloading the current code snapshot. A branch refresh error retains its tree context with a retry marker, blocks actions dependent on that result and never clears a dirty editor.

```plantuml
@startsalt
{
{ "项目 / 企业官网 / 模板" }
{ "企业官网 · 模板文件" | "/pages/index.html" | "未保存" | [全屏编辑] }
{ { "⌄ company"; "  ⌄ pages"; "    index.html ···"; "    news.html"; "  › assets" }
| { { [批量替换] | [删除] | [保存] | [保存并测试发布] }; "1  <html>"; "2    ..."; "3  </html>" } }
}
@endsalt
```

## 2. Node operations and dialogs

Right-click and the focusable row-end `更多` button open the same menu. Current editor selection and context-menu target are separate. The menu names its target; every handler captures the target ID, parent and project before awaiting. Escape closes and restores node focus, outside click/scroll closes, keyboard arrows move between enabled items, and menus clamp to the viewport. A keyboard-accessible row-end button is always available, not hover-only.

| Target | Actions |
|---|---|
| Root/directory | Open, new file, new directory, upload one file, paste when eligible, refresh; rename/cut/delete only for non-root directories |
| Text file | Open editor, rename, cut, delete |
| Binary file | Open file, rename, cut, delete |

All reads and mutation actions use reactive PROJECT_DEV gating and handlers repeat permission checks. On permission loss keep the current draft read-only, close mutation menus, and disable submission; server rejection remains authoritative. Save-and-test-publish additionally requires PROJECT_DEPLOY. Do not make developer resources visible to new roles.

Creation inputs: **name** → nonempty single basename, no slash/backslash or `.`/`..` → `请输入有效名称` → blur and submit. Reject duplicate names already loaded in the target branch with `名称已存在`; server duplicate errors remain authoritative. Do not invent a maximum length or extension restriction unsupported by the API. Confirm fields show the fixed target path. Add response has no ID: refresh captured parent; remain in that directory instead of guessing the new ID. The companion preserves DIRECTORY type on rename; files retain existing extension-derived type behavior. File rename must preserve the exact derived TemplateType; reject type-changing extensions with `不支持更改文件类型，请上传新文件`. This conservative rule prevents text/binary storage confusion and stale precompilation when changing text categories. DIRECTORY remains DIRECTORY regardless of dots in its name.

The existing clipboard is extended with source name, parent ID and verified ancestry metadata. Cut marks a pending move and performs no mutation. Paste only targets a verified ROOT/DIRECTORY in the same project; reject itself, descendants and an unchanged parent. Show both source and destination paths. The backend companion repeats structural validation. Keep clipboard on failure, clear only after successful move; update source/destination branches. If refresh fails after a successful mutation, report refresh failure and mark affected branches stale rather than claiming the move failed or retrying it.

Serialize tree mutations with the editor operation gate: no overlapping save/publish/delete/rename/move/create/upload in this workspace. While an upload is active, block resource/target changes including tree/global navigation with `文件上传中，请稍候`; capture target at start and keep its dialog nondismissible. Other in-flight mutations disable target navigation until outcome is known. Editing during save remains supported. Rename/cut/delete of the dirty current file or its ancestor first uses the existing unsaved preflight; cancellation leaves tree, route and clipboard unchanged. Preserve unrelated dirty resources. No second draft registry is added.

Deletion uses the existing confirmation helper and recycle-bin endpoint; recovery UI is not added. A deleted current file/ancestor navigates to the captured surviving parent after success, using the existing operation-scoped discard authorization. Failure preserves the draft and route. Never classify API errors as cancellation.

```plantuml
@startsalt
{
{ "新建文件" | "目标 /pages" }
{ "文件名称" | "detail.html" }
{ [取消] | [创建] }
--
{ "新建目录" | "目标 /pages" }
{ "目录名称" | "archive" }
{ [取消] | [创建] }
--
{ "重命名 /pages/news.html" }
{ "新名称" | "updates.html" }
{ [取消] | [确认] }
--
{ "移动 /includes/header.html → /pages" }
{ [取消] | [粘贴到此处] }
--
{ "确认删除 /pages/news.html？" }
{ [取消] | [删除] }
}
@endsalt
```

Replacement remains literal `replaceAll(old, new)` on current in-memory content, not a regex/project operation. **Old string** → nonempty → `请输入原字符串` → submit. Empty replacement is permitted. Dialog states `仅当前文件，替换后需保存`; successful replacement marks the draft dirty without saving automatically. Reuse existing save snapshot/serialization and stop publication if newer edits appear while saving.

Upload retains the allowed-file contract (no new accept filter), one file <=100 MiB, multipart field `template`, captured template parent ID and application-response checking. Failed upload keeps selection for explicit retry; success says `模板上传成功。` followed by branch refresh. Refresh failure is separate. Do not automatically retry ambiguous mutation failures.

```plantuml
@startsalt
{
"仅当前文件 /pages/index.html，替换后需保存"
{ "原字符串" | "品牌故事" }
{ "新字符串" | "关于我们" }
{ [取消] | [替换] }
--
"上传模板文件 · 目标 /pages"
"只能选择1个文件，文件大小不大于100MB"
{ [选择文件] | "hero.jpg" }
"正在上传"
{ [关闭] | [开始上传] }
}
@endsalt
```

## 3. Fullscreen editing

Fullscreen is a page-level focus mode, not the browser Fullscreen API or account fullscreen utility. `全屏编辑` appears in the editor toolbar; `退出全屏` and Escape restore normal layout. It is available for a successfully loaded read-only editor as well as a writable one; it grants no permission.

Use one editor instance and one draft binding. Teleport the same editor surface to body in fullscreen (disabled Teleport in normal mode) rather than conditionally mounting two editors. Use a fixed viewport surface and Element Plus z-index management; dialogs/message boxes/menus must layer above it. Preserve text, dirty baseline, selection/caret, editor scroll and undo history on toggle. Save/replace/delete/publication controls and file path remain visible. Code occupies remaining height with its own scroll; normal global sidebar, breadcrumbs and tree are hidden/inert. No full-path route or cache key changes occur on toggle.

Contain focus inside the fullscreen surface while no dialog is active. Dialogs own focus/Escape first: Escape closes a replacement dialog or cancels a leave confirmation, without also exiting fullscreen. With no overlay, Escape exits fullscreen and returns focus to its trigger/caret without a dirty confirmation, since no resource is left. Native reload/close retains existing dirty protection. Busy save does not prevent a visual fullscreen toggle or cancel the request.

Lock/restore the actual page scroll container and body styles, preserving prior values; do not disrupt unrelated overlays. Cancelled navigation keeps fullscreen and draft intact. Successful resource navigation exits fullscreen; deactivation/disposal/logout/permission failures clean up listeners, focus/inert attributes and scroll locks. Restore previous tree width/scroll on exit. This mode is not persisted.

```plantuml
@startsalt
{
{ "/pages/index.html" | "未保存" | [批量替换] | [删除] | [保存] | [保存并测试发布] | [退出全屏] }
{ "1  <!doctype html>" }
{ "2  <html>" }
{ "3    ..." }
{ "4  </html>" }
"Esc 退出全屏"
--
"未保存的修改"
"离开后将丢失未保存的修改。"
{ [继续编辑] | [放弃修改并离开] }
}
@endsalt
```

The confirmation is an overlay state, not a permanent editor section. Fullscreen must not introduce another Ctrl/Meta+S listener.

## 4. Navigation tree and error-location handoff

Use the existing children response to seed root/ancestors and lazy branches, with independent identity/resource generations as for templates. No child counts are assumed: every unloaded navigation node may expand once; an empty successful read makes it a leaf. Selecting a node loads its ordered children on the right. Expanded branches may remain visible while sibling rows are reordered. Preserve name, identifier, type, createAt, updateAt and sequence; show metadata in compact rows.

Use up/down actions only on the right pane's current sibling list. Disable first-up/last-down, gate handlers with PROJECT_DEV, capture parent ID and serialize calls. Await mutation, then reload that parent and its tree branch in server sequence order. Failed reload marks the result stale with retry; it is not a failed/rolled-back sort. Do not optimistically invent new sequence values. Navigation menus offer only open/refresh and existing up/down operations; no template creation/upload actions leak into this tree.

```plantuml
@startsalt
{
{ "企业官网 · 导航层级" | "新闻中心 · 子菜单" }
{ { "⌄ 主导航"; "  品牌故事"; "  ⌄ 新闻中心"; "    公司新闻"; "    行业资讯" }
| { { "01 公司新闻 / company-news · LIST" | [上移] | [下移] | [子菜单] }; "创建时间 / 更新时间"; { "02 行业资讯 / industry-news · LIST" | [上移] | [下移] | [子菜单] } } }
}
@endsalt
```

Keep `Deploy.vue`'s template-ID links and developer permission check. Selecting an error file closes the validation dialog only after successful navigation; the tree reveals the file's actual ancestors. Selecting the current file only closes the dialog and focuses its editor. Use returned line numbers as text; automatic caret jumping is optional only if valid bounds can be checked locally, not a new API assumption. Other dirty files use existing leave protection. Retain the shared outcomes `submitted`, `validation-errors`, `ignored`; do not change project-page publication behavior. Saved analysis errors from the content-write response are separate from transport failures: content can be saved with template errors and must not be described as an unsaved failure. No consumer polling is introduced.

## 5. Layout and states

At 1440px use the established 128px global rail and a default 292px tree. Allow pointer/keyboard resizing between 220px and 420px while keeping at least 480px for the editor; clamp to available space after resize. Width is in-memory project presentation state only. Tree and code scroll independently. Long names ellipsize with complete path available on focus/hover. Use Pager Element Plus tokens in both themes; review concepts remain light.

At <=1100px use a tree drawer opened by `目录`, retaining the same owner/state; at <=760px integrate the separate global-sidebar drawer from the workspace POC without simultaneous focus traps. Editor and action bar remain usable with wrapped controls. At fullscreen, tree controls are omitted until exit. Node keyboard behavior supports arrows, Enter to open, row-end menu activation and focus restoration. A splitter has an accessible separator role, arrow-key resize and a reset control.

```plantuml
@startsalt
{
{ [目录] | "/pages/index.html" | [全屏编辑] }
{ [保存] | [保存并测试发布] }
"加载中"
--
"暂无文件"
{ [新建文件] | [上传文件] }
--
{ "加载失败" | [重试] }
--
"无权访问此内容"
}
@endsalt
```

These loading/empty/error/forbidden states are mutually exclusive; stale content cannot remain actionable. Unauthorized initial reads display no old project data.

## 6. Files and implementation order

| File (new unless existing) | Responsibility |
|---|---|
| `src/components/ResourceTree/index.vue`, `src/components/ResourceTree/ResourceTreeMenu.vue`, `src/components/ResourceTree/ResourceSplit.vue` | Presentational tree/menu/split primitives; no implicit OA permissions or mutations |
| `src/composables/useTemplateTree.ts`, `useNavigationTree.ts` | Identity/project owner, branch cache/generations, path reveal and invalidation |
| `src/views/template/components/TemplateWorkspace.vue` | Tree/editor or directory-summary composition shared by the two existing routes |
| Existing `src/views/template/directory.vue`, `editor.vue` | Route wrappers and existing mutation/editor owners; do not duplicate draft bindings or alter route keys |
| `src/composables/useEditorFullscreen.ts` | Surface focus/scroll/overlay lifecycle, no draft persistence |
| Existing `src/views/template/component/UploadTemplate.vue` | Captured target display and integration with workspace upload gate |
| Existing `src/store/modules/templateClipboard.ts` | Source label/parent metadata and same-project pending-move state |
| Existing `src/views/navigation/navigation.vue` | Tree plus ordered rows, explicit query/operation states and permission checks |
| Existing `src/views/project/componets/Deploy.vue` | Compatible error-file handoff; preserve both existing publication callers |
| Existing `locales/zh-CN.yaml`, `locales/en.yaml` | All new labels, errors, menu and accessibility text; preserve concurrent additions |
| `tests/resource-tree.test.mjs`, `tests/editor-fullscreen.test.mjs`, `tests/template-operations.test.mjs` | Focused state and interaction regression coverage |

1. Land the companion correctness fixes and backend regression checks before enabling folder rename/move in the new workspace.
2. Extract tree/split presentation and identity-bound metadata owners; verify old deep links and response races.
3. Integrate both route wrappers, text-type routing, directory actions, menus, shared operation guard and clipboard refresh.
4. Add fullscreen without remounting the editor; validate draft/focus/dialog/scroll behavior.
5. Integrate navigation ordering and error-file links, translations, responsive and permission states.
6. Run scoped local checks and acceptance. No backend schema/client regeneration is necessary for unchanged payloads.

## Acceptance and rollout

Meaningful automated tests must exercise branch request deduplication and stale responses, identity disposal, deep-link expansion, menu target capture, move ancestry rejection, source/destination refresh failure, operation exclusion and cancelled dirty transitions. Include XML routing and saved-with-analysis-errors behavior. Do not substitute source regex checks for asynchronous behavior.

Browser acceptance uses isolated mocks/local services, never remote mutations:

- Open an editor deep link, reveal its ancestors, expand another branch and switch files; maintain expansion/width/scroll. Reject the switch and verify original draft/route/current node remain intact.
- Create file/directory, rename directory without changing its type, reject duplicate names, cut then paste across siblings, reject cross-project/self/descendant targets, and verify failed moves preserve clipboard.
- Upload to A while attempting to navigate to B; target remains A, repeated submit/close is blocked. Separate upload success from reload failure.
- Save snapshot A while typing B; B remains dirty. One held Ctrl/Meta+S causes one request. Save-and-publish preserves validation/submission distinctions for both publication callers.
- Enter fullscreen with selection, scroll and undo history, replace/edit/save, then exit by button/Escape. Verify all state remains; dialogs are visible and first Escape belongs to the dialog. Cancel navigation, browser back and logout with a dirty fullscreen editor; cleanup after successful leave/remount is required.
- Verify normal and fullscreen behavior at 1440px, 1024px and 760px; long paths, keyboard menus, resizing, tree drawers, loading/empty/error/forbidden and runtime permission loss.
- Reorder navigation siblings, refresh both branch and list, test failure/retry and rapid parent changes; first/last moves remain disabled.
- Open a publication validation error in another file, then the current file; no second navigation prompt or false final-publication message occurs.

During implementation run `pnpm typecheck`, `pnpm build:staging`, non-mutating scoped `pnpm exec eslint <changed-files>`, and focused behavioral tests including existing reliability/workspace suites. Record unrelated baseline failures separately. Planning ran none of these application checks. GitHub Copilot reviewed the original plan and returned Revise; the two required corrections were incorporated before implementation. No post-implementation independent review is claimed.

Roll out backend correctness first, then frontend. No data migration is planned. Frontend rollback restores the previous layout but cannot reverse moves/deletes, submissions or discarded drafts. Backend rollback reintroduces the documented directory hazards and is not recommended after enabling these operations. Reference-document synchronization is a separate task; `doc/` is unchanged.


## Local implementation record — 2026-12-03

Implemented on the existing frontend/backend `develop` branches and plan `master`, preserving concurrent workspace, article-list and reliability changes. Everything remains uncommitted, unpushed and undeployed. The Copilot findings were resolved with an exact-file-type rename restriction and a locked recycle-delete contract; see the backend companion for verified service tests. No `doc/`, endpoint payload, generated schema, permission, database schema, consumer or OSS deployment changes were made.

Delivered: shared lazy resource trees with branch response ownership and deep-link reveal, persistent expansion/width/scroll metadata, resizable desktop split and narrow-screen drawer; direct code routes including XML; fixed-target contextual create/rename/cut/paste/delete/upload; one shared template operation gate integrated with existing unsaved preflight; same-instance Teleport fullscreen with selection/scroll/focus and overlay-first Escape; navigation sibling rows and existing up/down calls; publication error links that close after successful handoff. All new text and error mappings were added in both locales. Fullscreen remains page focus mode and does not change the browser/account fullscreen setting.

Browser validation used a loopback synthetic API, not real project data. Confirmed editor deep-link ancestor reveal, cancellation retaining dirty content, fullscreen preserving edited content, replacement dialog visible over fullscreen with first Escape retained by the dialog, exit plus one keyboard save, XML opening as text, direct file-to-file and file-to-directory navigation, new directory creation, directory rename preserving its displayed type, fixed-path single-file upload success and original branch refresh, cut/paste path confirmation and branch refresh, navigation first/last disabled buttons and a serialized up request, 760px directory drawer, and publication validation-error handoff to another editor with the correct tree selection. The upload browser tooling lost its session; reconnecting and separating chooser selection completed that check. The synthetic fixture verifies frontend request/response behavior only; directory type correctness is separately covered by backend tests.

Browser checks found and fixed a fragment-root transition that left route switches blank, plus a moved-source directory summary that required an additional refresh. The stored theme was retained; no forced light-theme migration was introduced. Layout concepts remain the selected light-mode SVG.

Acceptance limits: real MySQL locking behavior, authenticated CMS E2E, all runtime permission/cache/logout combinations, all viewport permutations, consumer results and deployed/human acceptance remain unverified. CMS was not booted against its default remote MySQL/RabbitMQ configuration. Backend tests used isolated H2 transactions; frontend used only local synthetic mutations. No automatic client regeneration was needed for unchanged payloads. Temporary services are stopped at closeout.


Final local checks: `pnpm typecheck`, scoped non-mutating ESLint and `pnpm build:staging` passed. The combined editor-reliability, resource-tree, fullscreen, template-operation and existing project-workspace behavioral suites passed 27 tests. Backend evidence is recorded in the companion (25 domain tests and CMS compilation). A final synthetic browser pass additionally confirmed new-file creation and cancel/confirm deletion returning to a readable surviving parent, including tag cleanup; desktop 1440px and intermediate 1024px layout checks supplemented the 760px drawer check. New errors 60013–60017 are localized. Tree-only branch refresh and mutation completion do not reload a dirty code draft.


## Local commit closeout — 2026-12-03

Operator acceptance for the agreed local scope was supplied by the commit request. Backend commit `e09506c` and frontend commit `8a1bf2c` were created on their existing `develop` branches. The frontend commit includes the minimal shared project-context helpers and draft-registry key accessor needed by the workspace; unrelated global navigation, article-library and project page changes remain uncommitted. Only the templateWorkspace sections of the locale files were included. Nothing was pushed or deployed.

The exact staged frontend candidate was exported to a temporary directory independently of unrelated working-tree files. Candidate type checking, scoped ESLint, 17 relevant behavioral tests and staging build passed. Stylelint found formatting/order issues and a duplicate fullscreen selector; these were repaired, preserving behavior, before the final candidate check and normal pre-commit hook. The hook passed Prettier, ESLint and Stylelint and restored unrelated unstaged locale changes. Backend offline domain/CMS checks passed using cached successful tasks; the original 25-test evidence remains applicable to unchanged backend source.

| Acceptance boundary | Evidence / next action |
|---|---|
| Storage-safe rename, structural move/delete, descendant layers and project lock | Unit and isolated H2 transaction tests passed; no schema change |
| Trees, draft/operation behavior and fullscreen | Local behavioral tests plus previously recorded synthetic browser acceptance passed |
| Candidate completeness and static/build checks | Isolated staged snapshot passed; no dependency on uncommitted application shell files |
| Plan links, Chinese literals and patch whitespace | Checked; Chinese occurrences are literal UI labels/wireframe copy |
| Authenticated CMS/MySQL and complete permission/cache/logout matrix | Not established; requires a verified isolated backend fixture and matching authenticated test accounts before deployed acceptance |
| Consumer/OSS/CDN and production/human acceptance | Not performed; remains outside this local commit and requires a separately authorized deployment/acceptance task |

Temporary verification services remain stopped. No umbrella step-status table applies.
