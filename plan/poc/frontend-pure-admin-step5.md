# Frontend migration step 5: Docker image and CI

Step 5 of the [VAB → vue-pure-admin migration](frontend-pure-admin.md). It replaces the `node:16`
+ `npm` + Python `http.server` image with a Node 26 + pnpm build stage and an nginx runtime that
supports history-mode routing. It also updates `Makefile` and `Jenkinsfile` for `master` as the
working branch.

- **Repository / branch:** `pager-frontend`, branch `master`, on top of
  [step 4](frontend-pure-admin-step4.md).
- **Runtime contract kept:** the container listens on **port 8010**, as the current
  [Dockerfile](/source/pager-frontend/Dockerfile) (`ENV PORT=8010`) does. The image names
  `registry.ap-northeast-1.aliyuncs.com/jmxwkj/pager-front:{staging,<tag>}` are unchanged, so the
  `xwkj-deploy` job needs no change.

## 1. Dockerfile

```dockerfile
FROM node:26-alpine AS build
WORKDIR /pager-front
RUN corepack enable
COPY package.json pnpm-lock.yaml .npmrc ./
RUN pnpm install --frozen-lockfile
COPY . .
ARG ENV
# Static checks gate the image: a type or lint error fails the build.
RUN pnpm typecheck && pnpm lint:eslint
RUN pnpm build:${ENV}

FROM nginx:stable-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /pager-front/dist /usr/share/nginx/html
EXPOSE 8010
```

`corepack enable` provisions the exact pnpm from `packageManager` (`pnpm@11.18.0`, step 1).
`.npmrc` comes from the upstream scaffold. Delete `docker-entrypoint.sh`; nginx's own entrypoint
replaces it.

Make sure the upstream `.dockerignore` excludes `node_modules`, `dist`, `legacy` (while it exists),
`.git` and `*.local`.

## 2. nginx

New `nginx.conf`:

```nginx
server {
    listen 8010;
    root /usr/share/nginx/html;

    # History-mode routes (VITE_ROUTER_HISTORY = "h5") fall back to the SPA entry.
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Hashed build assets are immutable.
    location /static/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # platform-config.json and index.html must not be cached across deployments.
    location ~* (index\.html|platform-config\.json)$ {
        add_header Cache-Control "no-cache";
    }
}
```

## 3. Makefile

Keep every target. Fix `docker-production-push`, whose recipe is indented with two spaces instead
of a tab (`make` currently fails with "missing separator"). The `openapi` target from
[step 3](frontend-pure-admin-step3.md) stays.

## 4. Jenkinsfile

| Change | Detail |
|---|---|
| `BRANCH` default | `develop` → `master` |
| `test` stage | Remove. It runs `npm run test` on the agent, and no `test` script exists in either the VAB or the new `package.json`. The Docker build stage (§1) now runs typecheck and lint |
| `build staging` / `deploy to staging` | Condition `params.BRANCH == 'develop'` → `params.BRANCH == 'master'` |
| `build production` | Condition `params.BRANCH == 'master'` → release builds only: `params.RELEASE_BUILD`. A `master` build no longer pushes a production-tagged image |

Change the second `checkout` (the `pager-ci` directory, `*/master` of the same repository) only if
it is used; nothing in the current stages reads it, so remove it.

The `centos` agent no longer needs Node: every Node step runs inside Docker.

## 5. Verification

Local only. No image is pushed and no Jenkins job is run as part of this step.

1. `docker build --build-arg ENV=staging -t pager-front:local .` succeeds.
2. `docker run --rm -p 8010:8010 pager-front:local`, then check:
   - `GET http://localhost:8010/` returns the app;
   - a deep link such as `http://localhost:8010/project/1` returns `index.html` (no 404), and the
     app redirects to `/login`;
   - `/static/js/*.js` responses carry `Cache-Control: public, immutable`.
3. `make -n ci-build-staging` and `make -n docker-production-push TAG=x` print their commands
   without a "missing separator" error.
4. A deliberate type error makes `docker build` fail at the typecheck layer (revert afterwards).

Publishing the staging image and running the Jenkins job are separate actions that need explicit
authorization.
