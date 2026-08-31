# custom-api-gateway — L7 reverse proxy & API gateway

API Gateway y ruteador inverso dinámico de capa 7 para microservicios con balanceo de carga integrado.

> Scaffold created from `projects/_template/` on 2026-08-31. **No code yet** — this is
> the architectural skeleton only. The GitHub profile README links point to
> `github.com/nedder3`, not a real repo. See "State" before starting.

## Context
- **Goal**: API Gateway y ruteador inverso dinámico de capa 7 para microservicios con balanceo de carga integrado.
- **Stack**: Java, Spring Cloud Gateway, Redis (rate limit counters), Resilience4j (Circuit Breaker).
- **License**: MIT (vault default; same as sibling projects).

## Vault structure
- `projects/custom-api-gateway/` — mirror of the GitHub repo `nedder3/custom-api-gateway` (canonical source).
- `graphify-out/` is auto-generated: exclude from the Obsidian graph and do NOT edit by hand.

## Canonical documentation (this project)
- `README.md` — Standard Readme compliant.
- `CHANGELOG.md` — Keep a Changelog, maintained by hand per significant release/commit.
- `CONTRIBUTING.md` — conventional-commit rules with scope `custom-api-gateway`, TDD, JSDoc.
- `docs/CODE-DOCUMENTATION.md` — JSDoc/TSDoc standard.
- `diagramas/` — mechanism diagrams (mermaid `.mmd`), no loose wikilinks.

## Commit & code conventions (Cy)
- Conventional Commits with scope `custom-api-gateway`: `feat(custom-api-gateway): ...`, `fix(custom-api-gateway): ...`.
- TDD: tests in `src/` before declaring done. Verify with `hermes verify`.
- Graphify: `/graphify .` to map the repo (output in `graphify-out/`).

## Architecture (summary)
Filtros de pre y post ruteo, políticas adaptativas de limitación de tasa (Token Bucket Rate Limiting) y manejo de tolerancia a fallas mediante Circuit Breaker. MVP recomendado sobre Spring Cloud Gateway; from-scratch implica parsear HTTP/1.1 y connection management.

## What NOT to do
- Do not edit `graphify-out/` by hand.
- Do not introduce frameworks not listed in the stack without a brief.

## Briefing & decisions (cross-project)
- All briefs live in `decisions/` at the vault root, never inside this project. Filename
  carries the project slug: `.{profile}-{epic}-{type}-brief-custom-api-gateway.txt`.
- Run profiles via `hermes -p <profile>` (real SOUL + skills), never roleplay.
  Series, not parallel (anti-429 / upstream 503).
- Wake-up: every background launch uses `terminal(background=true, notify_on_complete=true)`.
- NO ASumas, VERIFICA: verify with real commands before claiming done.
- Kanban required: every task MUST have a card on `hermes kanban --board custom-api-gateway`.
- Delegation flow (series): orchestrator writes brief → launches `hermes -p <profile>`
  one at a time → verifies → Gantz gate → Dva deploy. Never roleplay via `delegate_task`.

## State (scaffold created 2026-08-31)
- No code yet. This folder is the architectural skeleton only.
- GitHub repo `nedder3/custom-api-gateway` created + initial scaffold pushed (main).
- Build tooling (Maven/Gradle) and module layout TBD in the first brief.
