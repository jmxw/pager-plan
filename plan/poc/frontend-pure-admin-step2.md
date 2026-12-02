# Frontend migration step 2: auth, HTTP adapter and error table

Frontend half of step 2 of the [VAB → vue-pure-admin migration](frontend-pure-admin.md). It
adapts pure-admin's auth and HTTP layer to the Pager API, including the refresh-token flow from
[frontend-pure-admin-step2-be.md](frontend-pure-admin-step2-be.md). It also ports the error-code
table and wires role/permission checks.

- **Repository / branch:** `pager-frontend`, branch `master`, on top of
  [step 1](frontend-pure-admin-step1.md).
- **Prerequisite:** the backend plan is implemented and running locally. `make openapi` does not
  exist yet ([step 3](frontend-pure-admin-step3.md) adds it), so the types below are hand-written
  against the backend DTOs and step 3 replaces them.

## 1. Contract recap

| Endpoint | Body | `data` on success |
|---|---|---|
| `POST /v1/user/login` | `{ userIdentifier, password }` | `{ identifier, token, expires, refreshToken }` |
| `POST /v1/user/refresh` | `{ refreshToken }` | `{ token, expires, refreshToken }` |
| `GET /v1/user/me` | — | `{ username, avatar, roles: UserRole[], permissions: UserPermission[] }` |
| `GET /v1/user/logout` | — | `{}` |

- **Success envelope:** `{ code: 200, timestamp, data }` (HTTP 200), set by
  [PagerResponseBodyAdvice.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/configuration/PagerResponseBodyAdvice.kt).
  Upstream pure-admin tests `code === 0`; Pager tests `code === 200`.
- **Business error:** HTTP 400 (500 for `-9999`) with `{ code, errorCode, errorMsg, timestamp }`
  ([CmsExceptionHandler.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/exception/CmsExceptionHandler.kt)).
  A missing permission is **error 20002 on HTTP 400**, not HTTP 403.
- **Missing/invalid access token:** HTTP 401 with an empty body. HTTP 403 only comes from Spring
  Security `denyAll` rules (for example `/swagger/**` in production).
- `expires` is an absolute epoch timestamp in **milliseconds**.

## 2. Files

### 2.1 `src/api/user.ts` (rewrite)

```ts
import { http } from "@/utils/http";

/** Success envelope added by PagerResponseBodyAdvice. */
export type PagerResponse<T> = { code: number; timestamp: number; data: T };

export type UserRole = "OWNER" | "ADMIN" | "DEVELOPER" | "CUSTOMER";

/** Token triple in the shape pure-admin's auth helpers consume. */
export type TokenData = { accessToken: string; expires: number; refreshToken: string };

export type UserInfo = {
  username: string;
  avatar: string;
  roles: UserRole[];
  permissions: string[];
};

type RawToken = { token: string; expires: number; refreshToken: string };

/** Normalize Pager's `token` to pure-admin's `accessToken` before anything else sees it. */
const toTokenData = ({ token, expires, refreshToken }: RawToken): TokenData => ({
  accessToken: token,
  expires,
  refreshToken
});

export const login = (data: { userIdentifier: string; password: string }) =>
  http
    .request<PagerResponse<RawToken & { identifier: string }>>("post", "/v1/user/login", { data })
    .then(res => toTokenData(res.data));

export const refreshToken = (data: { refreshToken: string }) =>
  http
    .request<PagerResponse<RawToken>>("post", "/v1/user/refresh", { data })
    .then(res => toTokenData(res.data));

export const getMe = () =>
  http.request<PagerResponse<UserInfo>>("get", "/v1/user/me").then(res => res.data);

export const logout = () => http.request<PagerResponse<object>>("get", "/v1/user/logout");
```

Every API wrapper returns the unwrapped `data`. A non-2xx response rejects in the HTTP layer
(§2.4), so wrappers do not inspect `code`.

### 2.2 `src/utils/auth.ts`

Changes against upstream `v7.0.0`:

- `DataInfo<T>` keeps its shape. `getToken()` returns `DataInfo<number>`.
- `setToken(data: TokenData & Partial<UserInfo>)`: use `expires = data.expires` directly (it
  is already epoch ms). Delete the `new Date(data.expires).getTime()` conversion and type the
  parameter as `DataInfo<number>`. Keep the `authorized-token` cookie (`accessToken`, `expires`,
  `refreshToken`) and the `user-info` localStorage entry.
