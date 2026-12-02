# Frontend migration step 4: port the views

Step 4 of the [VAB → vue-pure-admin migration](frontend-pure-admin.md). It ports every routed
Pager screen to `<script setup lang="ts">` on the pure-admin scaffold. The acceptance matrix in §5
is the parity checklist the umbrella requires before porting starts.

- **Repository / branch:** `pager-frontend`, branch `master`, on top of
  [step 3](frontend-pure-admin-step3.md). The views call the typed API modules from step 3 and the
  auth/HTTP layer from [step 2](frontend-pure-admin-step2.md).
- **Source of truth for parity:** the VAB tree at tag `legacy/vab` (`d53ac31`), available read-only
  under `legacy/` since step 1. Line references below are to that baseline.
- **Delivery:** one PR per feature group, in the order of §6. Each PR ticks its rows of §5.

## 1. Inventory

| Route (VAB) | Route (new) | View files (VAB) | Lines |
|---|---|---|---|
| `/login` | `/login` | [login/index.vue](/source/pager-frontend/src/views/login/index.vue) | 367 |
| `/register` | `/register` | [register/index.vue](/source/pager-frontend/src/views/register/index.vue) | 360 |
| `/403`, `/404` | `/error/403`, `/error/404` | [403.vue](/source/pager-frontend/src/views/403.vue), [404.vue](/source/pager-frontend/src/views/404.vue) | 239 + 239 |
| `/callback` | — (deleted) | [callback/index.vue](/source/pager-frontend/src/views/callback/index.vue) | 24 |
| `/index` | `/home` | [index/index.vue](/source/pager-frontend/src/views/index/index.vue) + `PageHeader`, `Projects`, `AccessKeys`, `Users` | 98 + 127 + 74 + 65 + 183 |
| `/project/:projectId` | same | [project/project.vue](/source/pager-frontend/src/views/project/project.vue) + `componets/ProjectInformation`, `ProjectFunctions`, `Deploy`, `UploadZip` | 121 + 123 + 246 + 77 + 190 |
| `/project/add` | same | [project/addProject.vue](/source/pager-frontend/src/views/project/addProject.vue) | 181 |
| `/project/:projectId/articles` | same | [article/articles.vue](/source/pager-frontend/src/views/article/articles.vue) + `AddArticleDialog` | 186 + 253 |
| `/project/article/:articleId` | same | [article/article.vue](/source/pager-frontend/src/views/article/article.vue) | 261 |
| `/project/:projectId/articleLists` | same | [article/articleLists.vue](/source/pager-frontend/src/views/article/articleLists.vue) + `TemplatePicker` | 321 + 84 |
| `/project/articleList/:articleListId` | same | [article/articleList.vue](/source/pager-frontend/src/views/article/articleList.vue) + `AddArticleDialog`, `AddArticleItemDialog`, `TemplatePicker` | 422 + 165 |
| `/project/template/:templateId/directory` | same | [template/directory.vue](/source/pager-frontend/src/views/template/directory.vue) + `component/UploadTemplate` | 469 + 190 |
| `/project/template/:id/editor` | `/project/template/:templateId/editor` | [template/editor.vue](/source/pager-frontend/src/views/template/editor.vue) + `Deploy` | 293 |
| `/project/navigation/:navigationId` | same | [navigation/navigation.vue](/source/pager-frontend/src/views/navigation/navigation.vue) + `TemplatePicker` | 248 |

**Not ported (unreachable or VAB demo):** `index/dashboard.vue` and `index/components/{Trend,
Branch,Rank,Tabs,Order,Plan,Target}.vue`, the empty `index/components/AccessKey.vue` and
`template/component/AddTemplate.vue`, and all of `setting/` (`personalCenter`, `roleManagement`,
`userManagement`, `systemLog`). No route reaches any of them, and the `setting/` views call VAB mock
endpoints (`/userManagement/*`, `/roleManagement/*`, `/systemLog/getList`) that the backend does
not have. The umbrella's step-4 order listed "settings"; that entry is withdrawn.

