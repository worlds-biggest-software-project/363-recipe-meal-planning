# Recipe & Meal Planning — Phased Development Plan

> Project: 363-recipe-meal-planning · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three `data-model-suggestion-*.md` files. The database design adopts **Data Model Suggestion 1 (Entity-Centric Normalized Relational)** as the canonical schema — it best supports the core differentiators (pantry-to-plan deduction, multi-household conflict resolution, cross-entity nutritional analytics, budget-aware planning). Ideas from Suggestion 3 (event-sourced cooking history) are folded into the analytics/feedback phase as an append-only `cooking_events` projection rather than a wholesale architecture.

---

## Product Summary

**What it does.** An AI-native, open-source meal planner that unifies recipes, pantry inventory, nutrition tracking, and grocery lists into one workflow. An LLM planning core generates weekly meal plans satisfying nutritional targets, household dietary constraints, and current pantry inventory simultaneously, then derives an aisle-sorted, pantry-deducted grocery list with optional one-click delivery.

**Primary personas.**
- Health-conscious individual tracking macros and micronutrients.
- Family/household cook resolving conflicting diets (one vegan, one nut allergy, picky kids).
- Budget- and waste-conscious shopper who wants to cook from what is on hand.

**Key differentiators (the AI-native advantage).**
1. Pantry-to-plan pipeline: the planner reads current inventory and expiry dates and prefers ingredients about to expire.
2. Multi-household constraint satisfaction resolved by the LLM into a single coherent plan.
3. Recipe extraction from unstructured sources (URLs, TikTok/Instagram/YouTube) via LLM parsing.
4. Natural-language plan adjustment ("make this week budget-friendly", "swap anything with eggplant").
5. An MCP server exposing planning/pantry/grocery tools to AI agents — a first-mover in this category.

**Deployment model.** Hybrid: a self-hostable backend (Docker Compose) exposing a documented REST API (OpenAPI 3.1) plus an MCP server, with a Next.js web client. Mobile (iOS/Android) is out of MVP scope but the API is designed to serve native clients later.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | The product is LLM- and data-heavy: constraint-satisfaction planning, nutrition math, recipe parsing, and USDA/Open Food Facts ingestion. Python has the strongest LLM tooling (`anthropic`, `openai`), data libraries, and the cleanest path to an MCP server (official `mcp` SDK). |
| API framework | **FastAPI** | Native Pydantic v2 models give request/response validation and auto-generated **OpenAPI 3.1** (matches standards.md) for free; async support suits LLM + external-API I/O. |
| ASGI server | **Uvicorn** (behind Gunicorn workers in prod) | Standard FastAPI deployment. |
| Database | **PostgreSQL 16** | Data Model 1 needs `UUID`, `TEXT[]`, `JSONB`, GIN full-text/array indexes, `gen_random_uuid()`, and table partitioning — all first-class in Postgres. SQLite cannot serve this schema. |
| ORM / migrations | **SQLAlchemy 2.0 (async) + Alembic** | Mature async ORM; Alembic gives reproducible, reviewable migrations for a 14+ table schema. |
| Validation models | **Pydantic v2** | Shared between API I/O and JSON Schema 2020-12 validation of recipe/nutrition payloads (matches standards.md). |
| Task queue | **Celery + Redis** | Recipe URL/social import, LLM plan generation, USDA bulk ingestion, and delivery-API calls are slow/rate-limited and must run async with retries. Redis doubles as cache. |
| Cache / rate-limit store | **Redis 7** | Caches USDA/OFF lookups (USDA limit: 1,000 req/hr/IP), backs Celery, and stores rate-limit counters. |
| LLM access | **Anthropic Claude (primary)** via a provider-abstraction layer | Plan generation, recipe extraction, and NL adjustments. Abstraction allows OpenAI fallback. Prompt caching used for the large system prompt + food context. |
| LLM structured output | **Pydantic + tool/JSON-mode** | Plans and extracted recipes must be valid structured objects, validated against Pydantic before persistence. |
| Auth | **OAuth 2.0 + OIDC (Sign in with Google/Apple) + JWT (RFC 7519), PKCE (RFC 7636)** | Matches standards.md; avoids storing passwords; PKCE required for future mobile clients. Email/password supported as fallback via `passlib[argon2]`. |
| Web frontend | **Next.js 15 (App Router) + TypeScript + Tailwind + shadcn/ui** | SSR for the recipe/plan dashboard; generated TypeScript client from the OpenAPI spec keeps frontend and backend in lockstep. |
| MCP server | **Official `mcp` Python SDK (JSON-RPC 2.0 over stdio + HTTP/SSE)** | Exposes search/plan/pantry/grocery tools to AI agents (standards.md first-mover opportunity). Shares the service layer with the REST API. |
| External nutrition data | **USDA FoodData Central (CC0)** primary; **Open Food Facts** for barcodes | Public-domain/free, matches standards.md hybrid strategy. Commercial providers (Edamam/FatSecret) behind an adapter interface for later. |
| Recipe interop | **Schema.org Recipe (JSON-LD)** import/export; **Cooklang** import/export | Both open standards from standards.md; JSON-LD enables import from any compliant site, Cooklang gives data portability. |
| Barcode | **`python-barcode` + GS1 GTIN parsing**; client-side scan via browser | GS1 GTIN/EAN-13/UPC-A per standards.md; resolved against Open Food Facts. |
| Testing | **pytest + pytest-asyncio + httpx.AsyncClient + factory_boy + testcontainers** | Unit + integration with a real Postgres/Redis in containers; VCR-style cassettes for external APIs. |
| Code quality | **Ruff (lint+format) + mypy (strict) + pre-commit** | Single fast linter/formatter; strict typing on a large schema-driven codebase. |
| Package/build | **uv + pyproject.toml** | Fast, reproducible installs and locking. |
| Containerisation | **Docker + docker-compose** | Self-host story from README: api, worker, postgres, redis, web. |
| Observability | **structlog (JSON logs) + OpenTelemetry + Sentry** | Structured logs for audit, traces across LLM/external calls. |
| Error format | **RFC 7807 Problem Details** | Standard API error envelope per standards.md. |

