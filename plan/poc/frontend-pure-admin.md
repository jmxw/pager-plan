# Frontend migration: VAB admin-plus → vue-pure-admin

Investigation result and migration plan for moving `pager-frontend` off the VAB (vue-admin-beautiful
*admin-plus*) template onto [vue-pure-admin](https://github.com/pure-admin/vue-pure-admin).

- **Investigated on:** 2026-10-18, against `pager-frontend` branch `develop` (commit `d53ac31`) and
  `pager-backend` commit `a4e4439` ("Migrate to Spring 3").
- **Verdict:** the migration is **feasible**. It is a re-scaffold plus a port of the application
  layer, not an in-place library swap. The Pager-specific code is small and cleanly separated from
  the VAB shell, and no VAB capability used by the app is missing from pure-admin.
- **Constraint:** Pager is **not released**, so no backward-compatibility obligation exists. The
  migration targets the **fixed `v7.0.0` tag** and the Node / tooling versions selected below;
  legacy pins are not kept for compatibility.

## 1. Current state of `pager-frontend`

### 1.1 Stack

| Aspect | Current value | Evidence |
|---|---|---|
| Build | Vue CLI 4.5, webpack 4, `vue.config.js`, npm | [package.json](/source/pager-frontend/package.json), [vue.config.js](/source/pager-frontend/vue.config.js) |
| Runtime image | `node:16` build stage, Python `http.server` serving `dist/` | [Dockerfile](/source/pager-frontend/Dockerfile) |
| Language | JavaScript only (0 `.ts` files) | `find src -name '*.ts'` |
| Framework | Vue 3.2, Vuex 4, vue-router 4 (hash mode), vue-i18n 9 | [package.json](/source/pager-frontend/package.json) |
| UI kit | Element Plus **1.2.0-beta.6**, `@element-plus/icons` 0.0.11 | [package.json](/source/pager-frontend/package.json) |
| Template layer | `src/vab/` (59 files: layouts, 24 global components, plugins, SCSS themes) | [src/vab/](/source/pager-frontend/src/vab/) |
| Layout in use | `horizontal`, theme `blue-black`, tabs on, theme/notice/search/full-screen off | [theme.config.js](/source/pager-frontend/src/config/theme.config.js) |
| API client | 18 hand-written axios modules over a shared instance | [src/api/](/source/pager-frontend/src/api/), [request.js](/source/pager-frontend/src/utils/request.js) |

> **Discrepancy found:** the repository `README.md` and `CLAUDE.md` describe an OpenAPI-generated
> client regenerated with `make openapi`. Neither the client nor the Makefile target exists on
> `develop`; all API modules are hand-written. The backend does ship `springdoc-openapi` 2.8.6
> ([build.gradle.kts](/source/pager-backend/build.gradle.kts)), so a generated client can be
> introduced as part of this migration (see §4 step 3).

### 1.2 Application surface (what must be ported)

| Area | Files | Lines | Notes |
|---|---|---|---|
| Views (`src/views/`) | 43 `.vue` | ≈ 7,800 | 35 use `defineComponent` + `setup()`, 4 Options API, 4 empty/unrouted |
| Real API modules | 7 | small | `project`, `article`, `articleList`, `template`, `navigation`, `user`, `accessKey`. `userManagement`, `roleManagement`, `systemLog`, `publicKey`, `refreshToken` and `router` call VAB mock URLs with no backend endpoint (see §8) |
| Pager-owned store module | 1 | 40 | [templateClipboard.js](/source/pager-frontend/src/store/modules/templateClipboard.js) |
| Error-code table | 1 | 70 | [errorMessage.config.js](/source/pager-frontend/src/config/errorMessage.config.js); mirrors [/doc/backend_error/](/doc/backend_error/README.md) |
| Routes | 1 | 230 | [router/index.js](/source/pager-frontend/src/router/index.js): 5 constant + 1 root + 9 project-scoped async routes |

Routed screens: login, register, callback, 403, 404, home (projects / access keys / users cards),
project detail, add project, articles, edit article, article lists, edit article list, template
directory, template editor, navigation.

### 1.3 Coupling to VAB measured in `src/views/`

| VAB dependency | Occurrences | Replacement in pure-admin |
|---|---|---|
| `<vab-icon icon="…">` (RemixIcon names via `vab-icons`) | 45 | `IconifyIconOffline` / `IconifyIconOnline` with `ri:` prefix; names map 1:1 |
| `<vab-card>` | 28 | `el-card` |
| `$baseMessage` / `$baseConfirm` / `$baseLoading` / `$baseNotify` on `proxy` | 26 / 6 / 2 / 1 | `message()` from `@/utils/message`, `ElMessageBox`, `ElLoading`, `ElNotification` |
| `<vab-query-form>` + left / right / top panels | 7 + 12 | `el-row` / `el-col` or PureTable toolbar slot |
| `<vab-chart>` (echarts wrapper) | 6 (5 in unrouted demo components) | `useECharts` from `@pureadmin/utils` |
| `<vab-count>` | 4 (unrouted demo) | `ReNormalCountTo` |
| `<vab-upload>`, `<vab-quill>`, `<vab-cropper>`, `<vab-avatar-list>` | 1 each | `el-upload`, `@vueup/vue-quill`, `ReCropper` (cropperjs), plain markup |
| `$base-*` SCSS variables injected by sass `additionalData` | 10 views, 9 variables | SCSS shim with the same names via Vite `css.preprocessorOptions` |
| Vuex `tabs/*` (`delVisitedRoute`, `changeTabsMeta`, `visitedRoutes`) | 8 | `useMultiTagsStoreHook().handleTags(...)` |
| Vuex `user/*` (`token`, `avatar`, `username`, `login`, `setToken`) | 8 | `useUserStoreHook()` + `getToken()` |
| Vuex `templateClipboard/*` | 4 | ported Pinia store |
| `translateTitle` (vue-i18n) | 2 | dropped, or `$t` on the `i18n` variant |

### 1.4 VAB-only code that is deleted, not ported

- **Licence / tamper checks shipped by VAB** in [vab.js](/source/pager-frontend/src/vab/plugins/vab.js),
  [support.js](/source/pager-frontend/src/vab/plugins/support.js) and
  [directive.js](/source/pager-frontend/src/vab/plugins/directive.js): in non-development builds the
  app's global properties are set to `null` when the `vab-icons` dependency or `VUE_APP_SECRET_KEY`
  is absent. `vue.config.js` also requires `vue-plugin-rely`, an undeclared transitive dependency of
  `vab-icons`. pure-admin is MIT-licensed and has no such checks.
- Mock API modules with no backend endpoint: `api/table.js`, `goods.js`, `area.js`, `workflow.js`,
  `remixIcon.js`, `refreshToken.js` (`/refreshToken`, `/expireToken`), `router.js` (`/router/getList`).
- Unrouted dashboard demo components: `views/index/dashboard.vue`, `components/Order.vue`,
  `Target.vue`, `Trend.vue`, `Rank.vue`, `Plan.vue`, `Branch.vue`, `Tabs.vue`, `AccessKey.vue`.
- Unused `src/extra/` components: `VabAnchor`, `VabDialog`, `VabFormTable`, `VabIconSelector`,
  `VabJsonViewer`.
- Social login (`utils/social.js`, `views/callback`), RSA login encryption (`utils/encrypt.js`,
  `loginRSA: false`), the VAB demo i18n dictionary (`i18n/zh.js`, `en.js`), `plopfile.js` and
  `vab-templates-vue3`, PWA service worker registration.

### 1.5 Backend auth contract (unchanged by this migration unless step 2b is taken)

| Endpoint | Response | Source |
|---|---|---|
| `POST /v1/user/login` | `{ identifier, token }` — a JWT valid for 24 h | [UserLoginResponse.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/response/UserLoginResponse.kt), [JwtComponent.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/component/JwtComponent.kt) |
| `GET /v1/user/me` | `{ username, avatar, roles, permissions }` | [UserGetInfoResponse.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/response/UserGetInfoResponse.kt) |
| refresh token | **does not exist** | — |

Requests send `Authorization: Bearer {token}`. Business errors arrive as `errorCode` in the body
and are mapped to messages by `errorMessage.config.js`; HTTP 401 redirects to `/login`, 403 to
`/403`. The frontend's 402 → refresh flow in `request.js` is VAB scaffolding and has never been
backed by the server.

## 2. Target: vue-pure-admin 7.0.0

The full-edition baseline below was rechecked against the fixed `v7.0.0` tag on 2026-11-10.
Dependency entries are the tag's declared versions/ranges, not the moving `main` branch or a
claim about newly resolved packages. The thin-edition comparison remains the 2026-10-18 snapshot:

| Edition | Version | Node | pnpm | Notes |
|---|---|---|---|---|
| `vue-pure-admin` **`v7.0.0` tag** (full) | **7.0.0** | ^20.19.0 or ≥ 22.13.0 | ≥ 9 | Vite ^8.0.3 (Rolldown + Oxc), TypeScript ^6.0.2, vue-router ^5.0.4, Pinia ^3.0.4, Element Plus ^2.13.6, Tailwind ^4.2.2, vue-i18n ^11.3.0, axios 1.14.0 |
| `pure-admin-thin` `main` / `i18n` | 6.2.0 (2025-10-30) | ^20.19 or ≥ 22.13 | ≥ 9 | Lags the full edition; vue-router 4.6, Pinia 3, Vite 7, TS 5.9 |

**Decision: scaffold from `vue-pure-admin` 7.0.0 (full edition) and delete the demo pages.**
The thin editions have not received the 7.0 changes, and starting from 7.0.0 avoids a second
upgrade immediately after the port. A JavaScript edition is not offered; the new scaffolding is
TypeScript.

Implications accepted as work items, not as reasons to pick an older base:

- Node 26 (Active LTS) and pnpm 11 are project tooling choices for the Dockerfile, Jenkins agent and
  developer setup, not the upstream tag's minimum requirements. Step 1 must record exact tooling
  versions and retain the scaffold lockfile for reproducible installation.
- vue-router 5: navigation guards `return` a location instead of calling `next()`.
- Vite 8: `require.context` → `import.meta.glob`, `process.env.VUE_APP_*` → `import.meta.env.VITE_*`,
  `public/index.html` → root `index.html`, svg-sprite-loader → Iconify.
- Element Plus 2.13 (from 1.2 beta): 25 `type="text"` buttons → `link`, 2 `size="mini"` → `small`,
  5 files importing `@element-plus/icons` → `@element-plus/icons-vue`, locale imports from
  `element-plus/es/locale/lang/*`.

## 3. Mapping tables

### 3.1 Route meta

| VAB `meta` field | pure-admin `meta` field |
|---|---|
| `title` | `title` |
| `icon: 'home-2-line'` | `icon: 'ri:home-2-line'` |
| `hidden: true` | `showLink: false` |
| `noKeepAlive: true` | `keepAlive: false` (default is `false`) |
| `noClosable: true` | `fixedTag: true` |
| `breadcrumbHidden`, `noColumn`, `dynamicNewTab` | dropped (layout-specific to VAB) |
| `guard: { role, permission, mode }` | `roles: [...]` for pages, `auths: [...]` for buttons |
| `activeMenu` | `activePath` |

Route definitions move from one `router/index.js` into `src/router/modules/*.ts`, one module per
area (`home.ts`, `project.ts`), collected by pure-admin's `import.meta.glob`. The error pages,
login and register go to `modules/remaining.ts`. Hash mode is replaced by history mode
(`VITE_ROUTER_HISTORY=h5`), which is possible because nothing is deployed yet.

### 3.2 Store

| Vuex module | Fate |
|---|---|
| `user` | replaced by pure-admin `useUserStore` (`username`, `avatar`, `roles`, `permissions`) |
| `tabs` | replaced by `useMultiTagsStore` |
| `routes`, `acl` | replaced by `usePermissionStore` + `meta.roles` / `hasPerms` |
| `settings`, `errorLog` | replaced by `useAppStore` / `useSettingStore`; error-log drawer dropped |
| `templateClipboard` | **ported** as `src/store/modules/templateClipboard.ts` (`defineStore('pager-template-clipboard', …)`) |

### 3.3 Permissions

VAB `v-permissions` + `hasPermission({ role, permission, mode })` become pure-admin `v-perms` /
`hasPerms` on the `permissions` array from `GET /v1/user/me`, and `meta.roles` on routes using the
`UserRole` values (`OWNER` > `ADMIN` > `DEVELOPER` > `CUSTOMER`). Permission values are the
`UserPermission` constants documented under [/doc/permission/](/doc/permission/README.md).

### 3.4 HTTP layer

pure-admin's `PureHttp` (`src/utils/http/index.ts`) expects `DataInfo { accessToken, expires,
refreshToken, … }` stored in the `authorized-token` cookie and performs a client-side expiry check
before each request. Two ways to reconcile with the backend contract in §1.5:

| Option | Frontend | Backend | Recommendation |
|---|---|---|---|
| **2a. Client-side expiry, no refresh** | on login set `expires = now + 24 h`, `refreshToken = ''`; delete the refresh branch | none | smallest change |
| **2b. Real refresh endpoint** | adapt the login/refresh API wrappers, user store, `utils/auth.ts` and `PureHttp` as specified below | add `POST /v1/user/refresh` returning `{ token, expires, refreshToken }` and extend `UserLoginResponse` with `expires` / `refreshToken` | **chosen** — retain the refresh-based flow with an explicit Pager adapter; upstream HTTP code cannot be used unchanged |

For option 2b, step 2 must implement these adapter requirements against the
[`v7.0.0` HTTP code](https://github.com/pure-admin/vue-pure-admin/blob/v7.0.0/src/utils/http/index.ts)
and [`auth helpers`](https://github.com/pure-admin/vue-pure-admin/blob/v7.0.0/src/utils/auth.ts):

- Preserve the Pager `{ code, timestamp, data }` envelope; normalize `data.token` to
  `data.accessToken` in both login and refresh wrappers before the store, token persistence, or
  HTTP retry queue consumes it. Fetch `/v1/user/me` to populate user information and permissions.
- Define `expires` as an absolute Unix timestamp in milliseconds in the separate BE plan and
  type/consume it consistently in `DataInfo`, `setToken()` and the request expiry check.
- Replace the demo refresh path with `/v1/user/refresh`; explicitly bypass expiry/refresh
  interception for this path and `/v1/user/login`, so a refresh request cannot wait for itself.
- Concurrent expired requests share one refresh; success persists the normalized token and
  resumes waiting requests. Refresh rejection must reject every waiting request, clear auth
  state and return to login rather than leave promises pending. Verify both paths in step 2.

The separate BE plan must settle refresh request validation, token lifetime, storage/rotation,
revocation and endpoint security before step 2 implementation; those are not existing capabilities.

Either way the response interceptor is extended with the behaviour of the current `request.js`:
HTTP 401 → `removeToken()` + `/login`, 403 → `/error/403`, body `errorCode` → message via the
ported error table, which must stay in sync with [/doc/backend_error/](/doc/backend_error/README.md).

## 4. Migration steps

```mermaid
flowchart LR
    S1[1. Scaffold<br/>pure-admin 7.0.0] --> S2[2. Auth + HTTP<br/>+ error table]
    S2 --> S3[3. OpenAPI client<br/>make openapi]
    S3 --> S4[4. Port views<br/>feature by feature]
    S4 --> S5[5. CI / Docker<br/>Node 26 + pnpm]
    S5 --> S6[6. Cut over<br/>archive VAB code]