## 2. Routes

`src/router/modules/home.ts` (from step 1) keeps `/home`. New `src/router/modules/project.ts`:

```ts
import { ALL_ROLES, DEV_ROLES, MANAGER_ROLES } from "@/router/roles";
const Layout = () => import("@/layout/index.vue");

export default {
  path: "/project",
  component: Layout,
  redirect: "/home",
  meta: { title: "项目", showLink: false, rank: 10 },
  children: [
    { path: "/project/add", name: "AddProject", component: () => import("@/views/project/add.vue"),
      meta: { title: "新增项目", showLink: false, roles: MANAGER_ROLES } },
    { path: "/project/:projectId", name: "Project", component: () => import("@/views/project/index.vue"),
      meta: { title: "项目管理", showLink: false, roles: ALL_ROLES } },
    { path: "/project/:projectId/articles", name: "Articles", component: () => import("@/views/article/articles.vue"),
      meta: { title: "文章", showLink: false, roles: ALL_ROLES } },
    { path: "/project/article/:articleId", name: "EditArticle", component: () => import("@/views/article/article.vue"),
      meta: { title: "编辑文章", showLink: false, roles: ALL_ROLES } },
    { path: "/project/:projectId/articleLists", name: "ArticleLists", component: () => import("@/views/article/articleLists.vue"),
      meta: { title: "文章列表", showLink: false, roles: ALL_ROLES } },
    { path: "/project/articleList/:articleListId", name: "EditArticleList", component: () => import("@/views/article/articleList.vue"),
      meta: { title: "编辑文章列表", showLink: false, roles: ALL_ROLES } },
    { path: "/project/template/:templateId/directory", name: "TemplateDirectory", component: () => import("@/views/template/directory.vue"),
      meta: { title: "模板列表", showLink: false, roles: DEV_ROLES } },
    { path: "/project/template/:templateId/editor", name: "EditTemplate", component: () => import("@/views/template/editor.vue"),
      meta: { title: "编辑模板", showLink: false, roles: DEV_ROLES } },
    { path: "/project/navigation/:navigationId", name: "Navigation", component: () => import("@/views/navigation/index.vue"),
      meta: { title: "导航菜单", showLink: false, roles: DEV_ROLES } }
  ]
} satisfies RouteConfigsTable;
```

`/project/add` is declared before `/project/:projectId`. vue-router ranks static segments above
params anyway; the order is for readability. Roles derive from the backend `@Permitted` values each
screen's load call needs (§5, column "Gate"). `/register` goes into `remaining.ts` with
`showLink: false` and is added to the guard's `whiteList` in `src/router/index.ts`. The VAB menu
icons are dropped, because none of these routes appears in the menu.

`keepAlive` stays at its default `false` for every route. Each view loads its data on mount and
when its route params change.

## 3. Shared porting rules

Apply the replacements in §1.3 of the umbrella, plus the following.

| Topic | Rule |
|---|---|
| Component style | `<script setup lang="ts">`; props/emits typed; `defineExpose` for the `show()` / `setup()` methods that parents call on dialogs |
| Data types | Request/response types from `src/api/generated` via the step-3 wrappers; no `any` in views |
| Tabs | New `src/composables/usePagerTag.ts` (below). Required because pure-admin's `handleTags("push")` drops routes with `showLink: false` |
| Messages | `message(text, { type })` from `@/utils/message` for toasts; `ElMessageBox.confirm(text, title, { confirmButtonText: "确认", cancelButtonText: "取消", type: "warning" })` for confirmations |
| Loading flags | Always reset in `finally` (fixes several VAB screens where a failed call left a spinner on) |
| Cancel vs failure | A confirm cancel shows info `已取消`. An API failure shows only the HTTP layer's mapped error, not `已取消` as well |
| Uploads | `el-upload` gets `:headers` with `Authorization`, set in `:before-upload` from `await getValidAccessToken()` (step 2), and `:action` from `import.meta.env.VITE_API_BASE + "/v1/..."` |
| Element Plus 2.13 | `type="text"` → `link type="primary"` (or `link type="danger"` for 删除), `size="mini"` → `small`, `label-width="100"` → `"100px"`; `<upload-filled />` from `@element-plus/icons-vue` |
| Icons | `<IconifyIconOffline icon="ri:<name>" />` with the VAB RemixIcon name (`vab-icon icon="code-box-line"` → `ri:code-box-line`) |
| Cards / query bars | `vab-card` → `el-card shadow="never"`; `vab-query-form` + panels → `el-form :inline` inside an `el-row justify="space-between"` |
| SCSS | `$base-*` resolves through the step-1 shim. The editor's unscoped global `<style>` block (VAB `editor.vue` l.283-292) is dropped |
| Permissions | `v-perms="'<UserPermission>'"` on controls whose endpoint needs a permission that not every allowed role holds (§5 "Gate") |

