# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Recipe & Meal Planning · Created: 2026-05-25

## Philosophy

Every concept in the meal planning domain — users, households, recipes, ingredients, pantry items, meal plans, grocery lists, nutrition data — is a first-class table with foreign key relationships and indexed columns. The schema enforces referential integrity at the database level: a meal plan entry references a recipe, which references ingredients, which reference foods with nutritional data. Cross-entity queries (nutritional totals across a day's meals, pantry deductions from a grocery list, budget rollups from live pricing) are standard JOINs.

Meal planning sits at the intersection of three data-intensive domains: food science (nutrition databases with 80+ nutrient columns), logistics (pantry inventory, grocery lists, delivery orders), and social content (recipes with versioned instructions, photos, and ratings). A normalized schema handles this naturally — the foods reference table carries USDA FoodData Central identifiers and lab-verified nutrients, the pantry table tracks quantities and expiry dates independently of recipes, and the recipe table supports import from Schema.org JSON-LD, Cooklang, and social media sources. Each domain can evolve independently.

The trade-off is query complexity for dashboard views: the weekly meal plan with nutritional rollups requires joining meal_plan_entries → recipes → recipe_ingredients → foods. But for a platform where nutritional accuracy, pantry-aware grocery list deduction, multi-household conflict resolution, and budget-aware planning from live pricing are core requirements, normalized tables provide the query flexibility that embedded documents cannot.

**Best for:** Teams building a production meal planning platform where nutritional accuracy, pantry-to-plan pipeline, multi-household dietary conflict resolution, grocery delivery integration, and cross-entity analytics are priorities.

**Trade-offs:**
- Pro: Full referential integrity — recipe ingredients always reference valid foods
- Pro: Nutritional queries (daily totals, weekly trends, micronutrient gaps) are standard aggregations
- Pro: Pantry deduction from grocery lists is a set operation on relational tables
- Pro: Multi-household profiles with conflicting restrictions queryable via JOINs
- Pro: Recipe versioning and import source tracking are first-class
- Con: 16 tables — more complex schema and migrations
- Con: Weekly meal plan dashboard requires multi-table JOINs
- Con: Pantry updates on every cook event require transactional consistency
- Con: Recipe import must decompose unstructured content into normalized rows

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| USDA FoodData Central | `foods.fdc_id` links to USDA nutrition data; nutrient columns match FDC schema |
| Open Food Facts | `foods.off_barcode` for barcode-scanned product lookup |
| GS1 GTIN | `pantry_items.barcode` and `foods.gtin` for barcode scanning |
| Schema.org Recipe | Recipe columns map to Schema.org properties; import/export in JSON-LD |
| Cooklang | `recipes.cooklang_source` stores Cooklang-formatted recipe text |
| ISO 22000 | Allergen metadata on foods and recipes follows food safety labelling requirements |
| ISO 3166-1 | `users.country_code` for regional food database and delivery scoping |
| OpenAPI 3.1 | REST API documented in OpenAPI |
| JSON Schema 2020-12 | Recipe and nutrition payload validation |
| OAuth 2.0 / OIDC | User auth; grocery delivery API authorisation |
| OWASP MASVS 2.0 | Mobile security baseline |
| GDPR | Dietary data as sensitive personal data (Article 9) |
| MCP | AI assistant integration for conversational meal planning |

---

## Users

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT UNIQUE NOT NULL,
    display_name        TEXT NOT NULL,
    username            TEXT UNIQUE NOT NULL,
    avatar_url          TEXT,
    auth_provider       TEXT NOT NULL CHECK (auth_provider IN (
                            'email_password','google','apple'
                        )),
    timezone            TEXT NOT NULL DEFAULT 'America/New_York',
    locale              TEXT NOT NULL DEFAULT 'en-US',
    country_code        TEXT NOT NULL DEFAULT 'US',
    currency            TEXT NOT NULL DEFAULT 'USD',
    calorie_target      INTEGER,
    protein_target_g    NUMERIC(5,1),
    carb_target_g       NUMERIC(5,1),
    fat_target_g        NUMERIC(5,1),
    dietary_preferences TEXT[] NOT NULL DEFAULT '{}',
    allergens           TEXT[] NOT NULL DEFAULT '{}',
    excluded_ingredients TEXT[] NOT NULL DEFAULT '{}',
    preferred_cuisines  TEXT[] NOT NULL DEFAULT '{}',
    cooking_skill       TEXT CHECK (cooking_skill IN (
                            'beginner','intermediate','advanced'
                        )),
    max_cooking_minutes INTEGER,
    budget_weekly_cents BIGINT,
    mcp_enabled         BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_users_username ON users (username);
```

---

## Households

```sql
CREATE TABLE households (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                TEXT NOT NULL,
    created_by          UUID NOT NULL REFERENCES users(id),
    default_servings    INTEGER NOT NULL DEFAULT 2,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE household_members (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    household_id        UUID NOT NULL REFERENCES households(id),
    user_id             UUID REFERENCES users(id),
    name                TEXT NOT NULL,
    role                TEXT NOT NULL CHECK (role IN (
                            'adult','child','guest'
                        )) DEFAULT 'adult',
    age_years           INTEGER,
    calorie_target      INTEGER,
    dietary_preferences TEXT[] NOT NULL DEFAULT '{}',
    allergens           TEXT[] NOT NULL DEFAULT '{}',
    excluded_ingredients TEXT[] NOT NULL DEFAULT '{}',
    is_picky_eater      BOOLEAN NOT NULL DEFAULT FALSE,
    picky_notes         TEXT,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_hm_household ON household_members (household_id);
CREATE INDEX idx_hm_user ON household_members (user_id) WHERE user_id IS NOT NULL;
```

---

## Foods (Reference Data)

```sql
CREATE TABLE foods (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                TEXT NOT NULL,
    brand               TEXT,
    gtin                TEXT,
    fdc_id              INTEGER,
    off_barcode         TEXT,
    category            TEXT,
    serving_size_g      NUMERIC(7,1),
    serving_description TEXT,
    calories_kcal       NUMERIC(7,1),
    protein_g           NUMERIC(7,2),
    total_fat_g         NUMERIC(7,2),
    saturated_fat_g     NUMERIC(7,2),
    trans_fat_g         NUMERIC(7,2),
    cholesterol_mg      NUMERIC(7,2),
    total_carbs_g       NUMERIC(7,2),
    dietary_fiber_g     NUMERIC(7,2),
    total_sugars_g      NUMERIC(7,2),
    added_sugars_g      NUMERIC(7,2),
    sodium_mg           NUMERIC(7,2),
    potassium_mg        NUMERIC(7,2),
    calcium_mg          NUMERIC(7,2),
    iron_mg             NUMERIC(7,2),
    vitamin_a_mcg       NUMERIC(7,2),
    vitamin_c_mg        NUMERIC(7,2),
    vitamin_d_mcg       NUMERIC(7,2),
    vitamin_b12_mcg     NUMERIC(7,3),
    folate_mcg          NUMERIC(7,2),
    magnesium_mg        NUMERIC(7,2),
    zinc_mg             NUMERIC(7,2),
    omega3_mg           NUMERIC(7,2),
    allergens           TEXT[] NOT NULL DEFAULT '{}',
    is_verified         BOOLEAN NOT NULL DEFAULT FALSE,
    source              TEXT NOT NULL CHECK (source IN (
                            'usda_fdc','open_food_facts','edamam',
                            'fatsecret','user_created','ai_estimated'
                        )),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_foods_fdc ON foods (fdc_id) WHERE fdc_id IS NOT NULL;
CREATE INDEX idx_foods_gtin ON foods (gtin) WHERE gtin IS NOT NULL;
CREATE INDEX idx_foods_off ON foods (off_barcode) WHERE off_barcode IS NOT NULL;
CREATE INDEX idx_foods_name ON foods USING GIN (to_tsvector('english', name));
CREATE INDEX idx_foods_allergens ON foods USING GIN (allergens);
```

---

## Recipes

```sql
CREATE TABLE recipes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    title               TEXT NOT NULL,
    description         TEXT,
    source_type         TEXT NOT NULL CHECK (source_type IN (
                            'manual','url_import','social_media',
                            'cooklang','ai_generated','shared'
                        )),
    source_url          TEXT,
    source_platform     TEXT CHECK (source_platform IN (
                            'tiktok','instagram','youtube','pinterest',
                            'facebook','reddit','website','other'
                        )),
    cooklang_source     TEXT,
    cuisine             TEXT,
    meal_type           TEXT[] NOT NULL DEFAULT '{}',
    dietary_tags        TEXT[] NOT NULL DEFAULT '{}',
    allergen_free       TEXT[] NOT NULL DEFAULT '{}',
    prep_time_minutes   INTEGER,
    cook_time_minutes   INTEGER,
    total_time_minutes  INTEGER,
    servings            INTEGER NOT NULL DEFAULT 4,
    difficulty          TEXT CHECK (difficulty IN (
                            'easy','medium','hard'
                        )),
    instructions        TEXT[],
    cover_photo_url     TEXT,
    calories_per_serving NUMERIC(7,1),
    protein_per_serving NUMERIC(7,2),
    carbs_per_serving   NUMERIC(7,2),
    fat_per_serving     NUMERIC(7,2),
    estimated_cost_cents BIGINT,
    avg_rating          NUMERIC(3,2),
    ratings_count       INTEGER NOT NULL DEFAULT 0,
    cook_count          INTEGER NOT NULL DEFAULT 0,
    is_public           BOOLEAN NOT NULL DEFAULT FALSE,
    is_ai_generated     BOOLEAN NOT NULL DEFAULT FALSE,
    version             INTEGER NOT NULL DEFAULT 1,
    parent_recipe_id    UUID REFERENCES recipes(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_recipes_user ON recipes (user_id);
CREATE INDEX idx_recipes_title ON recipes USING GIN (to_tsvector('english', title));
CREATE INDEX idx_recipes_cuisine ON recipes (cuisine);
CREATE INDEX idx_recipes_dietary ON recipes USING GIN (dietary_tags);
CREATE INDEX idx_recipes_meal_type ON recipes USING GIN (meal_type);
CREATE INDEX idx_recipes_public ON recipes (is_public, avg_rating DESC)
    WHERE is_public = TRUE;
```

---

## Recipe Ingredients

```sql
CREATE TABLE recipe_ingredients (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipe_id           UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
    food_id             UUID REFERENCES foods(id),
    name                TEXT NOT NULL,
    quantity            NUMERIC(8,2),
    unit                TEXT,
    preparation         TEXT,
    is_optional         BOOLEAN NOT NULL DEFAULT FALSE,
    sort_order          INTEGER NOT NULL DEFAULT 0,
    group_name          TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ri_recipe ON recipe_ingredients (recipe_id, sort_order);
CREATE INDEX idx_ri_food ON recipe_ingredients (food_id) WHERE food_id IS NOT NULL;
```

---

## Pantry Items

```sql
CREATE TABLE pantry_items (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    household_id        UUID NOT NULL REFERENCES households(id),
    food_id             UUID REFERENCES foods(id),
    name                TEXT NOT NULL,
    category            TEXT CHECK (category IN (
                            'produce','dairy','meat','seafood','grains',
                            'canned','frozen','condiments','spices',
                            'baking','beverages','snacks','other'
                        )),
    quantity            NUMERIC(8,2),
    unit                TEXT,
    barcode             TEXT,
    location            TEXT CHECK (location IN (
                            'fridge','freezer','pantry','counter','other'
                        )),
    purchase_date       DATE,
    expiry_date         DATE,
    is_staple           BOOLEAN NOT NULL DEFAULT FALSE,
    is_low              BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_pantry_household ON pantry_items (household_id);
CREATE INDEX idx_pantry_expiry ON pantry_items (expiry_date)
    WHERE expiry_date IS NOT NULL;
CREATE INDEX idx_pantry_barcode ON pantry_items (barcode)
    WHERE barcode IS NOT NULL;
CREATE INDEX idx_pantry_food ON pantry_items (food_id)
    WHERE food_id IS NOT NULL;
```

---

## Meal Plans

```sql
CREATE TABLE meal_plans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    household_id        UUID REFERENCES households(id),
    name                TEXT,
    start_date          DATE NOT NULL,
    end_date            DATE NOT NULL,
    status              TEXT NOT NULL CHECK (status IN (
                            'draft','active','completed','archived'
                        )) DEFAULT 'draft',
    is_ai_generated     BOOLEAN NOT NULL DEFAULT FALSE,
    ai_prompt           TEXT,
    total_calories      INTEGER,
    total_cost_cents    BIGINT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_plans_user ON meal_plans (user_id, start_date DESC);
CREATE INDEX idx_plans_active ON meal_plans (user_id, status)
    WHERE status = 'active';
```

---

## Meal Plan Entries

```sql
CREATE TABLE meal_plan_entries (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    meal_plan_id        UUID NOT NULL REFERENCES meal_plans(id) ON DELETE CASCADE,
    recipe_id           UUID NOT NULL REFERENCES recipes(id),
    plan_date           DATE NOT NULL,
    meal_slot           TEXT NOT NULL CHECK (meal_slot IN (
                            'breakfast','morning_snack','lunch',
                            'afternoon_snack','dinner','evening_snack'
                        )),
    servings            INTEGER NOT NULL DEFAULT 1,
    is_leftover         BOOLEAN NOT NULL DEFAULT FALSE,
    leftover_from_id    UUID REFERENCES meal_plan_entries(id),
    is_cooked           BOOLEAN NOT NULL DEFAULT FALSE,
    cooked_at           TIMESTAMPTZ,
    sort_order          INTEGER NOT NULL DEFAULT 0,
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_mpe_plan ON meal_plan_entries (meal_plan_id, plan_date, meal_slot);
CREATE INDEX idx_mpe_recipe ON meal_plan_entries (recipe_id);
CREATE INDEX idx_mpe_date ON meal_plan_entries (plan_date);
```

---

## Grocery Lists

```sql
CREATE TABLE grocery_lists (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    household_id        UUID REFERENCES households(id),
    meal_plan_id        UUID REFERENCES meal_plans(id),
    name                TEXT,
    status              TEXT NOT NULL CHECK (status IN (
                            'draft','shopping','completed','ordered'
                        )) DEFAULT 'draft',
    total_estimated_cents BIGINT,
    delivery_provider   TEXT CHECK (delivery_provider IN (
                            'instacart','kroger','walmart','amazon_fresh',
                            'manual'
                        )),
    delivery_order_id   TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_gl_user ON grocery_lists (user_id, created_at DESC);
CREATE INDEX idx_gl_plan ON grocery_lists (meal_plan_id)
    WHERE meal_plan_id IS NOT NULL;
```

---

## Grocery List Items

```sql
CREATE TABLE grocery_list_items (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    grocery_list_id     UUID NOT NULL REFERENCES grocery_lists(id) ON DELETE CASCADE,
    food_id             UUID REFERENCES foods(id),
    name                TEXT NOT NULL,
    quantity            NUMERIC(8,2),
    unit                TEXT,
    aisle               TEXT,
    category            TEXT,
    is_checked          BOOLEAN NOT NULL DEFAULT FALSE,
    is_pantry_deducted  BOOLEAN NOT NULL DEFAULT FALSE,
    estimated_price_cents BIGINT,
    actual_price_cents  BIGINT,
    store               TEXT,
    product_url         TEXT,
    sort_order          INTEGER NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_gli_list ON grocery_list_items (grocery_list_id, sort_order);
CREATE INDEX idx_gli_food ON grocery_list_items (food_id) WHERE food_id IS NOT NULL;
```

---

## Recipe Ratings

```sql
CREATE TABLE recipe_ratings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipe_id           UUID NOT NULL REFERENCES recipes(id),
    user_id             UUID NOT NULL REFERENCES users(id),
    rating              NUMERIC(2,1) NOT NULL CHECK (rating BETWEEN 0.5 AND 5.0),
    review              TEXT,
    would_make_again    BOOLEAN,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (recipe_id, user_id)
);
CREATE INDEX idx_rr_recipe ON recipe_ratings (recipe_id);
CREATE INDEX idx_rr_user ON recipe_ratings (user_id);
```

---

## AI Suggestions

```sql
CREATE TABLE ai_suggestions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    suggestion_type     TEXT NOT NULL CHECK (suggestion_type IN (
                            'meal_plan','recipe','ingredient_swap',
                            'budget_optimization','nutritional_gap',
                            'pantry_use','query_response'
                        )),
    title               TEXT NOT NULL,
    body                TEXT NOT NULL,
    suggestion_data     JSONB,
    meal_plan_id        UUID REFERENCES meal_plans(id),
    is_applied          BOOLEAN NOT NULL DEFAULT FALSE,
    is_dismissed        BOOLEAN NOT NULL DEFAULT FALSE,
    llm_model           TEXT,
    tokens_used         INTEGER,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ai_user ON ai_suggestions (user_id, created_at DESC);
CREATE INDEX idx_ai_type ON ai_suggestions (suggestion_type);
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID REFERENCES users(id),
    actor_type          TEXT NOT NULL CHECK (actor_type IN (
                            'user','system','ai','delivery_api'
                        )),
    action              TEXT NOT NULL,
    entity_type         TEXT NOT NULL,
    entity_id           UUID NOT NULL,
    changes_json        JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_user ON audit_log (user_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
```

---

## Example Queries

### Weekly meal plan with nutritional totals per day

```sql
SELECT mpe.plan_date,
       mpe.meal_slot,
       r.title,
       r.total_time_minutes,
       ROUND(r.calories_per_serving * mpe.servings) AS calories,
       ROUND(r.protein_per_serving * mpe.servings, 1) AS protein_g,
       ROUND(r.carbs_per_serving * mpe.servings, 1) AS carbs_g,
       ROUND(r.fat_per_serving * mpe.servings, 1) AS fat_g
FROM meal_plan_entries mpe
JOIN recipes r ON r.id = mpe.recipe_id
WHERE mpe.meal_plan_id = 'plan-uuid'
ORDER BY mpe.plan_date, mpe.sort_order;
```

### Grocery list with pantry deduction

```sql
SELECT ri.name, SUM(ri.quantity * mpe.servings / r.servings) AS needed,
       ri.unit,
       COALESCE(pi.quantity, 0) AS on_hand,
       GREATEST(SUM(ri.quantity * mpe.servings / r.servings) - COALESCE(pi.quantity, 0), 0) AS to_buy
FROM meal_plan_entries mpe
JOIN recipes r ON r.id = mpe.recipe_id
JOIN recipe_ingredients ri ON ri.recipe_id = r.id
LEFT JOIN pantry_items pi ON pi.food_id = ri.food_id
    AND pi.household_id = 'household-uuid'
WHERE mpe.meal_plan_id = 'plan-uuid'
GROUP BY ri.name, ri.unit, pi.quantity
HAVING SUM(ri.quantity * mpe.servings / r.servings) > COALESCE(pi.quantity, 0);
```

### Expiring pantry items for waste-reduction planning

```sql
SELECT name, category, quantity, unit, expiry_date,
       expiry_date - CURRENT_DATE AS days_until_expiry
FROM pantry_items
WHERE household_id = 'household-uuid'
  AND expiry_date IS NOT NULL
  AND expiry_date <= CURRENT_DATE + INTERVAL '3 days'
ORDER BY expiry_date ASC;
```

### Household allergen conflict detection

```sql
SELECT DISTINCT UNNEST(allergens) AS allergen,
       name, role
FROM household_members
WHERE household_id = 'household-uuid'
  AND is_active = TRUE
  AND allergens != '{}';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Users & Households | 3 | users, households, household_members |
| Foods | 1 | foods (reference data with USDA/OFF identifiers and 25+ nutrients) |
| Recipes | 3 | recipes, recipe_ingredients, recipe_ratings |
| Pantry | 1 | pantry_items (with expiry tracking and barcode) |
| Meal Plans | 2 | meal_plans, meal_plan_entries (with leftover tracking) |
| Grocery | 2 | grocery_lists, grocery_list_items (with delivery integration) |
| AI | 1 | ai_suggestions |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **14** | |

---

## Key Design Decisions

1. **`foods` as a reference table with USDA FDC identifiers** — the foods table carries `fdc_id` and `off_barcode` columns linking to USDA FoodData Central and Open Food Facts. 25+ nutrient columns match the USDA schema directly, enabling accurate nutritional computation without external API calls at query time.

2. **`households` with `household_members`** — multi-household support with per-member dietary preferences and allergens enables the AI planner to resolve conflicting restrictions (one vegan, one nut allergy, two picky children) into a single coherent plan.

3. **`recipe_ingredients` referencing `foods`** — each ingredient in a recipe optionally links to a food in the reference table. This enables automatic nutritional computation per serving and pantry deduction when generating grocery lists.

4. **`pantry_items` with expiry tracking** — pantry inventory is household-scoped with expiry dates, enabling waste-reduction planning (use what's about to expire first) and grocery list deduction (don't buy what you already have).

5. **`meal_plan_entries` with leftover tracking** — the `is_leftover` flag and `leftover_from_id` reference enable the planner to schedule leftovers as future meals, reducing waste and simplifying cooking schedules.

6. **`grocery_list_items` with delivery integration** — each item carries `estimated_price_cents`, `store`, and `product_url` for live pricing from Instacart/Kroger APIs. The `is_pantry_deducted` flag tracks which items were removed because they're already in the pantry.

7. **`recipes` with multi-source import** — the `source_type` and `source_platform` columns track whether a recipe was imported from a URL, extracted from social media (TikTok, Instagram, YouTube), entered manually, or AI-generated. `cooklang_source` stores Cooklang-formatted text for data portability.

8. **`recipes` with version history** — `version` and `parent_recipe_id` enable recipe versioning so users can modify imported recipes while preserving the original, and AI-generated variants link back to their base recipe.

9. **Separate `recipe_ratings` table** — ratings and reviews are public social data that needs cross-user aggregation (top-rated recipes, most-cooked recipes). A separate table enables efficient aggregation and prevents user_id leakage from private recipe data.

10. **14 tables** — the normalized design supports the full pantry-to-plan pipeline: foods → recipe_ingredients → meal_plan_entries → grocery_list_items, with pantry deduction at each stage. Each entity can be queried, updated, and indexed independently.