### Project Structure

```
recipe-meal-planning/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── .env.example
├── README.md
├── migrations/                      # Alembic versions
│   └── versions/
├── src/
│   └── rmp/
│       ├── __init__.py
│       ├── main.py                  # FastAPI app factory, router mounting
│       ├── config.py                # Pydantic Settings (env-driven)
│       ├── db.py                    # async engine, session factory
│       ├── deps.py                  # FastAPI dependencies (auth, db, current household)
│       ├── errors.py                # RFC 7807 problem-details handlers
│       ├── logging.py               # structlog config
│       ├── models/                  # SQLAlchemy ORM models (one file per domain)
│       │   ├── user.py  household.py  food.py  recipe.py
│       │   ├── pantry.py  meal_plan.py  grocery.py
│       │   ├── rating.py  ai_suggestion.py  cooking_event.py  audit.py
│       ├── schemas/                 # Pydantic request/response + domain DTOs
│       ├── api/                     # FastAPI routers (one per resource)
│       │   ├── auth.py  users.py  households.py  foods.py  recipes.py
│       │   ├── pantry.py  plans.py  grocery.py  delivery.py  ai.py
│       ├── services/                # business logic (shared by API + MCP)
│       │   ├── auth_service.py  recipe_service.py  pantry_service.py
│       │   ├── plan_service.py  grocery_service.py  nutrition_service.py
│       │   ├── household_service.py  analytics_service.py
│       ├── ai/                      # LLM core
│       │   ├── provider.py          # LLMProvider protocol + Anthropic/OpenAI impls
│       │   ├── prompts/             # versioned prompt templates
│       │   ├── plan_generator.py    # constraint-satisfaction plan generation
│       │   ├── recipe_extractor.py  # URL/social/text → Recipe
│       │   └── adjuster.py          # NL plan adjustments + ingredient swaps
│       ├── integrations/            # external API adapters
│       │   ├── usda.py  open_food_facts.py
│       │   ├── delivery/  (base.py  instacart.py  kroger.py)
│       │   └── importers/ (jsonld.py  cooklang.py  social.py)
│       ├── tasks/                   # Celery tasks
│       │   ├── celery_app.py  imports.py  planning.py  ingestion.py  delivery.py
│       ├── mcp/                     # MCP server
│       │   └── server.py            # tool definitions delegating to services/
│       └── nutrition/               # pure nutrition math (no I/O)
│           ├── aggregate.py  units.py  rda.py
├── tests/
│   ├── conftest.py                  # db/redis fixtures, app client, factories
│   ├── unit/   integration/   e2e/
│   └── fixtures/                    # sample JSON-LD, Cooklang, USDA payloads, cassettes
└── web/                             # Next.js client (added Phase 9)
    └── ...
```

The structure groups by concern (models, services, api, ai, integrations) so every phase below adds files without restructuring. The **service layer is the single source of business logic**, consumed by both the REST API and the MCP server.

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Stand up the runnable backend skeleton: config, database connectivity, migrations, logging, error handling, health checks, container orchestration, and CI. After this phase the app boots, connects to Postgres/Redis, serves a documented (empty) OpenAPI spec, and has a green test pipeline — the platform every later phase builds on.

### Tasks

#### 1.1 — Project scaffolding & tooling
**What**: Create the `uv` project, dependency groups, Ruff/mypy/pre-commit config, and the Docker Compose stack.

**Design**:
- `pyproject.toml` with dependency groups: `api` (fastapi, uvicorn, pydantic, pydantic-settings), `db` (sqlalchemy[asyncio], asyncpg, alembic), `tasks` (celery, redis), `ai` (anthropic, openai, mcp), `dev` (pytest, pytest-asyncio, httpx, factory_boy, testcontainers, ruff, mypy, pre-commit).
- `docker-compose.yml` services: `postgres:16`, `redis:7`, `api`, `worker`, `web` (placeholder). Named volumes for pg data. `.env`-driven.
- `config.py` — `Settings(BaseSettings)`:
```python
class Settings(BaseSettings):
    database_url: PostgresDsn
    redis_url: RedisDsn
    jwt_secret: SecretStr
    jwt_algorithm: str = "HS256"
    access_token_ttl_minutes: int = 30
    refresh_token_ttl_days: int = 30
    anthropic_api_key: SecretStr | None = None
    openai_api_key: SecretStr | None = None
    usda_api_key: SecretStr | None = None
    llm_default_model: str = "claude-3-7-sonnet-latest"
    environment: Literal["dev", "test", "prod"] = "dev"
    model_config = SettingsConfigDict(env_file=".env")
```

**Testing**:
- `Unit: Settings loads from env vars → correct typed values, defaults applied`.
- `Unit: missing DATABASE_URL → ValidationError naming the field`.
- `E2E: docker compose up → api container healthy, /healthz returns 200`.

#### 1.2 — Database engine, session, and migration baseline
**What**: Async SQLAlchemy engine/session factory and Alembic configured against Postgres.