```ts
// src/composables/usePagerTag.ts
/** Show the current (menu-hidden) route as a tab and keep its title in sync with loaded data. */
export function usePagerTag() {
  const route = useRoute();
  const tags = useMultiTagsStoreHook();

  function setTitle(title: string) {
    const existing = tags.multiTags.find(t => t.path === route.path);
    if (existing) {
      existing.meta = { ...existing.meta, title };
      tags.tagsCache(tags.multiTags);
      return;
    }
    tags.handleTags("push", {
      path: route.path, name: route.name, params: route.params, query: route.query,
      meta: { title, dynamicLevel: 5 }
    });
  }

  /** Close the current tab (VAB `tabs/delVisitedRoute`). */
  const close = () => tags.handleTags("splice", route.path);

  return { setTitle, close };
}
```

`templateClipboard` is ported as `src/store/modules/templateClipboard.ts`
(`defineStore("pager-template-clipboard", …)`). It has the same state
(`isClipboardEmpty`, `clipboard: { templateId, projectId, isMove }`) and actions `setClipboard()`
and `clearClipboard()`. It is still in-memory only.

## 4. Behaviour changes and dropped controls

The port keeps behaviour, except for the changes below. Every row is deliberate and is verified by
the matrix.

### 4.1 Fixed while porting

| Screen | VAB behaviour | New behaviour |
|---|---|---|
| Register | Phone/SMS demo form posting to non-existent `/v1/user/register` | Real organization registration against `POST /v1/organization/register` (§5 R-1..R-3) |
| Login | Failed login still pushes the redirect target (l.175-176) | Stays on `/login` |
| Home → AccessKeys | Card shown to every role; DEVELOPER/CUSTOMER get error 20002 | Card rendered only with `v-perms="'ACCESS_KEY_READ'"` |
| Home → Projects | 新增项目 shown to every role | `v-perms="'PROJECT_WRITE'"` |
| Project → functions | Cards shown regardless of permission | Gated per §5 P-2 |
| UploadZip | No reload after upload; project stays `INIT` on screen | Emits `uploaded`; the project page reloads |
| UploadZip / UploadTemplate | `multiple` while text says one file; no size check | `:limit="1"`, `before-upload` rejects files > 100 MB with the existing alert copy |
| Template directory | Upload target fixed to the first directory after in-page navigation | Upload target follows the current `templateId` |
| Template directory | 返回 at top level throws after showing `已经是最顶层，无法返回！` | Shows the message and stops |
| Template editor | 删除 stays loading forever after cancel | Loading reset in `finally` |
| Template editor | `Ctrl+S` on keyup also opens the browser save dialog | `keydown.ctrl.s.prevent` / `keydown.meta.s.prevent` |
| Template editor | Prism highlighter always uses `languages.js` | Picks `markup` for HTML/HTM, `css` for CSS, `js` for JS |
| Article / article list forms | Validator calls `callback()` then `callback(Error)` (articleLists l.181-186, articleList l.213-218); article save skips validation | Validators return after `callback()`; save validates first |
| AddArticleDialog | Pagination total always 0; reset clears `name` instead of `title`; defaults mutated by reference | Correct total; reset clears `title`; defaults copied |
| Navigation | Breadcrumb renders only the project name (undefined `navigationTemplates`) | Breadcrumb dropped; the page title is the navigation identifier via `usePagerTag` |
| 403 / 404 | 5 s auto-redirect to `/` | pure-admin error pages (button back to `/home`, no countdown) |

