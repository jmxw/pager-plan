# Frontend migration step 3: OpenAPI types and `make openapi`

Step 3 of the [VAB → vue-pure-admin migration](frontend-pure-admin.md). It adds the `make openapi`
target that the repository README and `CLAUDE.md` describe but that has never existed. It then
moves the hand-written API modules onto generated types.

- **Repository / branch:** `pager-frontend`, branch `master`, on top of
  [step 2](frontend-pure-admin-step2.md).
- **Prerequisite:** the CMS API runs locally (`./gradlew :app:cms:bootRun`) with the
  [step 2 backend](frontend-pure-admin-step2-be.md) changes.

## 1. Generator choice

**`openapi-typescript`, types only.** The umbrella listed `openapi-fetch` and `@hey-api/openapi-ts`
as alternatives. Both ship their own HTTP client, which would bypass the step-2 `PureHttp`
interceptors (token refresh, error table, 401/403 handling). Generating types and calling
`PureHttp` from thin wrappers keeps a single HTTP stack.

Two properties of the Pager API shape the wrappers:

- springdoc documents controller return types. The `{ code, timestamp, data }` envelope is added
  afterwards by `PagerResponseBodyAdvice`, so it is **not** in the schema. Wrappers type the
  envelope themselves (`PagerResponse<T>` from step 2, moved to `src/api/client.ts`).
- The API document is served at **`/swagger/v3/api-docs`** (`springdoc.api-docs.path` in
  [application.yml](/source/pager-backend/app/cms/src/main/resources/application.yml)), not at the
  `/v3/api-docs` the umbrella mentions.

## 2. Tooling

`package.json`:

```json
"scripts": {
  "openapi": "openapi-typescript ${OPENAPI_URL:-http://localhost:8080/swagger/v3/api-docs} -o src/api/generated/schema.d.ts"
},
"devDependencies": { "openapi-typescript": "^7" }
```

Use the latest 7.x at install time and record the resolved version in the lockfile.

`Makefile` (new target next to the existing Docker targets; recipe lines are tab-indented):

```make
OPENAPI_URL ?= http://localhost:8080/swagger/v3/api-docs

openapi:
	OPENAPI_URL=$(OPENAPI_URL) pnpm openapi
```

- `src/api/generated/schema.d.ts` is **committed** and never edited by hand. Add
  `src/api/generated/` to the ESLint, Prettier and Stylelint ignore lists.
- Regenerate after every backend contract change: `make openapi` with the API running.

## 3. Client helpers

New `src/api/client.ts`:

```ts
import type { components } from "./generated/schema";
import { http } from "@/utils/http";
import type { RequestMethods } from "@/utils/http/types.d";

/** DTO shapes from the CMS OpenAPI document. */
export type Schemas = components["schemas"];

/** Success envelope added by PagerResponseBodyAdvice (not in the OpenAPI document). */
export type PagerResponse<T> = { code: number; timestamp: number; data: T };

/** Call the CMS API and return the unwrapped `data`. Errors reject in the HTTP layer. */
export function call<T>(method: RequestMethods, url: string, body?: unknown, params?: object) {
  return http
    .request<PagerResponse<T>>(method, url, { data: body, params })
    .then(res => res.data);
}
```

## 4. API modules

One module per backend controller. Each function maps 1:1 to a VAB `src/api/*.js` function that
step 4 needs, so the view port is a rename rather than a redesign. The paths and HTTP methods
below are verified against the controllers at `a4e4439`. The VAB `articleList.js` path
`v1/article_list/{id}/items` loses its missing leading slash.