- Cookie lifetime: upstream expires the cookie with the **access** token. Then `getToken()`
  falls back to `user-info`, which still holds `refreshToken` and `expires`, so the expired branch
  refreshes. Keep that behaviour. Nothing else reads the cookie.
- New `setUserInfo(info: UserInfo)`: writes `username`, `avatar`, `roles`, `permissions` to the
  user store and merges them into `user-info`. `nickname` is always `""`; the backend has none.
- Keep `removeToken()`, `formatToken()` and `hasPerms()` as upstream.

### 2.3 `src/store/modules/user.ts`

```ts
/** Log in: store the token, then load roles/permissions from /v1/user/me. */
async loginByUsername(form: { userIdentifier: string; password: string }) {
  const token = await login(form);
  setToken(token);
  setUserInfo(await getMe());
},

/** Called by the HTTP layer only. Persists the rotated pair. */
async handRefreshToken(data: { refreshToken: string }) {
  const token = await refreshToken(data);
  setToken(token);
  return token;
},

/** Server-side logout revokes refresh tokens; local logout runs even if the call fails. */
async logOutWithServer() {
  await logout().catch(() => undefined);
  this.logOut();
}
```

Remove the upstream `verifyCode` and `currentPage` state. Their login sub-pages were deleted in
step 1. The navbar's 退出系统 (log out) action calls `logOutWithServer()`. `logOut()` (local only)
stays for the HTTP layer.

### 2.4 `src/utils/http/index.ts`

**Request interceptor:**

- Bypass list (no token, no expiry check): `["/v1/user/login", "/v1/user/refresh",
  "/v1/organization/register"]`, matched with `config.url.endsWith(path)`. Neither the refresh
  call nor login can then queue behind a refresh.
- Expiry check: `data.expires - Date.now() <= 30_000`. A 30-second margin covers clock skew
  and in-flight time.
- One shared refresh: replace the upstream `isRefreshing` flag and `requests` callback array with a
  single promise. The upstream failure branch clears `requests` without settling them, which
  leaves every queued request pending forever.

```ts
/** The refresh in progress, shared by every request that finds the token expired. */
private static refreshing: Promise<string> | null = null;

/** Start (or join) a refresh; resolves with the new access token. */
public static refreshAccessToken(): Promise<string> {
  if (!PureHttp.refreshing) {
    const { refreshToken } = getToken() ?? {};
    PureHttp.refreshing = (refreshToken
      ? useUserStoreHook().handRefreshToken({ refreshToken }).then(t => t.accessToken)
      : Promise.reject(new Error("no refresh token"))
    )
      .catch(err => {
        // Every waiter receives this rejection; then drop auth state once.
        useUserStoreHook().logOut();
        message("登录已过期，请重新登录", { type: "warning" });
        throw err;
      })
      .finally(() => {
        PureHttp.refreshing = null;
      });
  }
  return PureHttp.refreshing;
}
```

The request interceptor then becomes, for non-bypassed URLs:

```ts
const data = getToken();
if (!data) return config;
if (data.expires - Date.now() > 30_000) {
  config.headers["Authorization"] = formatToken(data.accessToken);
  return config;
}
const token = await PureHttp.refreshAccessToken(); // rejects -> the request rejects
config.headers["Authorization"] = formatToken(token);
return config;
```

**Response interceptor (error branch).** Port the behaviour of the VAB
[request.js](/source/pager-frontend/src/utils/request.js):

| Condition | Action |
|---|---|
| No `error.response` (network/CORS), not a cancel | `message("未可知错误，可能是因为后端不支持跨域CORS、接口地址不存在等问题引起", { type: "error" })` |
| 401 on a bypassed URL | reject only (the caller shows the login error) |
| 401, request not yet retried, refresh token present | `refreshAccessToken()` once, set `config._retried = true`, replay the request. This covers server/client clock skew |
| 401 otherwise | `useUserStoreHook().logOut()` (clears tokens, tags and routes; goes to `/login`) |
| 403 | `router.push("/error/403")` |
| body has `errorCode` | `message(getErrorMessage(errorCode), { type: "error" })` |
| other status | `message(HTTP_STATUS_MESSAGE[status] ?? error.message, { type: "error" })`, using the `CODE_MESSAGE` table from `request.js` |

Refresh-rejection errors (20007–20009) arrive on the bypassed refresh URL. They reject
`refreshAccessToken()`, whose `catch` logs out once; the HTTP layer shows no per-request toast for
them. Every path still ends in `Promise.reject(error)`, so callers can stop their loading
spinners.

New export used by uploads (`el-upload` bypasses axios):