### 4.2 Dropped (dead in VAB, not ported)

| Screen | Control | Why |
|---|---|---|
| Home | `Users` card (table never loaded, 提交 is a TODO) | Non-functional. Deferred |
| Home | 新增密钥 (no-op handler) | Non-functional. Deferred |
| Home | `PageHeader` demo `VabAvatarList` and `participants` text | VAB demo content |
| Project | 正式发布 (handler undefined) | Non-functional. Deferred |
| Project | 删除项目 dialog's 用户密码 field (never sent) | The backend takes no password. Replaced by a plain confirm |
| Template directory | 批量剪切, 批量删除 (wired to refresh), 回收站 (no handler), 复制 (`敬请期待`), selection column | Non-functional. Deferred |
| Navigation | 新建列表导航页 dialog (handlers undefined), 回收站, 返回 (handler undefined), selection column | Non-functional. Deferred |
| Article | Quill custom image button (VAB demo upload to `vab-unicloud…`) | VAB demo |
| `/callback` | Social-login callback | VAB social login removed |

**Deferred features** (each needs its own plan; the backend endpoints exist): user list/add
(`GET /v1/user`, `POST /v1/user/{admin,developer,customer}`), access-key add
(`POST /v1/access_key`), production deploy (`PATCH /v1/project/{id}/deploy/PRODUCTION`), template
copy (`PATCH /v1/template/{id}/copy_to/{target}`), navigation create/move/delete, recycle bin
(`PATCH /v1/project/{id}/clear_recycle_bin`).

## 5. Acceptance matrix

**Gate:** the permission the screen or action needs (from the backend `@Permitted`). Roles holding
it: `PROJECT_WRITE`, `ACCESS_KEY_READ` → OWNER, ADMIN; `PROJECT_DEV` → OWNER, ADMIN, DEVELOPER;
`PROJECT_READ`, `PROJECT_DEPLOY`, `ARTICLE_*` → all roles.
**Verify:** **B** = authenticated browser check against the local API; **S** = source inspection plus
`pnpm typecheck`. Record B results separately from S results.
**States:** L = loading indicator, E = empty state, F = failure (mapped error toast; spinner cleared).

### Login / register / errors

| ID | Action | Gate | Success | Failure / states | Verify |
|---|---|---|---|---|---|
| L-1 | 登录 with `请输入用户ID` / `请输入密码` (Enter also submits); eye icon toggles visibility | public | `/v1/user/login` → `/v1/user/me` → `/home` (or `redirect` query, except `/error/*`) | `用户ID不能为空`, `密码不能少于4位`; 20004/20005 toast; button L | B |
| L-2 | 注册 link | public | `/register` | — | B |
| L-3 | Footer `荆门市鑫网科技发展有限公司`, `鄂ICP备13007511号-2`, headings `Pager CMS` / `次世代云端建站工具` | public | Rendered with the existing links | Layout `:xs=24` single column | B |
| R-1 | 注册 form: 组织ID, 用户ID, 用户名, 邮箱, 密码 | public | `POST /v1/organization/register` `{ organizationIdentifier, userIdentifier, name, mail, password }` → toast `注册成功，请登录` → `/login` | Required messages `请输入组织ID`, `请输入用户ID`, `请输入用户名`, `请输入合法的邮箱地址`, `密码不能少于4位`; 10002 / 20003 / 20006 toast; button L | B |
| R-2 | 登录 link | public | `/login` | — | B |
| R-3 | Visit `/register` while logged out | public | Page renders (route is in the guard `whiteList`) | — | B |
| X-1 | Open a route whose `meta.roles` excludes the user (for example `/project/add` as DEVELOPER) | — | `/error/403` | — | B |
| X-2 | Unknown path | — | `/error/404` | — | B |

