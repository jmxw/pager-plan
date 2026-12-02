# Frontend migration step 1: scaffold vue-pure-admin 7.0.0

Step 1 of the [VAB → vue-pure-admin migration](frontend-pure-admin.md). It replaces the VAB tree
in `pager-frontend` with a pruned vue-pure-admin `v7.0.0` scaffold that boots to its login page.
No Pager screen is ported here. Auth comes in [step 2](frontend-pure-admin-step2.md) and views in
[step 4](frontend-pure-admin-step4.md).

- **Repository / branch:** `pager-frontend` (`jmxw/pager-front`), branch **`master`**.
- **Baseline:** VAB tree at `develop` @ `d53ac31`; upstream `vue-pure-admin` tag `v7.0.0`
  (commit `b8177a2`, "release: update `7.0.0`").
- **Out of scope:** auth, HTTP adapter and error table (step 2), OpenAPI types (step 3), Pager
  views (step 4), Docker/Jenkins (step 5).

## 1. Branch preparation

`master` exists only as `origin/master` (`ff58881`). It is 19 commits behind `develop` and holds
one merge commit that `develop` lacks. Preserve the VAB history and give the cut-over a fixed
anchor before replacing any file:

```bash
cd source/pager-frontend
git tag legacy/vab d53ac31                 # VAB baseline used by every source link in the plans
git switch -c master --track origin/master
git merge --no-ff develop -m "Merge develop (VAB baseline d53ac31) into master"
```

From this point on, every migration step commits on `master`.

> **CI warning:** the current [Jenkinsfile](/source/pager-frontend/Jenkinsfile) runs
> `make ci-build-production` for `BRANCH == 'master'`, which pushes a `pager-front:master` image to
> the Aliyun registry. Do not run the `master` Jenkins job until step 5 replaces the Dockerfile.
> The old `node:16` + `npm install` image cannot build this tree.

## 2. Replace the tree

1. Shallow-clone the tag into a scratch directory outside the repository:
   `git clone --depth 1 --branch v7.0.0 https://github.com/pure-admin/vue-pure-admin.git /tmp/pure-admin-v7`.
2. In `pager-frontend`, `git rm -r` every tracked VAB file **except** the files in the table below.
3. Copy the scaffold over the tree, excluding its `.git/`, `CHANGELOG*.md`, `README*.md`,
   `Dockerfile` and `.github/`.

| Kept from the VAB tree | Why |
|---|---|
| `Jenkinsfile`, `Makefile`, `Dockerfile`, `docker-entrypoint.sh` | Replaced in step 5, not here |
| `.gitignore` | Merge the upstream entries into it and keep the `/plan` entry (the plan-repo symlink) |
| `src/config/errorMessage.config.js` | Moved to `src/utils/errorMessage.ts` in step 2. Keep it until then as the source of the table |
| `src/views/`, `src/api/`, `src/store/modules/templateClipboard.js` | Move to `legacy/` at the repo root as **read-only porting references** for steps 2–4. Exclude `legacy/` from `tsconfig.json`, ESLint, Prettier and Stylelint. Step 6 deletes it |