```

| Step | Scope | Deliverable |
|---|---|---|
| 1. Scaffold | New `pager-front` tree from `vue-pure-admin` 7.0.0: remove demo views, mock server and CDN mode; set `platform-config.json` (title `Pager Cms`, layout `horizontal`, `MultiTagsCache`, dark mode on); add `.env.development` / `.env.staging` / `.env.production` with `VITE_API_BASE` from the current `VUE_APP_BASE_API` values; `$base-*` SCSS shim | app boots to the pure-admin login page against `beta-api.pagercms.com` |
| 2. Auth + HTTP | `api/user.ts`, `utils/auth.ts` adapted to §3.4 option 2b; backend `POST /v1/user/refresh` + DTO changes (own BE plan); error-code table ported to `utils/errorMessage.ts`; `v-perms` wired to `permissions`; role constants for `meta.roles` | login, `/me`, logout, 401/403 handling, token refresh verified |
| 3. OpenAPI client | `make openapi` target running `openapi-typescript` + `openapi-fetch` (or `@hey-api/openapi-ts`) against `http://localhost:8080/v3/api-docs`; generated client under `src/api/generated/`; hand-written modules replaced by thin wrappers | the README / CLAUDE.md claim becomes true |
| 4. Port views | One PR per feature in this order: home cards → project (detail, add, deploy, upload zip) → templates (directory, editor) → articles (lists, items, dialogs) → navigation → login / register / error pages. Each view rewritten as `<script setup lang="ts">`, with the replacements in §1.3 | feature parity screen by screen against a source-derived acceptance matrix established in the step 4 plan before porting; see the prerequisite below |
| 5. CI / Docker | `Dockerfile`: `node:26` build stage with `corepack enable && pnpm install --frozen-lockfile && pnpm build`; serve `dist/` from nginx instead of `python -m http.server`; Jenkinsfile and `Makefile` updated for the new image | staging image published from the new tree |
| 6. Cut over | `master` carries the new tree; VAB tree kept under the `legacy/vab` tag only | old scaffold removed |

