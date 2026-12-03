# Article List Workspace — Frontend POC

## Status and placement

Alternative C was provisionally selected on 2026-12-03. This document continues the existing workspace POC under `plan/poc/`; no release is allocated. Implementation and topic-scoped local commits were authorized on 2026-12-03 after the Copilot review. Alternative C remains the selected implementation direction; no deployment is authorized.

The selected direction uses list cards and a detail page with separate reference and configuration tabs. The [project workspace](project-workspace-fe.md) owns the 128px sidebar, grouped flyouts, breadcrumbs and project context. The [operation reliability POC](editor-operation-reliability-fe.md) owns dirty snapshots, leave protection, request ownership and mutation feedback. Those contracts are reused, not replaced. Template semantics remain governed by [template tags](../common/template-tags.md).

![Provisionally selected C](article-list-workspace-assets/selected-c.svg)

The editable 1440px light-theme SVG contains illustrative management/detail pages, dialogs and independent state examples. It was rasterized and visually inspected during design. The normative details below resolve omissions in the artwork: configuration is a tab rather than an accordion; list creation is a single form with a separate template picker, not a wizard; query reset and candidate pagination remain available. Status examples in the SVG are not permanent sections of the product.

## Goal and boundaries

Make the distinction visible between article bodies, article-list references and content-template binding. Preserve the current routes and APIs while making routine reference maintenance the primary detail-page task.

In scope: article-list management cards; detail reference/configuration tabs; new-list form; shared new-article dialog; existing-article association dialog; template picker; permission-aligned actions, responsive layout, translations and operation states.

Excluded: article-library/editor redesign, navigation-frame redesign, new APIs or schemas, bulk operations, sorting, drag ordering, autosave, new publishing actions, membership-count APIs, cross-project association, expanded roles/project visibility, reference-doc synchronization and changes to the other five design topics.

## Source evidence

Plan HEAD `0d18866`, frontend HEAD `10dccff`, backend HEAD `badcd88`. The plan working tree already contained edits to `project-workspace-fe.md`. The frontend had concurrent workspace/layout/router/locale/article/editor changes and untracked workspace helpers/tests; these are source evidence, not changes owned by this topic. Preserve them and recheck status before implementation. Backend behavior below was inspected statically; no runtime backend validation is claimed.

| Owning source | Verified behavior |
|---|---|
| [Management](/source/pager-frontend/src/views/article/articleLists.vue) | Server-paginated name search, template metadata, create/delete and detail navigation. Creation currently embeds the picker. |
| [Detail](/source/pager-frontend/src/views/article/articleList.vue) | Name/template save, immutable identifier, reference search and separate creation/association actions; shared unsaved-change and paged-query helpers already used. |
| [New article](/source/pager-frontend/src/views/article/components/AddArticleDialog.vue) | Title/description plus multiple selected lists; current-list defaults; create returns EmptyResponse and refreshes results. Candidate reads require ARTICLE_LIST_READ in the current component. |
| [Association](/source/pager-frontend/src/views/article/components/AddArticleItemDialog.vue) | Project-scoped article search and immediate per-row PATCH; no bulk payload or complete membership map. |
| [Picker](/source/pager-frontend/src/views/article/components/TemplatePicker.vue) | Lazy directory reads; only HTML/HTM leaves emit selection. Directory API requires PROJECT_DEV. |
| [List adapter](/source/pager-frontend/src/api/articleList.ts), [article adapter](/source/pager-frontend/src/api/article.ts) | Handwritten wrappers over generated schemas; unchanged payloads suffice. |
| [List controller](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/ArticleListController.kt) | Management search requires ARTICLE_READ; detail/item reads require ARTICLE_LIST_READ. These permissions are distinct. |
| [List service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/ArticleListService.kt) | Create rejects duplicate identifier, non-HTML template and wrong-project template. Duplicate/wrong-project references are rejected. Delete rejects existing precompiled list references, then deletes list items and the list, preserving articles. |
| [Article service](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/ArticleService.kt) | Article deletion removes article content and all its list references; this destructive action stays in the article library. |
| [Routes](/source/pager-frontend/src/router/modules/project.ts), [paged queries](/source/pager-frontend/src/composables/usePagedQuery.ts), [project context](/source/pager-frontend/src/composables/useProjectContext.ts) | Existing list routes remain valid; one-based UI maps to zero-based API; shared context is adopted from readable detail responses. |