### Home (`/home`)

| ID | Action | Gate | Success | Failure / states | Verify |
|---|---|---|---|---|---|
| H-1 | Greeting card | all | Avatar from `/me`, greeting by hour (`早上好 …，又是元气满满的一天。` … `晚上好 …，愿你天黑有灯，下雨有伞。`) | — | B |
| H-2 | 我的项目 table | `PROJECT_READ` | `GET /v1/project`: columns 创建日期, 项目名称 (link → `/project/{id}`), 项目ID, OSS区域, 状态 | L; E (`暂无数据`); F | B |
| H-3 | 新增项目 | `PROJECT_WRITE` | `/project/add` | Hidden for DEVELOPER/CUSTOMER | B |
| H-4 | 我的密钥 table | `ACCESS_KEY_READ` | `GET /v1/access_key`: 创建日期, 秘钥名称, Access Key ID, Access Key ID Secret (masked by the backend) | Card hidden for DEVELOPER/CUSTOMER; L; E; F | B |
| H-5 | Responsive | — | Cards `:xl=12 :lg=12`, full width below `lg` | — | B |

### Project (`/project/:projectId`, `/project/add`)

| ID | Action | Gate | Success | Failure / states | Verify |
|---|---|---|---|---|---|
| P-1 | Load | `PROJECT_READ` | `GET /v1/project/{id}`. 项目信息 card: 项目ID, 项目名称, 阿里云OSS地域, 状态, 测试发布版本, 正式版本, `更新时间` tag. Tab title = project name | L; F (40001/40002) | B |
| P-2 | Function cards (`:xl=3 :lg=3 :md=3 :sm=6 :xs=12`) | per card | 上传模板 (`PROJECT_WRITE`, only when `state == 'INIT'`) · 模板文件 (`PROJECT_DEV`) → directory of `rootTemplateId` · 导航栏目 (`PROJECT_DEV`) → navigation of `rootNavigationId` · 文章 → articles · 文章列表 → article lists · 测试发布 (`PROJECT_DEPLOY`) · 重置项目 (`PROJECT_WRITE`) · 删除项目 (`PROJECT_WRITE`) | Cards without the permission are hidden | B |
| P-3 | 测试发布 | `PROJECT_DEPLOY` | `PATCH …/deploy/STAGING`; if `totalErrorCount == 0`, toast `开始部署到测试发布环境！` | `totalErrorCount > 0` → dialog `模板文件错误` with alert `模板文件还有错误未处理，请先处理完一下错误后再尝试部署！` and a table (错误数, 模板文件 link → editor, 错误码 `第{lineNumber}行：{errorCode}`, one per line); 40012 / 40013 toast | B |
| P-4 | 重置项目 | `PROJECT_WRITE` | Confirm `项目的所有模板，文章列表，文章等将会被删除，确认重置项目吗？` / title `重置项目{name}` → `PATCH …/reset` → `{name}已重置！` → reload | Cancel → `已取消`; 40011 toast; card L | B |
| P-5 | 删除项目 | `PROJECT_WRITE` | Confirm `确认删除项目{name}吗？` → `DELETE /v1/project/{id}` → toast `{name}已删除！` → close tab → `/home` | Cancel → `已取消`; card L | B |
| P-6 | 上传模板 dialog `上传模板文件压缩包` | `PROJECT_WRITE` | Drag or pick one `.zip` → 开始上传 → `POST …/upload_zip` (field `zip`) → `上传完成! 等待解析。。。` → dialog closes → project reloads | Alert `只支持zip格式的模板压缩包…`; > 100 MB rejected; failure `文件[{name}]上传失败,文件大小为{size}KB`; 40007 / 40010 toast; 开始上传 L | B |
| P-7 | Navigate between two projects | — | Data reloads on param change; one tab per project | — | B |
| A-1 | `/project/add` load | `PROJECT_WRITE` + `ACCESS_KEY_READ` | `GET /v1/project/regions` and `GET /v1/access_key` fill 阿里云OSS区域 / 阿里云访问秘钥 | Form L | B |
| A-2 | 立即创建 | `PROJECT_WRITE` | `POST /v1/project` `{ identifier, name, region, accessKeyId, defaultLanguageType: "SIMPLIFIED_CHINESE" }` → `/project/{projectId}` (replace) | `请输入项目ID`, `请输入项目名称`, `请选择阿里云OSS区域`, `请选择阿里云访问秘钥`; 40004 / 40006 / 30002 toast | B |
| A-3 | 重置 | — | Form cleared | — | B |
| A-4 | 项目说明 textarea | — | Kept for parity; not sent (the backend `ProjectAddRequest` has no description) | — | S |
| A-5 | Responsive | — | `:xl/:lg={span:12,offset:6}`, `:md/:sm={span:20,offset:2}`, `:xs=24` | — | B |

