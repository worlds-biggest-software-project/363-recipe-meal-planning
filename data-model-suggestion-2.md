# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Recipe & Meal Planning · Created: 2026-05-25

## Philosophy

Core operational entities — users, foods, and recipes — are relational tables with indexed columns for cross-entity queries (nutritional aggregation, pantry deduction, recipe search). Variable-structure data — household profiles, pantry inventory, meal plan schedules, grocery lists, dietary preferences, and AI interactions — lives in JSONB columns with GIN indexes.

Meal planning has a strongly plan-centric access pattern: the dominant UI operation is "load my current week showing meals, nutritional totals, grocery list, and pantry status." Embedding the full weekly meal schedule with per-day nutritional rollups on a single meal plan row, and embedding pantry inventory on the user row, means both the plan dashboard and pantry view are single-row reads.

The trade-off is that pantry deduction — subtracting on-hand quantities from the grocery list — requires JSONB extraction to compare pantry quantities against recipe ingredient quantities. But for a consumer meal planning app where each household typically has one active plan and 20-50 pantry items, the schema simplicity and offline-sync friendliness (fewer tables to sync) pay for themselves.

**Best for:** Teams building an MVP where rapid iteration on planning features, minimal schema migrations, fast dashboard loading, and efficient mobile offline sync are priorities.

**Trade-offs:**
- Pro: 5 tables — simple schema, fast to deploy, easy offline sync
- Pro: Meal plan dashboard is a single-row read with full weekly detail
- Pro: New meal slots, dietary categories, and grocery integrations require no migration
- Pro: Pantry inventory embedded for instant personal dashboard
- Con: Pantry deduction from grocery list requires JSONB extraction
- Con: Cross-user recipe analytics require JSONB extraction
- Con: No FK enforcement on recipe references within meal plan JSONB
- Con: Active households with large pantries can produce oversized JSONB

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| USDA FoodData Central | `foods.fdc_id` links to USDA nutrition data |
| Open Food Facts | `foods.off_barcode` for barcode-scanned product lookup |
| GS1 GTIN | Barcode fields in pantry JSONB for scanning |
| Schema.org Recipe | Recipe columns map to Schema.org properties |
| Cooklang | `recipes.cooklang_source` for recipe data portability |
| OpenAPI 3.1 | REST API documented in OpenAPI |
| JSON Schema 2020-12 | Meal plan and pantry data validation |
| OAuth 2.0 / OIDC | User auth; grocery delivery API authorisation |
| OWASP MASVS 2.0 | Mobile security baseline |
| GDPR | Dietary data as sensitive personal data |
| MCP | AI assistant integration |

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
    household_json      JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "name": "Callender Family",
    --   "default_servings": 4,
    --   "members": [{
    --     "id": "uuid", "name": "Phil", "role": "adult",
    --     "calorie_target": 2200,
    --     "dietary_preferences": ["low_carb"],
    --     "allergens": [],
    --     "excluded_ingredients": ["cilantro"],
    --     "is_picky_eater": false
    --   }, {
    --     "id": "uuid", "name": "Emma", "role": "child",
    --     "age_years": 8, "calorie_target": 1600,
    --     "allergens": ["tree_nuts"],
    --     "is_picky_eater": true,
    --     "picky_notes": "No mushrooms, no olives"
    --   }]
    -- }
    preferences_json    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "calorie_target": 2000,
    --   "protein_target_g": 120, "carb_target_g": 250, "fat_target_g": 65,
    --   "dietary_preferences": ["mediterranean"],
    --   "allergens": ["shellfish"],
    --   "excluded_ingredients": ["cilantro","blue_cheese"],
    --   "preferred_cuisines": ["italian","mexican","thai"],
    --   "cooking_skill": "intermediate",
    --   "max_cooking_minutes": 45,
    --   "budget_weekly_cents": 15000
    -- }
    pantry_json         JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "food_id": "uuid", "name": "Chicken breast",
    --   "category": "meat", "quantity": 2, "unit": "lb",
    --   "barcode": "012345678901", "location": "freezer",
    --   "purchase_date": "2026-05-20", "expiry_date": "2026-06-20",
    --   "is_staple": false, "is_low": false
    -- }, {
    --   "id": "uuid", "name": "Olive oil",
    --   "category": "condiments", "quantity": 1, "unit": "bottle",
    --   "location": "pantry", "is_staple": true
    -- }]
    grocery_delivery_json JSONB,
    -- {
    --   "provider": "instacart",
    --   "access_token": "...", "refresh_token": "...",
    --   "default_store": "Kroger",
    --   "last_order_id": "...", "last_order_at": "2026-05-20"
    -- }
    settings_json       JSONB NOT NULL DEFAULT '{}',
    mcp_json            JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_users_username ON users (username);