Delete `deploy.sh` (it pushes VAB's demo site to `gitee.com/chu1204505056`), `plopfile.js`,
`vab.config.js`, `webstorm.config.js`, `babel.config.js`, `jsconfig.json`, `package-lock.json` and
`public/` (VAB's `index.html` template).

Keep the upstream `LICENSE` file. The MIT licence requires the pure-admin copyright notice to stay
with the code.

## 3. Prune the demo

### 3.1 Views and routes

| Path (upstream) | Action |
|---|---|
| `src/views/` | Keep `login/`, `error/` (`403.vue`, `404.vue`, `500.vue`). Delete every other folder (`able`, `about`, `account-settings`, `chatai`, `codemirror`, `components`, `editor`, `empty`, `flow-chart`, `ganttastic`, `guide`, `list`, `markdown`, `menuoverflow`, `monitor`, `nested`, `permission`, `result`, `schema-form`, `system`, `table`, `tabs`, `vue-flow`, `welcome`) |
| `src/views/home/index.vue` | **New** placeholder: an `el-card` reading `Pager Cms`. Step 4 replaces it with the home cards |
| `src/views/login/components/` | Delete `LoginPhone.vue`, `LoginQrCode.vue`, `LoginRegist.vue`, `LoginUpdate.vue`. In `login/index.vue`, drop the image captcha (`ReImageVerify`), the phone/QR/register/forgot-password switches and the third-party login icons. Leave a single username + password form |
| `src/router/modules/` | Keep `remaining.ts` and `error.ts`; rewrite `home.ts` (below). Delete every other module |
| `error.ts` | Set `showLink: false` on the `/error` parent so the upstream 异常页面 (error pages) demo menu disappears; `/error/403`, `/error/404`, `/error/500` stay routable |
| `remaining.ts` | Remove the `/account-settings` and `/empty` routes |
| `src/layout/` | Remove the 账户设置 (account settings) dropdown item and its `toAccountSettings` handler from `components/lay-navbar/index.vue`, `components/lay-sidebar/NavHorizontal.vue` (the layout Pager uses), `components/lay-sidebar/NavMix.vue` and `hooks/useNav.ts`. Keep 退出系统 (log out) |

`home.ts` after the rewrite:

```ts
import { home } from "@/router/enums";
const Layout = () => import("@/layout/index.vue");

export default {
  path: "/",
  name: "Home",
  component: Layout,
  redirect: "/home",
  meta: { icon: "ri:home-2-line", title: "首页", rank: home },
  children: [
    {
      path: "/home",
      name: "HomeIndex",
      component: () => import("@/views/home/index.vue"),
      meta: { title: "首页", fixedTag: true }
    }
  ]
} satisfies RouteConfigsTable;
```

### 3.2 Backend-provided routes

Upstream `initRouter()` in `src/router/utils.ts` calls `getAsyncRoutes()` (`GET /get-async-routes`,
served only by the mock). Pager defines every route statically and filters it with `meta.roles`.
Replace both branches of `initRouter()` with a local resolution and delete `src/api/routes.ts`:

```ts
function initRouter() {
  // Pager has no backend-provided routes; all routes are static modules filtered by meta.roles.
  return new Promise(resolve => {
    handleAsyncRoutes([]);
    resolve(router);
  });
}
```

Delete the now-unused `CachingAsyncRoutes` key from `platform-config.json`.

### 3.3 Mock server, CDN and demo APIs

- Delete `mock/`, `src/api/list.ts`, `src/api/mock.ts` and `src/api/system.ts`. Keep `src/api/user.ts`
  until step 2 rewrites it.
- `build/plugins.ts`: remove `vitePluginFakeServer` and the `VITE_CDN` branch. Change the
  signature to `getPluginsList(VITE_COMPRESSION)`.
- Delete `build/cdn.ts`. Remove `VITE_CDN` from `build/utils.ts` (`wrapperEnv`),
  `types/global.d.ts` (`ViteEnv`) and `vite.config.ts`.
- `src/components/`: delete every `Re*` component that no remaining file imports. `ReIcon`,
  `ReAuth`, `RePerms`, `ReDialog` and `ReCol` stay; step 4 uses them.

### 3.4 Dependencies

After the deletions, remove every `dependencies` / `devDependencies` entry with no remaining
importer under `src/`, `build/`, `types/` or the root config files. Check each candidate with
`grep -rn "<package>" src build types *.ts *.js` before running `pnpm remove`. Expected removals
include `@amap/amap-jsapi-loader`, `@howdyjs/mouse-menu`, `@infectoone/vue-ganttastic`,
`@logicflow/*`, `@vue-flow/*`, `@wangeditor/*`, `china-area-data`, `codemirror*`, `deep-chat`,
`el-table-infinite-scroll`, `intro.js`, `jsbarcode`, `mint-filter`, `mqtt`, `plus-pro-components`,
`qrcode`, `swiper`, `v-contextmenu`, `vditor`, `vue-json-pretty`, `vue-pdf-embed`,
`vue-virtual-scroller`, `vue-waterfall-plugin-next`, `vue3-danmaku`, `vue3-puzzle-vcode`,
`vxe-table`, `wavesurfer.js`, `xgplayer`, `xlsx`, `@faker-js/faker`, `dagre`,
`vite-plugin-fake-server`, `vite-plugin-cdn-import`, and their `@types/*` packages. Keep any
package that the layout still imports (for example `pinyin-pro` for menu search and `sortablejs`
if the tag bar still uses it); the typecheck and build in §6 are the final arbiter.

Remove the `commitlint` setup (`commitlint.config.js`, `.husky/commit-msg`, the `@commitlint/*`
devDependencies). Pager commit messages do not follow Conventional Commits. Keep the
`pre-commit` lint-staged hook.

## 4. Configuration

### 4.1 `public/platform-config.json`

| Key | Value | Note |
|---|---|---|
| `Title` | `"Pager Cms"` | Current VAB `title` |
| `Layout` | `"horizontal"` | Current VAB `layout` |
| `MultiTagsCache` | `true` | Tabs survive reload, as in VAB |
| `DarkMode` / `ThemeMode` | `true` / `"dark"` | Umbrella decision. The user can still switch at runtime |
| `Locale` | `"zh"` | |
| `HideFooter` | `true` | |
| `MapConfigure`, `CachingAsyncRoutes` | removed | No map; no backend routes (§3.2) |

Leave the remaining keys at their upstream values.

### 4.2 Environment files

All `.env*` files are rewritten. `VUE_APP_SECRET_KEY` and `VUE_GITHUB_USER_NAME` are VAB licence
keys and are **not** carried over.

| File | Content |
|---|---|
| `.env` | `VITE_PORT = 9000` (current `devPort`), `VITE_HIDE_HOME = false` |
| `.env.development` | `VITE_PUBLIC_PATH = /`, `VITE_ROUTER_HISTORY = "h5"`, `VITE_API_BASE = "https://beta-api.pagercms.com"` |
| `.env.staging` | `VITE_PUBLIC_PATH = /`, `VITE_ROUTER_HISTORY = "h5"`, `VITE_COMPRESSION = "none"`, `VITE_API_BASE = "https://beta-api.pagercms.com"` |
| `.env.production` | `VITE_PUBLIC_PATH = /`, `VITE_ROUTER_HISTORY = "h5"`, `VITE_COMPRESSION = "none"`, `VITE_API_BASE = "https://api.pagercms.com"` |

Add `VITE_API_BASE: string` to `ViteEnv` in `types/global.d.ts` and the default `""` in
`wrapperEnv`. To work against a local API, developers create an untracked
`.env.development.local` with `VITE_API_BASE = "http://localhost:8080"`; `*.local` is already
git-ignored upstream.

In `src/utils/http/index.ts`, set the base URL in `defaultConfig`:

```ts
const defaultConfig: AxiosRequestConfig = {
  baseURL: import.meta.env.VITE_API_BASE,
  timeout: 10000,
  // ...upstream headers and paramsSerializer unchanged
};
```

The CMS API already allows any origin (`allowedOriginPatterns = ["*"]` in
[WebCorsConfiguration.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/configuration/WebCorsConfiguration.kt)),
so no dev-server proxy is configured.

### 4.3 `$base-*` SCSS shim

Ten VAB views use nine `$base-*` variables that VAB injected through sass `additionalData`. Add
`src/style/pager-legacy.scss` and inject it for every SFC. Each value maps to an Element Plus CSS
variable so the ported views follow dark mode:

```scss
// Compatibility shim for styles ported from the VAB template. Remove a variable once no view uses it.
$base-border-color: var(--el-border-color);
$base-border-radius: var(--el-border-radius-small);
$base-color-background: var(--el-bg-color-page);
$base-font-size-default: var(--el-font-size-base);
$base-font-size-small: var(--el-font-size-small);
$base-input-height: var(--el-component-size);
$base-margin: 20px;
$base-padding: 20px;
$base-z-index: 1999;
```

```ts
// vite.config.ts
css: {
  preprocessorOptions: {
    scss: { additionalData: `@use "@/style/pager-legacy.scss" as *;\n` }
  }
},
```

### 4.4 Toolchain

| Item | Value |
|---|---|
| Node | **26** (Active LTS), recorded in `.node-version` |
| pnpm | `"packageManager": "pnpm@11.18.0"` in `package.json`; Corepack provisions it |
| `engines` | keep upstream (`node ^20.19.0 \|\| >=22.13.0`, `pnpm >=9`) |
| Lockfile | `pnpm-lock.yaml` regenerated by `pnpm install` after §3.4 and **committed** |
| `package.json` `name` / `version` | `pager-front` / `0.1.0` |
| Scripts | keep upstream `dev`, `build`, `build:staging`, `typecheck`, `lint*`. Add `"serve": "pnpm dev"` (already upstream) and `"build:production": "pnpm build"` so step 5 can call `build:$ENV` |

## 5. Repository documents

- **`README.md`**: short Pager README covering stack, `corepack enable`, `pnpm install`,
  `pnpm dev` (port 9000), `.env.development.local`, the build commands and the upstream tag/commit
  it was scaffolded from.
- **`CLAUDE.md`** (currently untracked in the working tree; rewrite it, do not discard it):
  describe the pure-admin layout (`src/router/modules/*.ts`, Pinia stores in `src/store/modules`,
  `src/utils/http`, `src/api/*.ts`), pnpm commands, and the `legacy/` read-only folder.

## 6. Verification

Run from `pager-frontend` on `master`:

| Check | Command | Pass criterion |
|---|---|---|
| Install | `corepack enable && pnpm install --frozen-lockfile` | succeeds after the lockfile is committed |
| Types | `pnpm typecheck` | no errors |
| Lint | `pnpm lint:eslint` | 0 warnings (`--max-warnings 0`) |
| Build | `pnpm build:staging` | `dist/` produced; output is a local check only |
| Dev server | `pnpm dev` | `http://localhost:9000/` redirects to `/login` and the username/password form renders with no console errors |
| Pruning | `grep -rn "mock\|fake-server\|VITE_CDN\|get-async-routes" src build types vite.config.ts` | no hits |

Submitting the login form is expected to fail in step 1, because `/login` no longer exists. Step 2
wires it to `/v1/user/login`.