### Articles (`/project/:projectId/articles`, `/project/article/:articleId`)

| ID | Action | Gate | Success | Failure / states | Verify |
|---|---|---|---|---|---|
| AR-1 | Search | `ARTICLE_READ` | `标题` + 查询 / 重置 → `POST /v1/article/search` `{ projectId, page: ui-1, size: 20, title }`; columns 创建日期, 更新日期, 文章标题 (link), 创建者 / 编辑者 | L; E; F | B |
| AR-2 | Pagination | — | `total, sizes, prev, pager, next, jumper`, 20 per page | — | B |
| AR-3 | 编辑 / title link | — | `/project/article/{id}` | — | B |
| AR-4 | 删除 | `ARTICLE_WRITE` | Confirm `确认删除文章{title}吗？` / `删除` → `DELETE` → `已成功删除{title}！` → refetch | Cancel → `已取消` | B |
| AR-5 | 创建新文章 → `AddArticleDialog` | `ARTICLE_WRITE` | 文章标题 (≤ 50, `请输入文章标题`), 文章描述 (≤ 250), candidate lists (`POST /v1/article_list/search`) with 选择 / 删除, selected list as closable tags; 添加 → `POST /v1/article` → dialog closes → caller refetches | 重置 clears the form; pagination total correct; 添加 L | B |
| AE-1 | Edit load | `ARTICLE_READ` | `GET /v1/article/{id}` fills 标题, 描述, 封面, 内容 (Quill); tab title = article title | L; F (80001) | B |
| AE-2 | 保存 | `ARTICLE_WRITE` | Validate (`请输入标题`, `请输入内容`) → `PUT /v1/article/{id}` → `保存成功！` | 保存 L; F | B |
| AE-3 | 上传封面 | `ARTICLE_WRITE` | `POST …/cover` (field `cover`, jpg/jpeg/png/gif, < 2 MB) → `上传文章封面成功！` → reload | `封面图片只能是 JPG/PNG/GIF 格式！`, `封面图片大小不能超过 2MB！` (Chinese replaces the English VAB copy); 80003 toast | B |

The rich-text editor is `@vueup/vue-quill` with the standard toolbar. Content is the same HTML
string as before.

### Article lists (`/project/:projectId/articleLists`, `/project/articleList/:articleListId`)