The backend edit method does not repeat all create-time template checks. This frontend plan constrains selection to the current project and HTML/HTM files; it does not claim server hardening or change authorization.

## 1. Management cards

Retain `/project/:projectId/articleLists`. Keep the shell unchanged. Show heading, a concise explanation, submitted-name search with query/reset, then cards ordered exactly as returned by the server. At 1440px use three columns inside the workspace; each card shows name, immutable identifier, template name, creation date and `维护引用` (maintain references). Put `删除列表` (delete list) in the card overflow menu to reduce repeated destructive buttons. Keep `新建列表` (new list) at the right of the toolbar.

No per-card article count or article preview request is made. Long names wrap to two lines with full accessible text; identifiers and template names wrap or ellipsize with a full-value tooltip. Cards retain aligned actions without clipping. Pagination remains below the grid; total counts lists, not articles. Search/reset/size changes return to page 1 through usePagedQuery. No client-side sorting or all-pages loading.

```plantuml
@startsalt
{
文章列表
"文章库维护文章本体；文章列表组织引用并绑定内容模板。"
{ "列表名称" | [查询] | [重置] | [新建列表] }
{
{ 企业动态 | 品牌故事 | 服务指南 }
{ news | stories | service }
{ article.html | article.html | article.html }
{ "创建于 2026-12-01" | "创建于 2026-12-01" | "创建于 2026-12-01" }
{ [维护引用] | [维护引用] | [维护引用] }
{ [更多] | [更多] | [更多] }
}
{ "共 3 条" | ^20 条/页^ | [上一页] | "1" | [下一页] }
}
@endsalt
```

The overflow menu contains delete only with ARTICLE_LIST_WRITE. Maintenance links require ARTICLE_LIST_READ; management metadata remains readable with ARTICLE_READ even when detail is unavailable. Hide or disable the detail link with explanatory text rather than issuing forbidden reads. Template metadata is plain text for content users; developer navigation retains existing role and permission checks.

## 2. Detail tabs

Retain `/project/articleList/:articleListId`; use its response project for shell context. Default to `引用文章` (referenced articles). `列表设置` (list settings) is the second tab. Switching tabs is local presentation, not a save/discard or component disposal; drafts survive switching. Do not add another draft registry. Refresh/direct entry defaults to references; no tab persistence is necessary.

Reference toolbar: title input, query/reset, `关联已有文章` (associate existing article), `新建文章` (new article). Rows place title first, followed by update time, author metadata and secondary creation/association timestamps. Label publishAt as `关联时间` (association time): the service sets it on association; it is not evidence of deployed publication. Preserve pagination and default server ordering. Article title and view/edit actions require ARTICLE_READ; without it show non-clickable metadata and an access explanation. ARTICLE_WRITE alone does not grant editor read access. Article title opens the existing editor, remembering the trusted project association in the shared context; use `查看` (view) rather than `编辑` (edit) without ARTICLE_WRITE.

```plantuml
@startsalt
{
企业动态
{ [引用文章] | [列表设置] | "news / article.html" }
{ "文章标题" | [查询] | [重置] | [关联已有文章] | [新建文章] }
{ 品牌故事 | "更新 12-03 10:30" | "王 / 林" | [编辑] | [移出引用] }
{ 联系我们 | "更新 12-03 10:30" | "王 / 林" | [编辑] | [移出引用] }
"移出仅解除当前列表引用，文章本体仍保留。"
{ "共 2 篇" | ^20 条/页^ | [上一页] | "1" | [下一页] }
}
@endsalt
```

Settings shows required name (maximum 50 characters), immutable identifier and current content template. `更换模板` (change template) opens the shared picker; choosing a template changes only the local draft. `保存` (save) persists name/template together through the existing PUT. Do not toast that a local selection has been saved. Keep saved/dirty/saving/failed state adjacent to save. Put delete in a separate lower danger area. Viewing the template requires the existing developer route role and PROJECT_DEV; changing requires both PROJECT_DEV and ARTICLE_LIST_WRITE.

