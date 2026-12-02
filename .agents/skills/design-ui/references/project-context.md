# Pager repository context

All source paths are relative to the Pager plan repository root. Inspect the owning files when designing; this guide locates evidence rather than freezing token values.

## Product baseline

- Read the root and relevant source repository's `AGENTS.md` and `CLAUDE.md`. This is a planning repository; the frontend is linked at `source/pager-frontend`. Run application commands from that checkout.
- The current frontend uses Vue 3, TypeScript, Pinia, Element Plus, and Vite on Pure Admin. Inspect `source/pager-frontend/src/views/`, `src/components/`, and `src/layout/` for the actual target page and frame. Resolve these `src/` paths within the frontend checkout.
- Inspect `src/style/theme.scss`, `src/style/element-plus.scss`, `src/style/index.scss`, `src/style/pager-legacy.scss`, and the target component's styles. Inspect `public/platform-config.json` and layout settings where relevant. Use the actual Element Plus and Pure Admin light-theme roles and configured brand colors; do not copy OA's `--oa-*` tokens or its navigation geometry.
- Draw every alternative, state, and iteration in light mode even if the running application defaults to dark mode. Preserve literal colors inside template previews, customer content, and uploaded images.
- Routes live in `src/router/modules/`; API adapters in `src/api/`; HTTP handling in `src/utils/http/`. Confirm allowed actions against route roles and permission checks. Pager roles are OWNER, ADMIN, DEVELOPER, and CUSTOMER; do not invent new permissions or imply an unavailable backend operation.
- `legacy/` is migration evidence, not the current UI. Use it only to understand prior behavior and identify any intentional change. Read relevant `doc/spec/` documents and the owning plan under `plan/`, including the Pure Admin migration acceptance matrix when applicable. Distinguish implemented behavior from planned or unverified behavior.

## Portable setup and artifact boundaries

- The canonical skill is `.agents/skills/design-ui/`. The Claude Code entry at `.claude/skills/design-ui` links to it, avoiding duplicate instructions. No global installation or machine-specific dependency is required.
- `source/` contains local links. If unavailable, consult the root README for setup and disclose the evidence gap; use available screenshots and specs until source is accessible.
- Save conversational SVG concepts in a task-specific scratch/output directory unless the user requests repository artifacts. Show them inline in chat; do not modify application code or formal plans merely to store a discussion.
- When explicitly writing a plan, follow `CLAUDE.md` and relevant `rules/` conventions: plans and annotations are English, with Chinese reserved for literal UI copy; formal plan wireframes use PlantUML Salt. Conversational SVG alternatives complement those wireframes. Follow a user's explicit SVG artifact request when supplied.
- Do not rewrite released plans or synchronize `doc/` during design discussion. Implementation, commits, pushes, and deployment follow the actual user request and applicable project workflows.