| ID | Action | Gate | Success | Failure / states | Verify |
|---|---|---|---|---|---|
| AL-1 | Search | `ARTICLE_READ` | `文章列表名称` + 查询 / 重置 → `POST /v1/article_list/search`; columns 创建日期, 文章列表名称 (link), 文章列表ID, 文章模板 (link → editor if `PROJECT_DEV`, plain text otherwise) | L; E; F | B |
| AL-2 | 添加文章列表 dialog | `ARTICLE_LIST_WRITE` + `PROJECT_DEV` (the template picker reads template directories) | 文章列表名称 (≤ 50), 文章列表ID, 文章内容模板 picked in `TemplatePicker` (HTML/HTM only, else `{name}不是一个HTML或者HTM模板文件！`) → `POST /v1/article_list` → close → refetch | `请输入文章列表名称`, `请输入文章列表ID`, `请选择文章内容页模板`; 70003 / 70005 toast; 添加 L. Button hidden without `PROJECT_DEV` | B |
| AL-3 | 删除 (list page and detail page) | `ARTICLE_LIST_WRITE` | Confirm `文章列表以及改文章列表下所有文章的引用将会被删除，文章本身不会被删除，确认删除文章列表吗？` / `删除{name}({identifier})` → `{name}({identifier})已删除！` (detail page: close tab → article lists) | Cancel → `已取消`; 70010 toast | B |
| AL-4 | Detail load | `ARTICLE_LIST_READ` | `GET /v1/article_list/{id}`: 文章列表的ID (disabled), 文章列表名称, template tag; tab title = list name | L; F (70001) | B |
| AL-5 | 查看模板 / 重新选择 | `PROJECT_DEV` | Editor of the template / picker dialog `选择文章列表内容模板文件` → `已选择{name}` | Hidden without `PROJECT_DEV` | B |
| AL-6 | 保存 | `ARTICLE_LIST_WRITE` | Validate → `PUT /v1/article_list/{id}` `{ name, templateId }` → `保存成功！` | 保存 L | B |
| AL-7 | Items search | `ARTICLE_LIST_READ` | `POST /v1/article_list/{id}/items`; columns 发布日期, 创建日期, 更新日期, 文章标题 (link), 创建者 / 编辑者; 20 per page | L; E | B |
| AL-8 | 创建新文章 | `ARTICLE_WRITE` | `AddArticleDialog` pre-selecting this list → refetch items | as AR-5 | B |
| AL-9 | 添加已有文章 → `AddArticleItemDialog` `添加已有文章到文章列表` | `ARTICLE_LIST_WRITE` | Search (10 per page) → 添加 → `PATCH …/article/{articleId}` → `添加{title}到文章列表成功！` → refetch | 70008 toast; L | B |
| AL-10 | Item 删除 | `ARTICLE_LIST_WRITE` | Confirm `确认从文章列表中删除{title}吗？` → `DELETE …/article/{articleId}` → `从文章列表中删除{title}成功！` | Cancel → `已取消` | B |

### Templates (`/project/template/:templateId/directory`, `…/editor`)

| ID | Action | Gate | Success | Failure / states | Verify |
|---|---|---|---|---|---|
| T-1 | Directory load | `PROJECT_DEV` | `GET /v1/template/{id}/directory`; breadcrumb `{project.name}的项目模板文件` + parents; table 序号, 模板类型, 模板文件名, 更新时间; tab title `模板列表 {path}` | L; E `暂无数据`; F (60001/60002) | B |
| T-2 | Open entry | `PROJECT_DEV` | ROOT/DIRECTORY → directory; HTML/HTM/CSS/JS → editor; other → `GET …/binary` → `window.open(url)` | — | B |
| T-3 | 新建文件 / 新建目录 | `PROJECT_DEV` | Dialog `新建模板文件` (文件名称) / `新建目录` (目录名称) → `POST …/add` `{ name, isDirectory }` → `模板文件{name}创建成功！` / `目录{name}创建成功！` | Name required; 60006 toast; 创建 L | B |
| T-4 | 重命名 | `PROJECT_DEV` | Dialog `重命名` (目录或文件名) → `PATCH …/rename` → `重命名{name}成功！` | 60011 toast | B |
| T-5 | 删除 | `PROJECT_DEV` | Confirm `确认删除{name}吗?` → `DELETE /v1/template/{id}` → `{name}已删除！` | Cancel → `已取消` | B |
| T-6 | 剪切 → 粘贴 | `PROJECT_DEV` | 剪切 → `剪切{name}成功，请在目标目录粘贴！`; 粘贴 (visible only when the clipboard is set) → `PATCH …/move_to/{target}` → `粘贴成功！` | Other project → `不允许粘贴到其他项目！`; 60012 toast | B |
| T-7 | 上传 → `上传模板文件` | `PROJECT_DEV` | One file → `POST /v1/template/{currentId}/upload` (field `template`) → `{name}上传成功！` → refetch | Alert copy kept; > 100 MB rejected; `文件[{name}]上传失败,文件大小为{size}KB`; 60008 toast | B |
| T-8 | 刷新 / 返回 / breadcrumb | — | 刷新 → `已刷新！`; 返回 → parent directory; at root → `已经是最顶层，无法返回！` | — | B |
| T-9 | Editor load | `PROJECT_DEV` | `GET …/content` into `vue-prism-editor` with line numbers; tab title `编辑{name}`; breadcrumb as T-1 | L; 60004 toast | B |
| T-10 | 保存 / Ctrl+S / ⌘S | `PROJECT_DEV` | `PATCH …/content` `{ content }` → `保存成功！` | 保存 L | B |
| T-11 | 保存并测试发布 | `PROJECT_DEV` + `PROJECT_DEPLOY` | Save, then the P-3 deploy flow | as P-3 | B |
| T-12 | 批量替换 | — | Dialog `批量替换字符串` (原字符串, 新字符串, Enter submits) → client-side replace → `批量替换成功！` | Empty source → `原字符串不能为空！` | B |
| T-13 | Editor 删除 | `PROJECT_DEV` | Confirm `确认删除{name}吗?` → `{name}已删除！` → close tab → parent directory | Cancel → `已取消` and the button is not stuck loading | B |

