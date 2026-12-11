# AGENTS.md — TickList

Instructions for any AI coding agent working in this repo (Codex, Claude Code, Cursor, etc.).

## What this project is

TickList: a climbing logbook. Spring Boot (Java 17+, Maven) backend in `backend/`, React + Vite +
TypeScript frontend in `frontend/`, Playwright E2E tests in `frontend/tests/`. It imports Mountain
Project CSV exports; Kaya and 8a.nu are planned.

**Legacy (2026-12):** active development moved to the Expo/Supabase port, ticklist-next
(`C:\Users\firef\Documents\ticklist-next`). This repo is kept as the importer and golden-fixture reference.

- `docs/roadmap.md` — phased plan and the original audit
- `docs/review-2026-07-18.md` — 2026-07 code review. Its two criticals are fixed; `CLAUDE.md` has the
  status of the rest. Read it before touching `TickController` or auth.
- `docs/ticklist-model.md`, `docs/grade-axis.md` — domain model and the cross-system grade scale

## Orient with the digest cache

There's a file-digest cache **outside this repo** (generated data that would otherwise churn in every PR):
`~/.claude/digests/issue-tracker-qa-automation/` (on Windows `C:\Users\firef\.claude\digests\issue-tracker-qa-automation\`).
For every source file it holds a 2-3 sentence summary plus its exact symbols and imports.

**Query it with the tool; don't grep or read `INDEX.md`** (reading it whole costs more than having no cache):

```bash
python ~/.claude/tools/build_digests.py --find "auth|jwt|login"     # declarations as path:line, members, then path/summary matches
python ~/.claude/tools/build_digests.py --find applyGradeMapping    # by symbol (case-insensitive regex)
python ~/.claude/tools/build_digests.py --show GradeParser.java     # one file's full digest
```

Workflow: find the 2-3 files that matter, open only those, and widen only if the source contradicts the
digest or the task really spans more. If you already know the file, skip the cache.

### Rules

- **The code is the truth.** Digests are generated summaries. If one contradicts the source, the
  source wins — open the file. Never make a change based on a digest alone.
- **Symbols and imports are exact** (regex-extracted, not generated), so they're safe for
  navigation. Only the summary prose is model-written.
- **Fail open.** The cache is an optimization, never a dependency. If it's missing, stale, or wrong,
  just read the source and continue. Never block work on it.
- **Don't hand-edit** the cache files — they're regenerated and your edits will vanish.

### Refreshing

```bash
python ~/.claude/tools/build_digests.py --check    # staleness only (instant, no model needed)
python ~/.claude/tools/build_digests.py            # incremental refresh, keyed on git blob hash
```

A detached `post-commit` hook keeps it current. Generation needs the local model server; without it the
script exits cleanly and changes nothing. Failures log to `~/.claude/digests/issue-tracker-qa-automation/refresh.log`.

## Build and test

```bash
cd backend && ./mvnw test          # JUnit + Spring integration tests (H2)
cd frontend && npm run lint        # ESLint
cd frontend && npm run build       # tsc -b + vite build
cd frontend && npx playwright test # E2E; needs backend running
```

CI (`.github/workflows/playwright.yml`) gates Playwright behind the backend tests and frontend
checks — keep it that way, the ownership tests are load-bearing.

## Conventions

- Backend is a single flat package, `com.riley.ticklist`.
- Tests: JUnit 5 + MockMvc; `backend/src/test/.../support/ApiTestClient.java` wraps register/login.
- **Don't bind JPA entities directly as `@RequestBody`** in new endpoints — that caused
  the (since-fixed) `POST /ticks` mass-assignment IDOR. Use a DTO.
- Enum values are shared between `tickConfig.ts` and the Java enums and must stay in sync exactly.
- Tests run `ddl-auto=create-drop` on H2 with Flyway off, while production runs Flyway migrations with
  `ddl-auto=validate` (since 2026-08-08), so migration bugs are invisible to the suite.
