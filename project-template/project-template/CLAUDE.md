# AGENTS.md — Project Contract

> Every agent (Claude Code, Cursor, Codex, any tool) reads this file first.
> CLAUDE.md is a symlink to this file. Do not duplicate content.

## 0. Recovery check (DO THIS FIRST)

If `docs/WIP.md` is **non-empty**, the last session crashed or was interrupted.
Before doing ANYTHING else:
1. Run `git log --oneline -10` and `git status` and `git diff`
2. Compare actual changes against the plan in WIP.md
3. Report to the user: what was planned, what was completed, what is half-done
4. Wait for user confirmation before continuing or rolling back

## 1. Project

- Name: <PROJECT_NAME>
- Type: <mobile (Expo) | web (Next.js) | both>
- One-line description: <...>

## 2. Stack (exact versions — never guess)

- Node: see `.nvmrc`
- Mobile: Expo SDK <XX>, React Native <X.XX>
- Web: Next.js <XX>
- Backend: <Supabase / etc.>
- Android: targetSdkVersion pinned in app.json / gradle.properties — read it, don't assume

## 3. Commands

- dev: `<npm run dev / npx expo start>`
- test: `<...>`
- lint: `<...>`
- build: `<...>`

## 4. Hard rules

1. **Plan before code.** Fill `docs/WIP.md` and commit it (`plan: <task>`) BEFORE editing any source file.
2. **Checkpoint commits.** Commit after every logical unit of work, max ~20 min between commits. Prefix `wip:`.
3. **Never write a package version from memory.** Run `npm view <pkg> version` first. For Expo projects, ALWAYS use `npx expo install <pkg>`, never `npm install`.
4. **Read docs/FEATURES.md before searching the codebase.** Grep only if the map doesn't answer.
5. **Definition of done** = code works + `docs/FEATURES.md` updated + WIP.md content moved to `docs/SESSIONS/YYYY-MM-DD.md` + WIP.md cleared + commit `done: <task>`.
6. New architectural decisions go in `docs/DECISIONS.md` with date and reason.
7. `main` is always runnable. Work on branches: `feat/<x>`, `fix/<y>`.

## 5. Commit prefixes

`plan:` `wip:` `feat:` `fix:` `done:` `docs:` `chore:`

## 6. Conventions

- Folder structure: vertical slices under `src/features/`, shared code in `src/shared/`
- State management: <zustand / etc.>
- Error handling: <pattern>
- Naming: <pattern>

## 7. Skills & knowledge base

- Custom skills live in `.claude/skills/` — deep-plan, design-to-code, security-review,
  release. Honor their trigger conditions (deep-plan before multi-file changes,
  security-review automatically on auth/billing/server/data changes).
- `docs/KNOWLEDGE/` holds how-to guides for external systems. Write them proactively
  during setup; surface them only when the user asks. See docs/KNOWLEDGE/README.md.