### Navigation (`/project/navigation/:navigationId`)

| ID | Action | Gate | Success | Failure / states | Verify |
|---|---|---|---|---|---|
| N-1 | Load | `PROJECT_DEV` | `GET /v1/navigation/{id}/children`; columns 名称, URL名称 (link → child navigation), 模板类型, 创建时间, 更新时间, 序号; tab title = identifier | L; E `暂无数据`; F (90001) | B |
| N-2 | 上移 / 下移 | `PROJECT_DEV` | `PATCH …/up` / `…/down` → refetch | Row L | B |
| N-3 | 子菜单 | — | Child navigation; data reloads on param change | — | B |

### Cross-cutting

| ID | Check | Verify |
|---|---|---|
| C-1 | Each detail route gets one tab titled from loaded data; closing it works; tabs survive reload (`MultiTagsCache`) | B |
| C-2 | No view imports from `legacy/`, `@vab`, `vuex` or `@element-plus/icons` | S (`grep`) |
| C-3 | `grep -rn 'type="text"\|size="mini"' src/views` returns nothing | S |
| C-4 | Light and dark mode both readable on every screen | B |
| C-5 | Every list/load call shows L and clears it on failure | B |
| C-6 | `pnpm typecheck`, `pnpm lint`, `pnpm build:staging` pass | S |

## 6. PR order

1. **Home**: §5 H-*, `usePagerTag`, `templateClipboard` store, `src/router/modules/project.ts`
   with all routes pointing at stub views where needed.
2. **Project**: P-*, A-*, shared `Deploy` component.
3. **Templates**: T-*, `TemplatePicker`.
4. **Articles and article lists**: AR-*, AE-*, AL-*, both article dialogs; add `@vueup/vue-quill`.
5. **Navigation**: N-*.
6. **Login, register, errors**: L-*, R-*, X-*, C-*.

`vue-prism-editor` (2.0.0-alpha.2) and `prismjs` move over as they are; check them against Vue 3.5
in PR 3.

## 7. Verification

- Static: C-2, C-3, C-6 per PR.
- Browser: log in against the local API with one user per role (OWNER, ADMIN, DEVELOPER,
  CUSTOMER) from the development database. Run every **B** row for OWNER and the gate-specific rows
  (H-3, H-4, P-2, AL-2, AL-5, X-1) for the other roles. Mutating rows run only against the local
  API and development database, never against `beta-api.pagercms.com`.
- Record the result per matrix ID in the PR description. A row is only "passed" with a browser
  observation; compile success does not satisfy a **B** row.