**Step 4 prerequisite:** the [spec index](/doc/spec/README.md) currently contains only an
introduction and is not an acceptance checklist. Before porting, the step 4 plan must inventory
reachable screens and dialogs from [routes](/source/pager-frontend/src/router/index.js),
[views](/source/pager-frontend/src/views/) and their API calls at the baseline commit. Its acceptance
matrix must identify each route/action, applicable roles/permissions, expected success and failure
behaviour, loading/empty/error states, responsive behaviour and verification method. Explicitly mark
unrouted demos for deletion and intended behaviour changes; the matrix is the parity checklist,
with authenticated browser checks recorded separately from source inspection and compilation.

Each step is implemented as a numbered plan next to this umbrella in `plan/poc/`, using the
umbrella + `-stepN` pattern. Backend changes in step 2 are a separate `-be` plan with the DTO and
endpoint definitions. See §7 for the plans and their status.

## 5. Effort and risks

| Item | Estimate / note |
|---|---|
| Scaffold, auth, HTTP, OpenAPI (steps 1–3) | ≈ 1 engineer-week |
| View port (step 4, 43 files) | ≈ 1–2 engineer-weeks; heaviest are `template/directory.vue` (469 lines), `article/articleList.vue` (422), `template/editor.vue` (293, `vue-prism-editor` kept as is) |
| CI / Docker / cut-over (steps 5–6) | ≈ 2 days |
| **Risk: `vue-pure-admin` 7.x moves fast** | pin the exact 7.0.0 tag when scaffolding; later upstream changes are not auto-merged |
| **Risk: Element Plus beta → 2.13 behaviour drift** | mostly mechanical (§2); `el-table` / `el-pagination` props verified per screen during step 4 |
| **Risk: vue-router 5 guard semantics** | only pure-admin's own guard is affected; Pager adds no custom guards |
| **Risk: i18n** | the current UI is effectively Chinese-only (2 `translateTitle` calls). The full 7.0.0 edition keeps vue-i18n available, so bilingual copy can be added later without re-scaffolding |