| Module | Function → endpoint | Response schema |
|---|---|---|
| `src/api/user.ts` | `login` → `POST /v1/user/login`; `refreshToken` → `POST /v1/user/refresh`; `getMe` → `GET /v1/user/me`; `logout` → `GET /v1/user/logout` | `UserLoginResponse`, `UserRefreshTokenResponse`, `UserGetInfoResponse` |
| `src/api/organization.ts` | `registerOrganization` → `POST /v1/organization/register` | per schema |
| `src/api/project.ts` | `getProjects` → `GET /v1/project`; `getProject(id)` → `GET /v1/project/{id}`; `getProjectRegions` → `GET /v1/project/regions`; `addProject` → `POST /v1/project`; `deleteProject` → `DELETE /v1/project/{id}`; `resetProject` → `PATCH /v1/project/{id}/reset`; `deployProject(id, phase)` → `PATCH /v1/project/{id}/deploy/{phase}` | per schema |
| `src/api/accessKey.ts` | `getAccessKeys` → `GET /v1/access_key` | per schema |
| `src/api/article.ts` | `searchArticles` → `POST /v1/article/search`; `getArticle` → `GET /v1/article/{id}`; `editArticle` → `PUT /v1/article/{id}`; `addArticle` → `POST /v1/article`; `deleteArticle` → `DELETE /v1/article/{id}` | per schema |
| `src/api/articleList.ts` | `searchArticleLists` → `POST /v1/article_list/search`; `addArticleList` → `POST /v1/article_list`; `getArticleList` → `GET /v1/article_list/{id}`; `searchArticleListItems` → `POST /v1/article_list/{id}/items`; `editArticleList` → `PUT /v1/article_list/{id}`; `deleteArticleList` → `DELETE /v1/article_list/{id}`; `addArticleToList` → `PATCH /v1/article_list/{id}/article/{articleId}`; `deleteArticleFromList` → `DELETE /v1/article_list/{id}/article/{articleId}` | per schema |
| `src/api/template.ts` | `getDirectoryTemplate` → `GET /v1/template/{id}/directory`; `getTemplateContent` → `GET …/content`; `writeTemplateContent` → `PATCH …/content`; `addTemplate` → `POST …/add`; `moveTemplateToRecycleBin` → `DELETE /v1/template/{id}`; `getBinaryTemplatePresignedUrl` → `GET …/binary`; `renameTemplate` → `PATCH …/rename`; `moveTemplate` → `PATCH …/move_to/{target}` | per schema |
| `src/api/navigation.ts` | `getNavigationChildren` → `GET /v1/navigation/{id}/children`; `moveNavigationUp` → `PATCH …/up`; `moveNavigationDown` → `PATCH …/down` | per schema |

Example:

```ts
// src/api/project.ts
import { call, type Schemas } from "./client";

export type ProjectAddRequest = Schemas["ProjectAddRequest"];

export const getProject = (projectId: number) =>
  call<Schemas["ProjectGetResponse"]>("get", `/v1/project/${projectId}`);

export const addProject = (body: ProjectAddRequest) =>
  call<Schemas["ProjectAddResponse"]>("post", "/v1/project", body);
```

Request bodies use the generated request schemas, so the VAB positional parameters (for example
`addProject(identifier, name, region, …)`) become one typed object. Use the schema names exactly
as generated; the names in the example are illustrative. Step 2's `src/api/user.ts` switches from
its hand-written `RawToken` / `UserInfo` types to `Schemas[...]`; the `token` → `accessToken`
normalization stays.

Endpoints without a current screen (labels, users, access-key writes, languages, template copy,
navigation writes) get no wrapper until a feature needs one. Their types are still generated.

## 5. Repository documents

Update `pager-frontend` `README.md` and `CLAUDE.md`: `make openapi` regenerates
`src/api/generated/schema.d.ts` from a running local API (`OPENAPI_URL` overridable) and the
result is committed. This makes the existing claim in the plan repository's `CLAUDE.md` true.

## 6. Verification

1. Start the API; `make openapi` writes `src/api/generated/schema.d.ts`; running it twice in a row
   gives no diff.
2. `pnpm typecheck` passes. Removing a field from a generated schema by hand (then reverting)
   makes the matching wrapper or view fail to compile, which shows the types are wired in.
3. `pnpm lint` passes and does not lint `src/api/generated/`.
4. Browser: repeat step-2 scenarios 2 and 5 (login, shared refresh) to confirm the wrapper swap
   did not change behaviour.