```plantuml
@startsalt
{
{ [引用文章] | [列表设置] }
{ 名称 | "企业动态" }
{ 标识 | "news（不可修改）" }
{ 内容模板 | "article.html" | [查看模板] | [更换模板] }
{ 未保存 | [保存] }
"保存配置不会自动发布站点。"
{ 删除列表 | [删除列表] }
}
@endsalt
```

## 3. New-list dialog and template picker

The new-list form requires name, identifier and template. Use top labels, 50-character input limits and field-local validation. Identifier must match `^[A-Za-z][A-Za-z0-9_-]{0,49}$`; name must contain non-whitespace text. This explicit frontend format check implements the existing placeholder guidance; do not claim it is already backend-enforced. Do not rewrite existing identifiers or add rename support. Show required/format validation on blur and submit; focus the first invalid control.

A selected-template summary opens a separate bounded picker dialog. Keep form inputs on picker cancel/error. Picker selection is local until `使用模板` (use template); cancel retains the previous choice. Tree nodes load lazily from the current project's rootTemplateId. Directories expand only; non-HTML/HTM files are disabled, with accessible reason. Do not invent rendered previews, global template search or template validation APIs. Missing roots disable selection and explain `请先上传模板` (upload templates first). Each failed directory load has explicit retry; loading, truly empty and failed children are distinct. Capture project/parent/request generations; old-project responses cannot replace the current tree.

```plantuml
@startsalt
{
新建列表
{ 名称 | "企业动态" }
{ 标识 | "news" }
"以字母开头，仅含字母、数字、- 和 _，最多 50 字符。"
{ 内容模板 | "article.html" | [选择模板] }
{ [取消] | [创建列表] }
}
@endsalt
```

```plantuml
@startsalt
{
选择内容模板
"企业官网 / templates"
{ "目录 content" | "article.html（已选）" }
{ "目录 assets" | "style.css（不可选）" }
{ [取消] | [使用模板] }
}
@endsalt
```

POST `/v1/article_list` sends `{projectId, templateId, name, identifier}`. On success close/reset and refresh management results, without automatic detail navigation because EmptyResponse has no new ID. On server rejection retain input/selection and existing HTTP reporting; do not duplicate generic error toasts. Known failures include ArticleListIdentifierExist, ArticleListTemplateFormatError and TemplateNotBelongToProject. New-list creation is gated by ARTICLE_LIST_WRITE and PROJECT_DEV because it requires protected template reads.

## 4. New-article dialog

Retain the shared AddArticleDialog contract used by the article library. From list detail, preselect the current readable list. Keep required title (50 characters), optional description (250), selected-list removable chips and paginated candidate lists. Removing a chip changes only the creation payload; it never deletes a list or existing reference. Deduplicate selection by articleListId, not object identity; preserve selections across pages. No extra list selector API is introduced.

```plantuml
@startsalt
{
新建文章
{ 标题 | "2026 年冬季产品发布与客户服务安排" }
{ 描述 | "面向客户的冬季服务与产品信息。" }
{ 已选列表 | "企业动态 ×" }
{ 候选列表 | "品牌故事 / stories" | [选择] }
{ "共 3 个列表" | [上一页] | "1" | [下一页] }
"取消选择仅改变本次关联，不删除列表。"
{ [取消] | [创建文章] }
}
@endsalt
```

Submit POST `/v1/article` with `{projectId,title,description,articleListIds}` under ARTICLE_WRITE only; do not add ARTICLE_LIST_WRITE as a new requirement. Candidate reads retain ARTICLE_LIST_READ plus the actual search endpoint's ARTICLE_READ requirement. Without both, omit candidate fetching while retaining known readable defaults and creation capability. Do not expand project visibility to populate choices. Use paged request ownership, empty/error/retry states, reset page on setup/size and isolate each dialog session.

Creation returns EmptyResponse. Close/reset after success and refresh the current references; do not navigate to a guessed article ID, automatically open the editor or publish. If the current list was deselected, the new article may not appear in this list; use neutral creation feedback and retain the article-library navigation supplied by the shell.