## 6. Sources

- [pager-frontend](/source/pager-frontend/) `develop` @ `d53ac31`, [pager-backend](/source/pager-backend/) @ `a4e4439`
- [vue-pure-admin `package.json` (`v7.0.0`)](https://github.com/pure-admin/vue-pure-admin/blob/v7.0.0/package.json) and [release v7.0.0](https://github.com/pure-admin/vue-pure-admin/releases/tag/v7.0.0)
- [pure-admin-thin `package.json` (main)](https://github.com/pure-admin/pure-admin-thin/blob/main/package.json), branches `main` and `i18n`
- vue-pure-admin `v7.0.0`: [`src/utils/http/index.ts`](https://github.com/pure-admin/vue-pure-admin/blob/v7.0.0/src/utils/http/index.ts), [`src/utils/auth.ts`](https://github.com/pure-admin/vue-pure-admin/blob/v7.0.0/src/utils/auth.ts), [`src/store/modules/user.ts`](https://github.com/pure-admin/vue-pure-admin/blob/v7.0.0/src/store/modules/user.ts), [`src/router/index.ts`](https://github.com/pure-admin/vue-pure-admin/blob/v7.0.0/src/router/index.ts) (auth / routing baseline for §3)

## 7. Step plans

All frontend work happens on `pager-frontend` branch **`master`**. Step 1 creates it from
`origin/master`, merges `develop` and tags the VAB baseline `legacy/vab`. Backend work stays on
`pager-backend` `develop`.

| Step | Plan | Repository | Status |
|---|---|---|---|
| 1. Scaffold | [frontend-pure-admin-step1.md](frontend-pure-admin-step1.md) | `pager-frontend` | implemented locally; types/lint/build and login render verified; branch kept at `develop` |
| 2. Auth + HTTP (FE) | [frontend-pure-admin-step2.md](frontend-pure-admin-step2.md) | `pager-frontend` | implemented; static checks pass; authenticated browser scenarios pending |
| 2. Refresh tokens (BE) | [frontend-pure-admin-step2-be.md](frontend-pure-admin-step2-be.md) | `pager-backend` | implemented; compile/tests and local MySQL concurrent refresh, replay, expiry, disabled-user and logout checks pass |
| 3. OpenAPI types | [frontend-pure-admin-step3.md](frontend-pure-admin-step3.md) | `pager-frontend` | implemented; regenerated from local MySQL CMS; repeated generation is stable; typed wrappers compile |
| 4. Port views | [frontend-pure-admin-step4.md](frontend-pure-admin-step4.md) | `pager-frontend` | in progress; MySQL fixtures and browser editing verified for project/template/article/list; CUSTOMER gating checked; full B-row parity acceptance pending |
| 5. CI / Docker | [frontend-pure-admin-step5.md](frontend-pure-admin-step5.md) | `pager-frontend` | implemented locally; image build, nginx port 8010, deep-link fallback and cache headers verified |
| 6. Cut over | [frontend-pure-admin-step6.md](frontend-pure-admin-step6.md) | both + plan repo | not started; gated on full step-4 browser acceptance; `legacy/` retained |

## 8. Corrections found while writing the step plans

The step plans supersede this investigation where they disagree:

| Investigation said | Source shows | Handled in |
|---|---|---|
| 13 real API modules, including `userManagement`, `roleManagement`, `systemLog`, `publicKey` | Only 7 call `/v1/*`; the rest are VAB mocks | step 3 (§4), step 4 (§1) |
| Port "settings (users, roles, logs, personal centre)" | `views/setting/*` has no route and calls mock endpoints | step 4: deleted, not ported |
| Register is a screen to port | It posts a phone/SMS demo form to `/v1/user/register`, which does not exist; the backend has `POST /v1/organization/register` | step 4: rebuilt against the real endpoint |
| `GET /v1/user/me` gives every user roles/permissions | It is `@Permitted(USER_READ)`; DEVELOPER and CUSTOMER get error 20002 | step 2 BE: annotation removed |
| Pager's success envelope fits pure-admin | Pager returns `code: 200`; pure-admin checks `code === 0` | step 2 |
| HTTP 403 for missing permissions | A missing permission is HTTP 400 + `errorCode` 20002 | step 2 (§1) |
| `v-auth` for permissions | `v-auth` reads `route.meta.auths`; `v-perms` / `hasPerms` read user permissions | §3.3 corrected; step 2 |
| pure-admin routes are static | Upstream `initRouter()` fetches `/get-async-routes` from the mock | step 1 (§3.2) |
| API docs at `/v3/api-docs` | Served at `/swagger/v3/api-docs` | step 3 |
| Node 22 | Node 26 is the current LTS and the local toolchain (v26.3.0) | §2, §4, steps 1 and 5 |
| `develop` is the cut-over target | Work happens on `master`; Jenkins builds production images for `master`, so CI changes in step 5 | steps 1, 5, 6 |
