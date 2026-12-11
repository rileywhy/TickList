# TickList — working notes

Spring Boot + React/Vite climbing log. Imports Mountain Project CSV ticks; Kaya and 8a.nu planned.

- `docs/TODO.md` — open work only, ordered by importance. **Maintain it: delete items as they complete** (never check off or strike through — Riley never wants finished work visible there); add new work as it's discovered.
- `docs/roadmap.md` — phased plan and the original audit
- `docs/review-2026-07-18.md` — 2026-07 review. C1/C2/H3 resolved (`433c5b2`), M9 + session-expired
  UX shipped (PRs #14/#15 + `f00954f`), H1 fixed 2026-08-06, M4 done 2026-08-08 (Register + Tick
  DTOs). Open: H2, H4, mediums — see `docs/TODO.md` and the vault note `projects/more/ticklist-legacy-roadmap.md` for the plan
  (Flyway baseline → Phase 1 import seam → Kaya). **2026-08-15 addendum (N1–N20)** at the end of
  the same file: deployment-horizon issues — enum CHECK constraints frozen in the Flyway baseline
  (N1, blocks Kaya), API/SPA URL-namespace collision (N2), CI Postgres job on `ddl-auto=update`
  (N3), 1 MB upload cap (N4), plus FK indexes, zone-less timestamps, rate limiting, etc.
- `docs/ticklist-model.md`, `docs/grade-axis.md` — domain model and the cross-system grade scale

## Digest cache

This repo has one at `~/.claude/digests/issue-tracker-qa-automation/` (78 files). Look things up with the
global tool instead of grepping the index, and never read `INDEX.md` whole. Full rules: `~/.claude/CLAUDE.md`.

    python ~/.claude/tools/build_digests.py --find "GradeParser|import"   # declarations as path:line, then path matches
    python ~/.claude/tools/build_digests.py --show GradeParser.java       # one file's full digest

A detached `post-commit` hook keeps it current, so it's usually fine without intervention.

## Build and test

    cd backend && ./mvnw test           # JUnit + Spring integration tests (H2)
    cd frontend && npm run lint
    cd frontend && npm run build        # tsc -b + vite build
    cd frontend && npx playwright test  # E2E; needs backend running

CI gates Playwright behind the backend tests and frontend checks — keep it that way, the ownership
tests are load-bearing.

## Conventions

- Backend is a single flat package, `com.riley.ticklist`.
- Tests: JUnit 5 + MockMvc; `backend/src/test/.../support/ApiTestClient.java` wraps register/login.
- **Don't bind or return JPA entities on controllers** — that caused the (since-fixed) `POST /ticks`
  mass-assignment IDOR. Every endpoint speaks DTOs (`RegisterRequest`, `TickRequest`/`TickResponse`);
  `TickResponse` must stay in step with `TickRecord` in `tickConfig.ts` (Playwright pins this).
- Vite's API proxy target is overridable via `VITE_API_TARGET` (defaults to `http://localhost:8080`).
- Enum values are shared between `tickConfig.ts` and the Java enums and must stay in sync exactly.
- Schema is Flyway-managed (`db/migration/V*.sql`, baselined 2026-08-08); Hibernate runs
  `ddl-auto=validate` and must never author DDL. Every schema change = a new numbered migration.
  Exception, on purpose: adding an enum constant is NOT a schema change — V4 dropped the
  Hibernate-generated CHECK constraints, so Java owns the enum value set (N1). Applied migrations
  are frozen: never edit one (even cosmetically — checksums); fix bugs with a new migration.
  Spring Boot 4 gotcha: Flyway needs `spring-boot-starter-flyway`, not bare `flyway-core`.
- Tests still run `ddl-auto=create-drop` on H2 with Flyway disabled — migration bugs remain
  invisible to the suite until we adopt Testcontainers (a deliberate, deferred choice).
- String columns: no guessed length caps. Postgres rejects (not truncates) over-length values, and
  a rejected save inside the import loop kills the whole batch. Use `@Column(columnDefinition =
  "TEXT")` for anything whose length we don't control (user prose, imported data, error messages);
  a cap is only OK as declared policy (`@Size` on the request DTO + UI counter). The old guessed
  caps were widened to `text` in V5 (notes, climb_name, location, source_url, original_filename);
  short structural fields (grade, style, externalId, climbId) stay at the 255 default by choice.