```ts
/** Valid access token for requests made outside axios (uploads); refreshes if needed. */
export async function getValidAccessToken(): Promise<string> {
  const data = getToken();
  if (data && data.expires - Date.now() > 30_000) return data.accessToken;
  return PureHttp.refreshAccessToken();
}
```

### 2.5 `src/utils/errorMessage.ts`

Port every entry of [errorMessage.config.js](/source/pager-frontend/src/config/errorMessage.config.js)
verbatim, then add the three new codes from the backend plan:

```ts
const ERROR_MESSAGE: Record<number, string> = {
  10001: "未找到组织",
  // ...all existing entries, unchanged
  20006: "用户邮箱已存在",
  20007: "登录状态无效，请重新登录",
  20008: "登录已过期，请重新登录",
  20009: "登录状态异常，请重新登录",
  // ...
};

export const getErrorMessage = (errorCode: number): string =>
  ERROR_MESSAGE[errorCode] ?? `未知错误（${errorCode}）`;
```

The table must stay in sync with [/doc/backend_error/](/doc/backend_error/README.md). Delete
`src/config/errorMessage.config.js` once ported.

### 2.6 Login page (`src/views/login/index.vue`)

- Form model `{ userIdentifier: "", password: "" }`. Copy from the VAB
  [login view](/source/pager-frontend/src/views/login/index.vue): placeholders `请输入用户ID` /
  `请输入密码`, validation `用户ID不能为空` / `密码不能少于4位` (length ≥ 4), button `登录`,
  headings `Pager CMS` / `次世代云端建站工具`.
- On submit, call `useUserStoreHook().loginByUsername(form)`, then `initRouter()` and
  `router.push(getTopMenu(true).path)` as upstream does. On failure the HTTP layer has already
  shown the mapped error (20004 用户ID不存在, 20005 密码错误); just clear the loading state.
- Keep the 7-day 记住我 (remember me) checkbox. It only controls the upstream `multiple-tabs`
  cookie lifetime.
- Add a link to `/register` (the page itself is ported in step 4).

### 2.7 Roles and permissions

- **Route level:** new `src/router/roles.ts`:

  ```ts
  /** Pager roles, highest first. Route meta.roles must list every allowed role explicitly. */
  export const ALL_ROLES = ["OWNER", "ADMIN", "DEVELOPER", "CUSTOMER"];
  export const MANAGER_ROLES = ["OWNER", "ADMIN"];
  export const DEV_ROLES = ["OWNER", "ADMIN", "DEVELOPER"];
  ```

  pure-admin's guard sends a route whose `meta.roles` does not intersect the user's `roles` to
  `/error/403`. Step 4 assigns `meta.roles` per route from its acceptance matrix.
- **Element level:** `v-perms` and `hasPerms()` check the `permissions` array from `/v1/user/me`
  (`UserPermission` names, for example `v-perms="'PROJECT_WRITE'"`). `v-auth` is **not** used: it
  checks `route.meta.auths`, which Pager does not populate.

## 3. Verification

Against the local API (`.env.development.local` → `http://localhost:8080`) with the backend plan
running:

| # | Scenario | Expected |
|---|---|---|
| 1 | `pnpm typecheck`, `pnpm lint:eslint`, `pnpm build:staging` | pass |
| 2 | Log in as OWNER | lands on `/home`; `user-info` holds `roles: ["OWNER"]` and the permission list |
| 3 | Log in as DEVELOPER and as CUSTOMER | succeeds (requires the backend `/me` fix) |
| 4 | Wrong password / unknown user | toast 密码错误 / 用户ID不存在; stays on `/login` |
| 5 | Set `expires` in `user-info` and the cookie to the past, then fire 3 requests at once (for example by reloading `/home` once step 4 adds cards; until then, call `getMe()` three times from the devtools console) | exactly **one** `POST /v1/user/refresh`; all 3 requests succeed with the new token |
| 6 | As 5, but corrupt the stored `refreshToken` | one refresh call fails with 400/20007; **all 3** requests reject (no pending promise); one 登录已过期 toast; redirect to `/login`; tokens cleared |
| 7 | Replace the stored access token with garbage but keep `expires` in the future | 401 → one refresh → request replayed successfully |
| 8 | 退出系统 (log out) | `GET /v1/user/logout` sent; the old refresh token is rejected afterwards |
| 9 | Open `/error/403` and an unknown path | 403 and 404 pages render |

Scenarios 5–8 are authenticated browser checks; record them separately from the static checks.