## 5. Associate an existing article

Use project-scoped search with title, query/reset, dates and author metadata. Each row has an immediate `关联` (associate) action; no checkbox batch flow. On success keep the dialog open, show acknowledgement for that successfully associated row in this session and refresh references. Acknowledgement is session-local, not a complete preexisting membership badge. Do not infer all memberships from the current detail page. Existing duplicate membership receives ArticleListArticleExist; show the server result without retrying automatically. Wrong-project association receives ArticleListArticleMismatching.

```plantuml
@startsalt
{
关联已有文章
"目标列表：企业动态"
{ "文章标题" | [查询] | [重置] }
{ 品牌故事 | "更新 12-03 10:30" | [关联] }
{ 联系我们 | "本次已关联" }
{ "共 3 篇" | ^10 条/页^ | [上一页] | "1" | [下一页] }
{ [关闭] }
}
@endsalt
```

Search requires ARTICLE_READ; write requires ARTICLE_LIST_WRITE. Show the association entry only with both. Use usePagedQuery with a 10-row initial size, one submit handler for Enter/click, latest-query ownership and setup reset. Each mutation captures list/project/article/session identity; disable competing mutations and target-changing close while pending. Failed mutations preserve the candidates. Search-generation and mutation-generation ownership are separate; old responses cannot mark a new session's rows as associated.

## 6. Destructive operations and state contracts

| Action | Existing endpoint and effect | Feedback |
|---|---|---|
| Remove reference | DELETE `/v1/article_list/{articleListId}/article/{articleId}`; removes one reference | Explicitly preserve article and other lists; refresh current page and clamp last page. |
| Delete list | DELETE `/v1/article_list/{articleListId}`; removes list/references, preserves articles | Display the exact list name in the confirmation message; no typed-name input is required; ArticleDeleteRejectedDueToPagerListExisting is rejection, not success. No force-delete or guessed dependency resolver. |
| Delete article | DELETE `/v1/article/{articleId}`; removes body and all references | Remains outside this detail UI, in the article library with ARTICLE_WRITE and existing confirmation. |

```plantuml
@startsalt
{
移出引用
"从企业动态移出联系我们？文章本体和其他列表引用保留。"
{ [取消] | [移出引用] }
}
@endsalt
```

```plantuml
@startsalt
{
删除列表
"删除企业动态及其引用关系？文章本体保留。"
{ [取消] | [删除列表] }
}
@endsalt
```

Reuse useConfirmedAction and unsaved preflight. Extend run with an optional fourth options argument for translated title, confirmButtonText and successMessage; defaults preserve every existing caller. Reference removal supplies explicit remove wording and a reference-removed success message. List deletion supplies list-delete wording. Add focused cancellation/failure/refresh regression tests for the extension. This is a scoped helper extension, not an incidental API rewrite. Cancellation is distinct from HTTP failure. A successful intentional deletion clears only its own dirty baseline before navigation; a rejected deletion preserves it. Mutation success followed by failed refresh/navigation is reported separately and never triggers an automatic repeat mutation. In-flight saves/associations/deletions prevent overlapping writes to the same list. Do not introduce cross-user locks or an autosave mechanism.

Read access remains separate: management ARTICLE_READ; detail/reference reads ARTICLE_LIST_READ; article candidates ARTICLE_READ; template directories PROJECT_DEV. Repeat reactive permission checks in handlers. Without list write, settings are read-only and reference removal/save/delete are absent. With ARTICLE_WRITE but no list write, new-article creation remains available from a readable detail. Without PROJECT_DEV, the current template remains visible as metadata and cannot be changed. No role/permission grant is implied by project context.

```plantuml
@startsalt
{
"加载中：不显示旧数据，不允许写入。"
{ "尚无列表" | [新建列表] }
{ "尚无引用文章" | [关联已有文章] | [新建文章] }
{ "没有匹配结果" | [重置] }
{ "读取失败" | [重试] }
"无权访问此内容"
"只读：当前配置仍可查看。"
{ "保存中" | [保存中] }
{ "保存失败，输入已保留" | [重试保存] }
{ "操作已完成，但刷新失败" | [重试读取] }
}
@endsalt
```