**Design**:
- `db.py`: `create_async_engine(settings.database_url)`, `async_sessionmaker`, `DeclarativeBase` subclass `Base` with naming conventions for predictable constraint names.
- `deps.py`: `get_db()` async-generator dependency yielding a session with commit/rollback handling.
- Alembic `env.py` wired to `Base.metadata` and async engine.
- First migration creates the `pgcrypto` extension (for `gen_random_uuid()`).

**Testing**:
- `Integration (testcontainers): engine connects, SELECT 1 succeeds`.
- `Integration: alembic upgrade head → downgrade base → upgrade head is idempotent`.

#### 1.3 — App factory, error handling, logging, health
**What**: FastAPI app with RFC 7807 errors, structlog, and health/readiness endpoints.

**Design**:
- `main.py`: `create_app()` mounts routers, registers exception handlers, adds request-ID middleware.
- `errors.py`: exception handlers serialising to `application/problem+json`:
```json
{"type":"https://rmp.dev/errors/validation","title":"Validation failed",
 "status":422,"detail":"...","instance":"/recipes","errors":[...]}
```
- Domain exception hierarchy: `RMPError`, `NotFoundError`, `ConflictError`, `AuthError`, `RateLimitError`, `ExternalServiceError`.
- `GET /healthz` (liveness), `GET /readyz` (checks DB + Redis).

**Testing**:
- `Integration: GET /healthz → 200 {"status":"ok"}`.
- `Integration: GET /readyz with DB down → 503 problem+json`.
- `Unit: NotFoundError → handler emits 404 problem+json with type URI`.

#### 1.4 — Test harness & CI
**What**: pytest fixtures (containerised DB/Redis, app client, factory_boy base) and a CI workflow.

**Design**:
- `conftest.py`: session-scoped Postgres/Redis testcontainers; per-test transaction rollback fixture; `async_client` fixture (`httpx.AsyncClient` against ASGI app); `factory_boy` SQLAlchemy factories registered as fixtures.
- GitHub Actions: `ruff check`, `ruff format --check`, `mypy`, `pytest`, `docker build`.

**Testing**:
- `Meta: empty test suite runs green; coverage report generated`.

---

## Phase 2: Data Model & Core Schema

### Purpose
Implement the full normalized schema from Data Model Suggestion 1 as SQLAlchemy models with Alembic migrations, plus Pydantic schemas and repository helpers. This is the backbone every feature reads and writes. No business logic yet — just persisted, validated, queryable entities.

### Tasks

#### 2.1 — Core ORM models & migrations
**What**: Implement all tables from Data Model 1 as SQLAlchemy models, generate migrations.

**Design**: Implement these tables exactly per `data-model-suggestion-1.md`:
`users`, `households`, `household_members`, `foods`, `recipes`, `recipe_ingredients`, `pantry_items`, `meal_plans`, `meal_plan_entries`, `grocery_lists`, `grocery_list_items`, `recipe_ratings`, `ai_suggestions`, `audit_log` (range-partitioned by `created_at`).
- Use `Mapped[...]` typed columns; `TEXT[]` via `ARRAY(Text)`; `JSONB`; `CheckConstraint`s mirroring the SQL `CHECK` clauses; all GIN/partial indexes from the DDL.
- Enum-like CHECK values mirrored as Python `StrEnum`s in `schemas/enums.py` for reuse.

**Testing**:
- `Integration: alembic upgrade creates all 14 tables + indexes (introspect pg_indexes)`.
- `Integration: insert food with invalid source → IntegrityError (CHECK)`.
- `Integration: GIN index on foods.allergens supports array containment query`.
- `Integration: recipe with parent_recipe_id self-reference persists (versioning)`.

#### 2.2 — Pydantic schemas (DTOs)
**What**: Request/response and internal DTOs for every entity.

**Design**: For each entity a `Create`, `Update` (all-optional), and `Read` model. Shared `NutrientProfile` model (calories + 24 nutrients from the `foods` columns) reused by foods, recipes (per serving), and daily rollups. Pydantic validators enforce: allergen/dietary values come from controlled enums; quantities ≥ 0; `end_date >= start_date` for plans.

**Testing**:
- `Unit: RecipeCreate with negative servings → ValidationError`.
- `Unit: MealPlanCreate end_date < start_date → ValidationError`.
- `Unit: NutrientProfile round-trips to/from foods row`.

#### 2.3 — Audit logging hook
**What**: Centralised write of `audit_log` rows on entity mutations.

**Design**: A service-layer helper `record_audit(session, actor_type, action, entity_type, entity_id, changes)` called from mutating services. `actor_type ∈ {user, system, ai, delivery_api}`. Partition management migration creates monthly partitions; a Celery beat task pre-creates next month's partition.

**Testing**:
- `Integration: creating a recipe writes one audit_log row with changes_json diff`.
- `Integration: audit row lands in correct monthly partition`.

---

## Phase 3: Authentication, Users & Households

### Purpose
Implement identity and the household model — the unit that owns pantry, plans, and grocery lists. Multi-member households with per-member dietary preferences/allergens are the substrate for later conflict-resolved planning. After this phase users can register, log in, manage their profile, and build a household.

### Tasks

#### 3.1 — Auth service (OIDC + JWT + email/password)
**What**: Registration, login, token issue/refresh, OIDC (Google/Apple) sign-in.