CREATE INDEX idx_users_pantry ON users USING GIN (pantry_json);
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
    nutrients_json      JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "calories_kcal": 165, "protein_g": 31, "total_fat_g": 3.6,
    --   "saturated_fat_g": 1, "total_carbs_g": 0, "dietary_fiber_g": 0,
    --   "total_sugars_g": 0, "sodium_mg": 74, "potassium_mg": 256,
    --   "calcium_mg": 15, "iron_mg": 1, "vitamin_a_mcg": 6,
    --   "vitamin_c_mg": 0, "vitamin_d_mcg": 0.1, "vitamin_b12_mcg": 0.3,
    --   "folate_mcg": 4, "magnesium_mg": 29, "zinc_mg": 1,
    --   "omega3_mg": 70
    -- }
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
    difficulty          TEXT CHECK (difficulty IN ('easy','medium','hard')),
    cover_photo_url     TEXT,
    avg_rating          NUMERIC(3,2),
    ratings_count       INTEGER NOT NULL DEFAULT 0,
    cook_count          INTEGER NOT NULL DEFAULT 0,
    is_public           BOOLEAN NOT NULL DEFAULT FALSE,
    is_ai_generated     BOOLEAN NOT NULL DEFAULT FALSE,
    version             INTEGER NOT NULL DEFAULT 1,
    parent_recipe_id    UUID REFERENCES recipes(id),
    ingredients_json    JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "food_id": "uuid",
    --   "name": "chicken breast, boneless skinless",
    --   "quantity": 1.5, "unit": "lb",
    --   "preparation": "cut into 1-inch cubes",
    --   "is_optional": false, "sort_order": 1,
    --   "group_name": "Main"
    -- }, {
    --   "id": "uuid", "food_id": "uuid",
    --   "name": "olive oil", "quantity": 2, "unit": "tbsp",
    --   "sort_order": 2, "group_name": "Main"
    -- }]
    instructions_json   JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "step": 1, "text": "Preheat oven to 400°F.",
    --   "time_minutes": 10, "photo_url": null
    -- }, {
    --   "step": 2, "text": "Season chicken with salt, pepper, and paprika.",
    --   "time_minutes": 5
    -- }]
    nutrition_json      JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "per_serving": {
    --     "calories_kcal": 420, "protein_g": 38, "carbs_g": 32, "fat_g": 14,
    --     "fiber_g": 4, "sodium_mg": 580
    --   },
    --   "estimated_cost_cents": 375
    -- }
    ratings_json        JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "user_id": "uuid", "rating": 4.5, "review": "Great weeknight dinner",
    --   "would_make_again": true, "created_at": "2026-05-20"
    -- }]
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
CREATE INDEX idx_recipes_ingredients ON recipes USING GIN (ingredients_json);
```

---

## Meal Plans

```sql
CREATE TABLE meal_plans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    name                TEXT,
    start_date          DATE NOT NULL,
    end_date            DATE NOT NULL,
    status              TEXT NOT NULL CHECK (status IN (
                            'draft','active','completed','archived'
                        )) DEFAULT 'draft',
    is_ai_generated     BOOLEAN NOT NULL DEFAULT FALSE,
    ai_prompt           TEXT,
    schedule_json       JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "date": "2026-05-26",
    --   "meals": [{
    --     "id": "uuid", "slot": "breakfast",
    --     "recipe_id": "uuid", "recipe_title": "Greek yogurt parfait",
    --     "servings": 2, "is_leftover": false,
    --     "is_cooked": false,
    --     "nutrition": {
    --       "calories": 320, "protein_g": 22, "carbs_g": 38, "fat_g": 10
    --     }
    --   }, {
    --     "id": "uuid", "slot": "lunch",
    --     "recipe_id": "uuid", "recipe_title": "Chicken stir-fry",
    --     "servings": 4, "is_leftover": false,
    --     "is_cooked": true, "cooked_at": "2026-05-26T12:30:00Z"
    --   }, {
    --     "id": "uuid", "slot": "dinner",
    --     "recipe_id": "uuid", "recipe_title": "Salmon with roasted vegetables",
    --     "servings": 4
    --   }],
    --   "daily_totals": {
    --     "calories": 1850, "protein_g": 128, "carbs_g": 185, "fat_g": 62,
    --     "cost_cents": 1250
    --   }
    -- }]
    grocery_json        JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "food_id": "uuid", "name": "Salmon fillet",
    --   "quantity": 1.5, "unit": "lb", "aisle": "Seafood",
    --   "is_checked": false, "is_pantry_deducted": false,
    --   "estimated_price_cents": 1199,
    --   "store": "Kroger", "product_url": "https://..."
    -- }]
    grocery_status      TEXT NOT NULL CHECK (grocery_status IN (
                            'not_generated','draft','shopping',
                            'completed','ordered'
                        )) DEFAULT 'not_generated',
    delivery_json       JSONB,
    -- {
    --   "provider": "instacart", "order_id": "...",
    --   "status": "delivered", "total_cents": 8500,
    --   "ordered_at": "2026-05-25T10:00:00Z",
    --   "delivered_at": "2026-05-25T14:30:00Z"
    -- }
    nutrition_summary_json JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "weekly_totals": {
    --     "calories": 13200, "protein_g": 890, "carbs_g": 1320, "fat_g": 440
    --   },
    --   "daily_avg": {
    --     "calories": 1886, "protein_g": 127, "carbs_g": 189, "fat_g": 63
    --   },
    --   "goal_adherence": {
    --     "calories_pct": 94.3, "protein_pct": 105.8,
    --     "carbs_pct": 75.6, "fat_pct": 96.9
    --   },
    --   "total_cost_cents": 8500,
    --   "micronutrient_gaps": ["vitamin_d", "iron"]
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_plans_user ON meal_plans (user_id, start_date DESC);
CREATE INDEX idx_plans_active ON meal_plans (user_id, status)
    WHERE status = 'active';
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