These are mutually exclusive state examples; action visibility always follows permissions. Query pagination is disabled while unavailable. Retry reads use the last submitted snapshot. Failed saves preserve drafts and saved baselines. Name/template dirty tracking spans both tabs and shell navigation, using the reliability POC's exact-payload acknowledgement.

```plantuml
@startsalt
{
未保存的修改
"离开后将丢失未保存的修改。"
{ [继续编辑] | [放弃修改并离开] }
}
@endsalt
```

## Responsive and accessibility behavior

Keep the shared 128px sidebar above its existing mobile drawer breakpoint. Use three card columns when content width permits, then two and one with a minimum card width near 320px. Detail tabs retain full-width content; settings fields have a bounded readable width. Toolbars wrap without shrinking text or hiding actions. Tables preserve title/actions with controlled overflow on narrow desktops. Dialog width is bounded by `min(720px, viewport - 32px)`, with scrollable content and reachable footer. Tab switching preserves the mounted draft. Focus returns to the triggering control on close; Escape/cancel is disabled only during an active write. Picker keyboard navigation distinguishes expansion from selection. Errors/status include text, not color alone. Apply both existing themes and bilingual keys; SVG light mode does not override user theme preferences.

## Implementation modules and order

1. Recheck concurrent edits, current routes/context, locales and shared reliability helpers. Preserve the existing workspace changes; do not rewrite shell or helper APIs incidentally.
2. Redesign `src/views/article/articleLists.vue` into cards with toolbar/pagination, exact read/write gates and new-list form. Add focused new-list/picker wrapper components under `src/views/article/components/` only if needed to avoid duplicated dialog state.
3. Refactor `src/views/article/articleList.vue` into reference/settings tabs, preserving one loaded resource owner and dirty registration. Add contextual copy, immutable identifier, accurate time labels and explicit removal actions.
4. Update `TemplatePicker.vue` and its callers together for staged selection, error/retry, root reset and ownership. Preserve the emitted template object contract or adapt every in-scope caller explicitly.
5. Update `AddArticleDialog.vue` and `AddArticleItemDialog.vue` for the described selection/pagination/session/permission states. Regression-check the article-library caller of the shared creation dialog.
6. Add visible/accessibility keys to `locales/zh-CN.yaml` and `locales/en.yaml` without overwriting concurrent edits. Use theme tokens and scoped styles; retain the existing routes and handwritten adapters. No generated schema/client regeneration, backend restart, migration or backend build is required.
7. Add focused behavior tests in `tests/article-list-workspace.test.mjs` using the existing Node/Vite SSR test pattern; execute local static/build checks and isolated browser acceptance below during implementation.

## Acceptance and rollout

Meaningful automated cases: tab switching preserves dirty settings; exact saved snapshot does not clear edits made while saving; project/list/dialog-session changes invalidate pending reads; Enter issues one query; search/reset/size use page 1; stale failure cannot overwrite a newer success; removing the only last-page reference clamps/refetches; selection persists across candidate pages and deselects by ID; picker rejects directory/non-HTML selection; duplicate association does not become success; refresh failure after a successful mutation never repeats the mutation. Permission fixtures must separately exercise ARTICLE_WRITE without list write, list write without PROJECT_DEV, management read without detail read and missing candidate-read permissions.

Implementation commands: `pnpm typecheck`, `pnpm build:staging`, scoped non-fixing `pnpm exec eslint <changed-files> --max-warnings 0`, scoped `pnpm exec stylelint <changed-vue-style-files>`, and `node --test tests/article-list-workspace.test.mjs`. Run existing home/reliability/workspace behavioral tests when shared integration is touched. Record unrelated baseline failures instead of expanding scope.

Use isolated local fixtures for browser acceptance; never send acceptance mutations to staging/production. Exercise the full management → new list → picker → detail → new article/association → settings save → remove/delete flow; all empty/loading/error/forbidden/read-only states; long names; pagination; repeated submit; keyboard/focus; 1440px and a narrower desktop/mobile dialog; both themes/locales. Verify the current shell context after article navigation and missing root behavior. Creation/association/save feedback must not claim site publication. Authenticated backend acceptance and deployed/human acceptance remain separate evidence.