**Design**:
- Email/password with Argon2 (`passlib`). Access JWT (RFC 7519, 30 min) + refresh token (rotating, stored hashed in `refresh_tokens` table — add to schema). PKCE-ready authorization-code flow for OIDC providers; verify ID token signature against provider JWKS.
- Endpoints: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/oidc/{provider}/callback`, `POST /auth/logout`.
- `deps.get_current_user()` decodes/validates JWT → `User`.

**Testing**:
- `Unit: password hashed with argon2; verify round-trips`.
- `Integration: register → login → access protected route 200`.
- `Integration: expired access token → 401 problem+json`.
- `Integration (mocked JWKS): OIDC callback with valid ID token → user created/linked`.
- `Integration: refresh token reuse after rotation → 401 (replay detection)`.

#### 3.2 — User profile & preferences
**What**: CRUD for the user's dietary preferences, targets, budget, locale.

**Design**: `GET/PATCH /users/me`. Maps to `users` columns (`calorie_target`, macro targets, `dietary_preferences[]`, `allergens[]`, `excluded_ingredients[]`, `preferred_cuisines[]`, `cooking_skill`, `max_cooking_minutes`, `budget_weekly_cents`, `country_code` (ISO 3166-1 alpha-2), `currency`). Enum validation on dietary/allergen arrays.

**Testing**:
- `Integration: PATCH /users/me sets allergens=['peanut'] → persisted, returned`.
- `Unit: invalid country_code → 422`.

#### 3.3 — Households & members + authorization
**What**: Household creation, membership, per-member profiles, and object-level authz.

**Design**:
- Endpoints under `/households`: create, list mine, add/update/remove members, set active household.
- `household_members` carry their own `dietary_preferences[]`, `allergens[]`, `is_picky_eater`, `picky_notes`, `role`, `calorie_target`.
- **OWASP API#1 (BOLA) guard**: `deps.require_household_member(household_id)` enforces the current user belongs to the household on every household-scoped route.
- `household_service.aggregate_constraints(household_id)` → union of allergens, intersection-aware dietary set, merged excluded ingredients — consumed by the planner in Phase 6.

**Testing**:
- `Integration: user A cannot read user B's household → 403 (BOLA)`.
- `Unit: aggregate_constraints with [vegan member, peanut-allergy member] → allergens={peanut}, must-be-vegan=True`.
- `Integration: remove last admin member → 409 ConflictError`.

---

## Phase 4: Foods, Nutrition Data & USDA/Open Food Facts Ingestion

### Purpose
Populate and serve the `foods` reference table — the nutritional ground truth for every recipe and plan. Integrate USDA FoodData Central (primary, CC0) and Open Food Facts (barcodes) behind adapters, with caching and rate-limit handling. After this phase any ingredient can be resolved to lab-verified nutrients.

### Tasks

#### 4.1 — Nutrition math module (pure, no I/O)
**What**: Deterministic nutrient aggregation and unit conversion.

**Design**:
- `nutrition/units.py`: convert ingredient quantities to grams given a food's `serving_size_g` and common units (g, kg, oz, lb, ml, l, cup, tbsp, tsp, each). Density table for volume↔mass of common foods; fall back to `ExternalServiceError`/flag when unknown.
- `nutrition/aggregate.py`: `sum_nutrients(items: list[tuple[Food, grams]]) -> NutrientProfile`; `per_serving(profile, servings)`.
- `nutrition/rda.py`: reference daily values keyed by age/sex for micronutrient gap analysis.

**Testing**:
- `Unit: 2 cups flour → grams via density table → expected calories`.
- `Unit: sum_nutrients across 3 foods → exact macro/micro totals`.
- `Unit: unknown unit → raises with clear message`.

#### 4.2 — USDA FoodData Central adapter
**What**: Search and fetch foods from USDA FDC, map to `foods` rows.

**Design**:
- `integrations/usda.py`: `search(query) -> list[FoodHit]`, `get_food(fdc_id) -> Food`. Maps FDC nutrient IDs → our 24 nutrient columns. API key auth; Redis cache keyed by `fdc_id` (TTL 30d); **rate-limit guard** respecting 1,000 req/hr/IP using a Redis token bucket; on 429 → `RateLimitError`, Celery retry with backoff.
- `source='usda_fdc'`, `is_verified=True` for Foundation/SR Legacy.

**Testing**:
- `Integration (cassette): search 'banana' → ≥1 hit, mapped nutrients within tolerance`.
- `Unit: FDC payload → Food mapping covers all 24 nutrient columns`.
- `Integration: 1001st call within the hour → RateLimitError, no HTTP call`.

#### 4.3 — Open Food Facts adapter & barcode resolution
**What**: Resolve GS1 GTIN barcodes to branded foods.

**Design**: `integrations/open_food_facts.py`: `lookup_barcode(gtin) -> Food | None`. Parse/validate GTIN (EAN-13/UPC-A checksum). `source='open_food_facts'`, stores `off_barcode`, `gtin`, allergens from OFF tags. Cache by GTIN.

**Testing**:
- `Unit: EAN-13 checksum validation accepts valid / rejects invalid`.
- `Integration (cassette): known barcode → Food with allergens populated`.
- `Integration: unknown barcode → None (not an error)`.

#### 4.4 — Foods API & local search
**What**: REST endpoints to search/create foods.

**Design**: `GET /foods?q=` (Postgres `to_tsvector` GIN search over local `foods`, transparently backfilling from USDA on miss via Celery), `GET /foods/{id}`, `POST /foods` (user-created, `source='user_created'`), `GET /foods/barcode/{gtin}`.

**Testing**:
- `Integration: search miss locally triggers USDA backfill task, second search hits cache`.
- `Integration: POST user food → source=user_created, is_verified=False`.

---

## Phase 5: Recipes — Storage, Import & Extraction

### Purpose
Implement the recipe library: manual entry, Schema.org JSON-LD URL import, Cooklang import/export, and LLM-powered extraction from plain text and social media (TikTok/Instagram/YouTube). Ingredients are linked to `foods` so recipes carry computed nutrition. This is the content layer the planner draws from.