### Meal plan dashboard — single row read

```sql
SELECT name, start_date, end_date, status,
       schedule_json, grocery_json, grocery_status,
       nutrition_summary_json, delivery_json
FROM meal_plans
WHERE id = 'plan-uuid' AND user_id = 'user-uuid';
```

### Pantry items expiring soon from user JSONB

```sql
SELECT p->>'name' AS item_name,
       p->>'category' AS category,
       (p->>'quantity')::NUMERIC AS quantity,
       p->>'unit' AS unit,
       (p->>'expiry_date')::DATE AS expiry_date,
       (p->>'expiry_date')::DATE - CURRENT_DATE AS days_left
FROM users u,
     jsonb_array_elements(u.pantry_json) AS p
WHERE u.id = 'user-uuid'
  AND (p->>'expiry_date')::DATE <= CURRENT_DATE + INTERVAL '3 days'
ORDER BY (p->>'expiry_date')::DATE ASC;
```

### Weekly nutritional goal adherence

```sql
SELECT nutrition_summary_json->'goal_adherence' AS adherence,
       nutrition_summary_json->'micronutrient_gaps' AS gaps,
       (nutrition_summary_json->'daily_avg'->>'calories')::INTEGER AS avg_calories
FROM meal_plans
WHERE user_id = 'user-uuid'
  AND status = 'active';
```

### Household allergen union for plan generation

```sql
SELECT jsonb_agg(DISTINCT a) AS all_allergens
FROM users u,
     jsonb_array_elements(u.household_json->'members') AS m,
     jsonb_array_elements_text(m->'allergens') AS a
WHERE u.id = 'user-uuid';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Users | 1 | users (embeds household, preferences, pantry, delivery, settings, MCP) |
| Foods | 1 | foods (reference data with USDA/OFF identifiers and nutrients JSONB) |
| Recipes | 1 | recipes (embeds ingredients, instructions, nutrition, ratings) |
| Meal Plans | 1 | meal_plans (embeds schedule, grocery list, delivery, nutrition summary) |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **5** | |

---

## Key Design Decisions

1. **`household_json` on users** — a household typically has 2-6 members; embedding all members with their dietary preferences, allergens, and exclusions means the AI planner can read the full household context in a single row to resolve conflicting restrictions.

2. **`pantry_json` on users** — pantry inventory (typically 20-50 items) is embedded on the user row for instant dashboard loading. The `expiry_date` on each item enables waste-reduction queries via JSONB extraction.

3. **`schedule_json` on meal plans** — the full weekly schedule with per-day meals and pre-computed daily nutritional totals is embedded, making the plan dashboard a single-row read. Pre-computed `daily_totals` avoid on-the-fly nutritional aggregation.

4. **`grocery_json` on meal plans** — the grocery list is a downstream output of the meal plan. Embedding it on the plan row keeps the shopping workflow self-contained, with `is_pantry_deducted` tracking which items were removed because they're in the pantry.

5. **`ingredients_json` on recipes** — recipe ingredients (typically 5-20 per recipe) are embedded with optional `food_id` references for nutritional lookup. This keeps recipe display as a single-row read.

6. **`nutrition_json` on recipes** — pre-computed per-serving nutritional values and estimated cost are embedded so the meal plan scheduler can read nutritional data without joining to a foods table for each ingredient.

7. **`nutrition_summary_json` on meal plans** — weekly totals, daily averages, goal adherence percentages, and micronutrient gap alerts are pre-computed and stored, so the nutrition dashboard doesn't require real-time aggregation across all meals.

8. **`nutrients_json` on foods** — nutrient columns are stored as JSONB rather than 25+ individual columns. This accommodates the varying nutrient profiles across data sources (USDA tracks 84 nutrients; Open Food Facts tracks a different subset).

9. **`delivery_json` on meal plans** — delivery order details (provider, order ID, status, total) are embedded on the plan row, keeping the shopping-to-delivery lifecycle visible on the plan dashboard.

10. **5 tables** — meal planning has a strongly plan-centric data model; embedding the full weekly schedule, grocery list, and nutritional summary into a single meal plan row minimises joins for the dominant dashboard view and simplifies offline-first sync.