No data migration is needed. Rollout is frontend-only after its workspace/reliability dependencies are available. Rollback restores these views/components without changing persisted objects; it cannot undo a successful delete or restore discarded edits. API authorization remains authoritative. No release index is created because the existing POC directory has none. No `doc/` or release notes are changed.

The selected composition remains provisional. No additional material product decision is required to implement the bounded frontend contract; Copilot returned Revise; its two required corrections (article read gating and explicit confirmation-helper options/displayed-name semantics) are incorporated. A fresh independent re-review has not been performed.


## Implementation clarifications

Dialog sessions require explicit query invalidation before reuse and on close. Add a backwards-compatible invalidate method to usePagedQuery that invalidates generations and clears unavailable data; existing callers retain their behavior. The association dialog retains a 10-row initial size. This bounded shared-helper extension is covered by race and disposal tests.

## Local implementation and verification — 2026-12-03

Implemented on frontend `develop`, with this plan on `master`; backend unchanged. The two Copilot Required findings were incorporated before implementation. No fresh independent re-review was requested. No API/schema changes, remote mutations, reference-doc edits, push or deployment were performed.

Delivered card management and reference/settings tabs; staged template confirmation with lazy-directory failure/retry; session-owned creation/association dialogs; stable ID-based selection; exact read/write gating; explicit reference-removal confirmations and feedback; bounded scrollable dialogs, narrow-table containment and bilingual theme-token styling. Async validation is followed by another permission/busy check so simultaneous submits cannot send duplicate creates. Shared useConfirmedAction options retain old defaults. usePagedQuery invalidation prevents closed dialog results from resurfacing.

The concurrent workspace topic owns project-context import/adoption/article-association integration in articleList.vue, and its shell/locales/helpers remain protected work. Those integration lines are retained in the working tree but excluded from this topic's local commit. A standalone candidate snapshot containing committed baseline plus only this topic was compiled and tested, so this topic's commit does not depend on uncommitted workspace modules to compile. The selected shell is available through the prerequisite workspace changes; this topic does not commit those changes.

Verification:

- Full current working tree: typecheck and staging build passed; scoped non-fixing ESLint (zero warnings) and stylelint passed.
- Behavioral checks: 10 new component/helper tests plus 26 existing workspace/home/reliability/navigation checks passed (36 total). Checks cover defaults without candidate permission, ID-based deselection, closed-session response invalidation, duplicate/overlapping association, article read gating, dirty tabs and snapshot saves, HTML-only selection, directory retries, confirmation options/defaults, read/write permission combinations and duplicate asynchronous validation.
- An isolated candidate snapshot excluding unrelated workspace changes passed typecheck, the 26 applicable new/baseline behavioral checks and staging build. Direct installed CLI entrypoints were used because pnpm's dependency-status check attempted to reinstall a symlinked node_modules directory; no dependency reinstall was performed.
- Local browser acceptance used synthetic data only: API `127.0.0.1:19203`, Vite `127.0.0.1:19202`. Observed management cards; list creation with HTML selection and CSS rejection; detail tabs retaining edits; metadata save; article creation with current-list defaults; existing-article association acknowledgement; explicit reference removal and correct success wording; list deletion and return to management; English/Chinese and light/dark rendering; 1440px desktop and 720px dialog/table layout. A discovered narrow-container overflow was repaired and visually rechecked. Browser console error inspection returned no errors for this flow.
- Initial test-harness failures (root resolution, SSR context and nonreactive mock permissions), style-order findings and duplicate-submit test coverage were resolved before final passing checks. They were not counted as application passes.

Remaining external acceptance boundaries: real-role authenticated backend behavior, deployed runtime/OSS/CDN results, and production/human acceptance are not established by local fixtures. The complete UI state/permission matrix was covered by targeted component/helper fixtures rather than every combination in a live backend browser session. No automatic publication or cross-user locking is implied.

Frontend local commit: `eeab930` (`Add article list workspace with reference and settings tabs`). Hook formatting/lint checks passed; the committed content exactly matches the validated candidate. Unrelated workspace modifications remain uncommitted. No push or deployment occurred.