### Tasks

#### 5.1 — Recipe CRUD, ingredient linking & nutrition computation
**What**: Create/read/update/version recipes; link ingredients to foods; compute per-serving nutrition.

**Design**:
- Endpoints: `POST/GET/PATCH /recipes`, `GET /recipes/{id}`, `POST /recipes/{id}/version` (creates child with `parent_recipe_id`, `version+1`).
- On save, `recipe_service.compute_nutrition(recipe)` resolves each `recipe_ingredient.food_id` (auto-matching by name search when absent), converts quantities to grams, calls `nutrition.aggregate`, divides by `servings`, and writes `calories_per_serving` + macro columns.
- `dietary_tags` / `allergen_free` auto-derived from linked foods' allergens (recompute on edit).

**Testing**:
- `Integration: create recipe with 3 linked foods → calories_per_serving computed correctly`.
- `Integration: version a recipe → new row, parent link, original unchanged`.
- `Unit: allergen_free derivation excludes 'peanut' when an ingredient food has peanut allergen`.

#### 5.2 — Schema.org JSON-LD & Cooklang import/export
**What**: Import recipes from any URL with Recipe JSON-LD; import/export Cooklang.

**Design**:
- `integrations/importers/jsonld.py`: fetch URL, extract `<script type="application/ld+json">`, parse `schema.org/Recipe`, map to `RecipeCreate` (`recipeIngredient`, `recipeInstructions`, `prepTime`/`cookTime` ISO-8601 durations, `nutrition`). `source_type='url_import'`.
- `integrations/importers/cooklang.py`: parse Cooklang (ingredients `@flour{200%g}`, cookware, timers) → `RecipeCreate`; export any recipe → Cooklang text stored in `cooklang_source`. Use the MIT-licensed Python Cooklang parser.
- Runs as a Celery task; endpoint `POST /recipes/import {url|cooklang}` returns a job id; `GET /recipes/import/{job_id}` polls status.

**Testing**:
- `Fixture: sample JSON-LD page → RecipeCreate with N ingredients, instructions, times`.
- `Fixture: round-trip recipe → Cooklang → recipe preserves ingredients/quantities`.
- `Integration: import URL with no JSON-LD → falls through to LLM extractor (5.3)`.

#### 5.3 — LLM recipe extraction (text & social media)
**What**: Extract structured recipes from unstructured text and social posts (TikTok/Instagram/YouTube).

**Design**:
- `ai/recipe_extractor.py`: `extract(source: ExtractInput) -> RecipeCreate`. For social URLs, `integrations/importers/social.py` fetches transcript/caption/description (yt-dlp for video transcripts; oEmbed/caption for IG/TikTok), then the LLM converts to structured recipe via JSON-mode validated against `RecipeCreate`.
- Prompt template (`ai/prompts/extract_recipe.md`): system role = "extract a structured recipe; output only valid JSON matching the schema; infer quantities/units; flag uncertainty in `notes`"; user = source text + JSON schema.
- `source_type='social_media'`, `source_platform` set; failures (no recipe found) → `notes` + 422.

**Testing**:
- `Unit (mocked LLM): caption text → RecipeCreate with ingredients + steps`.
- `Integration (cassette + mocked LLM): TikTok URL → transcript fetched → recipe extracted`.
- `Unit: LLM returns invalid JSON → retried once, then ExternalServiceError`.

#### 5.4 — Recipe search, ratings & public library
**What**: Search/browse recipes; rate recipes; public sharing.

**Design**: `GET /recipes/search?q=&cuisine=&dietary=&max_time=&allergen_free=` over GIN indexes; `POST /recipes/{id}/ratings` (unique per user/recipe, updates `avg_rating`/`ratings_count` via trigger or service); `GET /recipes/public?sort=rating`. `is_public` gate on read.

**Testing**:
- `Integration: filter dietary=['vegan'] & allergen_free=['peanut'] → only matching recipes`.
- `Integration: second rating by same user → updates, not duplicates (UNIQUE)`.
- `Integration: private recipe not in /recipes/public`.

---

## Phase 6: AI Meal Plan Generation (Core Value Proposition)

### Purpose
The heart of the product. Generate a weekly meal plan that simultaneously satisfies calorie/macro targets, household dietary constraints and allergens, pantry inventory (prefer expiring items), cooking-time and skill limits, and budget. This phase delivers the differentiator no incumbent does dynamically.

### Tasks

#### 6.1 — LLM provider abstraction
**What**: A provider-agnostic LLM client with structured output, retries, caching, and token accounting.

**Design**:
```python
class LLMProvider(Protocol):
    async def complete_structured(
        self, *, system: str, user: str, schema: type[BaseModelT],
        cache_key: str | None = None, max_tokens: int = 4096,
    ) -> tuple[BaseModelT, Usage]: ...
```
Anthropic impl uses tool-use/JSON mode + **prompt caching** on the (large, stable) system prompt + food/constraint context. Records `llm_model` and `tokens_used` to `ai_suggestions`. OpenAI impl as fallback. Exponential-backoff retries on transient/429.

**Testing**:
- `Unit (mocked transport): structured completion → validated Pydantic + Usage`.
- `Unit: invalid model output → one retry → success`.
- `Unit: cache_key set → cache-control sent on system block`.

#### 6.2 — Plan generation engine
**What**: Generate a `MealPlan` + `meal_plan_entries` from constraints + candidate recipes + pantry.

