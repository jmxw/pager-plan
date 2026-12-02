# Frontend migration step 6: cut-over

Step 6 of the [VAB → vue-pure-admin migration](frontend-pure-admin.md). It retires the VAB tree,
makes `master` the frontend's default branch, and updates every document that still describes VAB.

- **Repositories:** `pager-frontend` (branch `master`) and this plan repository.
- **Prerequisite:** steps 1–5 complete. Every **B** row of the
  [step 4 acceptance matrix](frontend-pure-admin-step4.md#5-acceptance-matrix) is recorded as
  passed.

## 1. `pager-frontend`

1. Delete `legacy/` (the read-only VAB copy from step 1). The full VAB tree stays reachable through
   the `legacy/vab` tag (`d53ac31`) created in step 1.
2. Confirm that nothing references VAB:
   `grep -rniE "vab|vue-cli|VUE_APP_|vuex" --exclude-dir=node_modules --exclude-dir=.git .`
   returns nothing outside `LICENSE` and the lockfile.
3. Branches:
   - `master` is the working branch from step 1 on.
   - `develop` is frozen at its last VAB commit. It is not deleted, because `legacy/vab` marks the
     baseline and `develop` may still hold commits that never reached the tag.
   - Changing the GitHub default branch of `jmxw/pager-front` from `develop` to `master`, and pushing
     `master` and the `legacy/vab` tag, are **outward-facing actions**. They need the owner's
     explicit go-ahead and are not part of a local implementation run.

## 2. Plan repository

The plan repository describes the frontend as VAB in several places. Update them in the same
change:

| File | Update |
|---|---|
| [CLAUDE.md](/CLAUDE.md) | "Frontend" bullet: Vue 3 + Pinia + Vue Router 5 + Element Plus on **vue-pure-admin 7.0**, Vite, TypeScript, pnpm; OpenAPI **types** regenerated with `make openapi`. "When writing or editing a plan": routes in `src/router/modules/*.ts` with `meta.roles`, API modules in `src/api/*.ts` over `src/api/client.ts`. "Implementing a plan end-to-end": `pnpm dev` (port 9000), `pnpm typecheck`, `pnpm lint`, `pnpm build:staging` |
| [.claude/skills/implement-plan/SKILL.md](/.claude/skills/implement-plan/SKILL.md) | Frontend section and verification loop: `src/utils/http`, `src/router/modules/`, `pnpm` commands, `VITE_API_BASE` and `.env.development.local` instead of `VUE_APP_BASE_API` |
| [plan/README.md](/plan/README.md) | No change unless the migration moves out of `poc/` |
| [frontend-pure-admin.md](frontend-pure-admin.md) | Step-status table: step 6 → done |

Existing plans under `plan/release/<released version>/` are history and are **not** edited (see
`CLAUDE.md`, "Versioning").

## 3. Verification

- `pager-frontend`: `pnpm install --frozen-lockfile && pnpm typecheck && pnpm lint && pnpm build:staging`
  pass on `master` without `legacy/`.
- The §1 grep returns nothing.
- Plan repository: `grep -rn "VAB\|Vuex\|npm run serve\|VUE_APP_BASE_API" CLAUDE.md .claude/skills`
  returns only historical references, if any.