**Design**:
- `plan_service.generate(user, household, start_date, days, slots, prompt) -> MealPlan`:
  1. Gather constraints: user targets + `household_service.aggregate_constraints` (allergens excluded hard; dietary tags required).
  2. Pull candidate recipes (user's library + public, filtered by dietary/allergen/time/skill) → compact recipe summaries.
  3. Pull pantry inventory with `days_until_expiry` (expiring-soon flagged) for the household.
  4. `ai/plan_generator.py` builds the prompt (template `plan_generate.md`) and calls `complete_structured` with a `GeneratedPlan` schema: per-day, per-slot recipe selections + servings + leftover assignments + a per-day rationale.
  5. Validate: every chosen recipe id exists and passes allergen filter (hard reject + regenerate the offending day if violated); compute daily nutrition vs targets, attach to `meal_plans.total_calories`/`total_cost_cents`.
  6. Persist plan + entries (`is_leftover`/`leftover_from_id` honoured); store the request as an `ai_suggestions` row (`suggestion_type='meal_plan'`).
- Endpoint: `POST /plans/generate` (async Celery job) → job id → `GET /plans/{id}`.
- **Hard vs soft constraints**: allergens & dietary = hard (never violated, post-validated in code); budget, calories, time, pantry-use, variety = soft (optimised by the LLM, scored).

**Prompt template structure** (`plan_generate.md`):
- System: role, hard-constraint rules (NEVER include an allergen for any household member), output schema, instruction to prefer expiring pantry items and minimise grocery cost.
- User: household profiles JSON, nutritional targets, candidate recipes (id/title/nutrition/time/tags), pantry snapshot with expiry, free-text user prompt, date range/slots.

**Testing**:
- `Unit (mocked LLM): generate 7-day plan → 21 entries, all recipe ids valid`.
- `Unit: LLM selects an allergen-containing recipe → code rejects, regenerates that day, final plan allergen-clean`.
- `Integration: plan for household {vegan, peanut-allergy} → no animal products, no peanut`.
- `Unit: expiring pantry tomato present → planner-selected recipes reference it (rationale cites it)`.
- `Integration: total_calories within ±10% of summed targets`.

#### 6.3 — Single-meal regeneration & NL adjustment
**What**: Regenerate one slot without rebuilding the week; apply natural-language plan edits.

**Design**:
- `POST /plans/{id}/entries/{entry_id}/regenerate` → swaps one recipe respecting same constraints + variety (avoid repeating week's recipes).
- `ai/adjuster.py` + `POST /plans/{id}/adjust {instruction}`: e.g. "make this week budget-friendly", "remove eggplant", "more protein". LLM proposes a diff (entries to replace), code validates and applies. Records `ai_suggestions` (`ingredient_swap`/`budget_optimization`).

**Testing**:
- `Integration: regenerate dinner Tue → only that entry changes, others identical`.
- `Unit (mocked LLM): adjust 'remove eggplant' → entries with eggplant replaced, others kept`.
- `Integration: 'make budget-friendly' → new total_cost_cents < original`.

#### 6.4 — Ingredient substitution
**What**: Suggest nutrition-preserving swaps for disliked/out-of-stock ingredients.

**Design**: `POST /recipes/{id}/substitute {ingredient, reason}` → LLM proposes swaps preserving macros & dietary tags; returns ranked alternatives with nutrient deltas computed in code (`nutrition.aggregate`).

**Testing**:
- `Unit (mocked LLM): substitute butter (vegan) → suggestions all vegan, macro delta reported`.

---

## Phase 7: Pantry Management & Smart Grocery Lists

### Purpose
Close the pantry-to-plan loop. Track inventory with expiry, deduct on-hand quantities from grocery lists, and auto-generate aisle-sorted, de-duplicated lists from the active plan. Add waste-reduction surfacing (expiring items) consumed by the planner in Phase 6.

### Tasks

#### 7.1 — Pantry CRUD, barcode entry & expiry
**What**: Manage household pantry items; add by barcode; surface expiring items.

**Design**: `/households/{id}/pantry` CRUD mapped to `pantry_items` (`quantity`, `unit`, `location`, `expiry_date`, `is_staple`, `is_low`, `barcode`). `POST /pantry/scan {gtin}` resolves via Open Food Facts (4.3) → prefilled item. `GET /pantry/expiring?days=3` (uses `idx_pantry_expiry`).

**Testing**:
- `Integration: scan known barcode → pantry item prefilled with food + allergens`.
- `Integration: GET /pantry/expiring?days=3 → only items expiring within 3 days, sorted`.

#### 7.2 — Grocery list generation with pantry deduction
**What**: Generate a grocery list from a plan, aggregating ingredients, deducting pantry, sorting by aisle.

**Design**:
- `grocery_service.generate_from_plan(plan_id) -> GroceryList`:
  1. Sum `recipe_ingredients.quantity * entry.servings / recipe.servings` across all entries, grouped by `food_id`/name+unit (the pantry-deduction query in data-model-suggestion-1).
  2. Subtract pantry on-hand (`GREATEST(needed - on_hand, 0)`), set `is_pantry_deducted` where fully covered.
  3. Assign `aisle`/`category` from food category → aisle map; sort.
  4. Persist `grocery_lists` + `grocery_list_items`.
- Endpoints: `POST /plans/{id}/grocery-list`, `GET/PATCH /grocery-lists/{id}` (check items, edit), staples auto-added from `is_staple` pantry items running low.

**Testing**:
- `Unit: 2 recipes each needing 200g onion → single 400g line item`.
- `Integration: pantry has 300g flour, plan needs 500g → to_buy 200g; needs 250g flour → item is_pantry_deducted=True`.
- `Integration: items grouped/sorted by aisle`.

#### 7.3 — Nutrition dashboard
**What**: Per-meal and per-day macro/micro rollups with goal tracking.

**Design**: `GET /plans/{id}/nutrition` returns per-day `NutrientProfile` totals and vs-target deltas (calories + 24 nutrients), and `nutrition_service.find_gaps()` flags micronutrients below RDA across the week (feeds `nutritional_gap` AI suggestions).

**Testing**:
- `Integration: daily totals equal sum of entries' per-serving × servings`.
- `Unit: week low in iron vs RDA → gap flagged for iron`.

---

## Phase 8: Grocery Delivery Integration

### Purpose
Turn a grocery list into a real order via Instacart and Kroger (the two with self-serve public APIs per standards.md), with OAuth 2.0 + PKCE user authorisation and live pricing for budget-aware planning. Built behind a provider interface so Walmart/Amazon Fresh can be added later.

### Tasks

#### 8.1 — Delivery provider interface & OAuth
**What**: Abstract delivery provider; connect user accounts via OAuth 2.0/PKCE.

**Design**:
```python
class DeliveryProvider(Protocol):
    async def match_products(self, items: list[GroceryItem], store_id: str) -> list[ProductMatch]: ...
    async def create_cart(self, token: OAuthToken, matches: list[ProductMatch]) -> CartRef: ...
    async def get_prices(self, gtins: list[str], store_id: str) -> dict[str, int]: ...
```
OAuth tokens stored encrypted (per-user, per-provider) in a `delivery_connections` table (add to schema). Endpoints: `GET /delivery/{provider}/connect` (PKCE start), `/callback`.

**Testing**:
- `Integration (mocked): PKCE flow stores encrypted token`.
- `Unit: token persisted encrypted, decrypts on use`.

#### 8.2 — Kroger & Instacart adapters
**What**: Implement product matching, pricing, and cart creation.

**Design**: `integrations/delivery/kroger.py` (client-credentials for product/price search; auth-code+PKCE for cart) and `instacart.py`. `POST /grocery-lists/{id}/order {provider, store_id}` matches items → products, writes `estimated_price_cents`/`product_url`/`store` back to items, creates cart, sets `grocery_lists.delivery_provider`/`delivery_order_id`.

**Testing**:
- `Integration (cassette): Kroger product search for 'milk' → matches with prices`.
- `Integration (mocked): order flow → list status='ordered', delivery_order_id set`.
- `Unit: unmatched item flagged, does not abort the order`.

#### 8.3 — Live pricing → budget-aware planning
**What**: Feed live prices back into plan cost and budget optimisation.

**Design**: `get_prices` populates recipe `estimated_cost_cents` and plan `total_cost_cents`; the planner's budget soft-constraint (6.2) and "make budget-friendly" adjustment (6.3) use these. Prices cached per store (TTL 6h).

**Testing**:
- `Integration: plan cost recomputed from live Kroger prices`.
- `Unit: 'make budget-friendly' uses cached live prices, lowers cost`.

---

## Phase 9: Web Client

### Purpose
Deliver the user-facing web app: onboarding, recipe library, the weekly plan dashboard (the primary view), grocery list, pantry, and nutrition dashboard — consuming the REST API via a generated TypeScript client.

### Tasks

#### 9.1 — App shell, auth & generated client
**What**: Next.js app with auth, layout, and an OpenAPI-generated typed client.

**Design**: Generate `web/src/lib/api/` from the backend's `/openapi.json` (openapi-typescript). OIDC + email/password login; JWT in httpOnly cookie; protected layout. shadcn/ui + Tailwind.

**Testing**:
- `E2E (Playwright): login → dashboard renders`.
- `Build: openapi-typescript generates without type errors`.

#### 9.2 — Plan dashboard, recipes, pantry, grocery, nutrition views
**What**: The core screens.

**Design**: Weekly calendar grid (per-slot cards, regenerate/swap buttons), "Generate plan" with NL prompt box, recipe library + import dialog (URL/social/Cooklang), pantry table with expiry highlighting + barcode-scan via browser camera, grocery list with aisle grouping + check-off + "Order" button, nutrition dashboard with daily charts and gap flags.

**Testing**:
- `E2E: generate plan → 7-day grid populates`.
- `E2E: import recipe URL → appears in library`.
- `E2E: generate grocery list → aisle-grouped, check item persists`.

---

## Phase 10: MCP Server (AI-Agent Interface)

### Purpose
Expose the platform to AI agents (Claude/GPT/Gemini) as MCP tools — the first-mover differentiator from standards.md. Reuses the Phase 3–8 service layer; no business logic duplicated.

### Tasks

#### 10.1 — MCP server & tools
**What**: JSON-RPC 2.0 MCP server (stdio + HTTP/SSE) wrapping core services.

**Design**: Tools delegating to services, scoped to an authenticated user/household via a bearer token:
`search_recipes`, `import_recipe`, `generate_meal_plan`, `adjust_plan`, `get_pantry`, `add_pantry_item`, `generate_grocery_list`, `get_nutrition_summary`. Each tool has a JSON Schema input/output. Auth via token mapped to a user; all household-scoped authz reused.

**Testing**:
- `Integration: MCP client lists tools → all 8 present with schemas`.
- `Integration: call generate_meal_plan → same result as REST endpoint`.
- `Integration: tool call without valid token → JSON-RPC auth error`.

---

## Phase 11: Cooking Feedback Loop & Analytics

### Purpose
Add the post-cooking feedback loop and cross-week analytics (the underserved opportunities from features.md and the temporal strengths of Data Model 3). Marking a meal cooked deducts pantry, records an immutable `cooking_event`, and feeds preference/nutrition learning back into future plans.

### Tasks

#### 11.1 — Cooking events & pantry deduction on cook
**What**: Mark entries cooked; deduct pantry; record events.

**Design**: Add append-only `cooking_events` table (`meal_plan_entry_id`, `recipe_id`, `household_id`, `cooked_at`, `servings`, `was_substituted`, `notes`, `nutrient_snapshot JSONB`). `POST /plans/{id}/entries/{entry_id}/cook` sets `is_cooked`/`cooked_at`, deducts the recipe's ingredient quantities from `pantry_items`, writes a `cooking_event` + `audit_log`.

**Testing**:
- `Integration: cook a recipe needing 200g rice → pantry rice reduced by 200g, cooking_event written`.
- `Integration: cook with substitution flag → was_substituted=True recorded`.

#### 11.2 — Preference learning & continuity analytics
**What**: Use ratings + cooking history to bias future plans; trend dashboards.

**Design**: `analytics_service` aggregates cooking events: cooked-vs-planned divergence, recurring high-rated recipes, weekly grocery spend trend, nutritional continuity (rolling micronutrient adequacy). The planner (6.2) receives a "preference signal" summary (top recipes, avoided ingredients inferred from skips) in its prompt. `GET /analytics/{household_id}` exposes trends.

**Testing**:
- `Unit: recipe rated 5★ & cooked 3× → appears in preference signal`.
- `Unit: recipe planned but never cooked 3 weeks → demoted/flagged`.
- `Integration: spend-trend endpoint returns weekly totals from cooking/order events`.

---

## Phase 12: Hardening, Compliance & Release

### Purpose
Production-readiness: security hardening (OWASP API Top 10, MASVS-aligned API controls), GDPR/FTC data-rights, observability, rate limiting, and packaged self-host release.

### Tasks

#### 12.1 — Security hardening
**What**: Apply OWASP API Top 10 controls and per-route authorization audit.

**Design**: Systematic BOLA review (every household/plan/recipe route checks ownership), output-schema filtering to prevent excessive data exposure, per-user/IP rate limiting (Redis token bucket) on auth + LLM + import endpoints, secret management via env, dependency scanning in CI. RFC 7807 errors everywhere.

**Testing**:
- `Integration: cross-tenant access attempts on every scoped route → 403`.
- `Integration: brute-force login → rate-limited 429 after threshold`.
- `Security: CI dependency/SAST scan passes`.

#### 12.2 — GDPR/FTC data rights & privacy
**What**: Consent, export, and erasure for sensitive dietary/health data (GDPR Art. 9).

**Design**: `GET /users/me/export` (machine-readable JSON-LD bundle of recipes/plans/pantry — also serves data portability), `DELETE /users/me` (cascading erasure + audit), consent flags on registration. FTC Health Breach awareness documented in runbook.

**Testing**:
- `Integration: export returns complete user data bundle`.
- `Integration: delete account → all owned rows removed/anonymised, audit recorded`.

#### 12.3 — Observability & self-host release
**What**: Tracing/metrics/logging and a one-command self-host bundle.

**Design**: OpenTelemetry traces across LLM/external calls, Sentry error capture, structured JSON logs. Finalise `docker-compose.yml` (api, worker, beat, postgres, redis, web) with `.env.example`, seed script (USDA staples), and README quickstart. Healthchecks + restart policies.

**Testing**:
- `E2E: fresh `docker compose up` + seed → register, import recipe, generate plan, generate grocery list (full happy path)`.
- `Integration: a request emits a trace spanning API → LLM → DB`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Skeleton        ─── required by everything
   │
Phase 2: Data Model & Schema          ─── requires 1
   │
Phase 3: Auth, Users & Households     ─── requires 2
   │
Phase 4: Foods & Nutrition Ingestion  ─── requires 2   ┐ (3 and 4 can parallel)
   │                                                    │
Phase 5: Recipes (import/extract)     ─── requires 4    ┘
   │
Phase 6: AI Meal Plan Generation      ─── requires 3,4,5   (CORE VALUE)
   │
   ├── Phase 7: Pantry & Grocery Lists ─── requires 6
   │      │
   │      └── Phase 8: Delivery Integration ─── requires 7
   │
   ├── Phase 9: Web Client            ─── requires 3,5,6,7 (can parallel with 8,10)
   │
   └── Phase 10: MCP Server           ─── requires 6,7   (can parallel with 8,9)
          │
Phase 11: Feedback Loop & Analytics   ─── requires 7 (and 6)
   │
Phase 12: Hardening & Release         ─── requires all
```

**Parallelism opportunities:**
- Phases 3 and 4 can be developed concurrently once Phase 2 lands.
- After Phase 7, Phases 8 (delivery), 9 (web), and 10 (MCP) can proceed in parallel.
- Phase 11 can begin once Phase 7 is in place, alongside 8/9/10.

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests pass (`pytest`), including the phase's named scenarios.
3. `ruff check` and `ruff format --check` pass.
4. `mypy --strict` passes for new/changed modules.
5. `docker build` succeeds; affected compose services start healthy.
6. New Alembic migration(s) created and `upgrade head` / `downgrade` verified.
7. New REST endpoints appear in the auto-generated OpenAPI 3.1 spec with request/response schemas.
8. New config options added to `.env.example` and documented in the README.
9. External-API interactions are cassette/mock-backed in CI; real-dependency tests marked optional.
10. The phase's feature works end-to-end against the running stack (manual or Playwright check where UI is involved).
11. Audit-log entries written for new mutating operations.
12. Standards touched in the phase are honoured (e.g., RFC 7807 errors, OpenAPI 3.1, Schema.org/Cooklang formats, OAuth 2.0/PKCE, OWASP authz checks).
