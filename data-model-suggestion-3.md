# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Recipe & Meal Planning · Created: 2026-05-25

## Philosophy

Every meal planning action — adding a recipe, updating pantry inventory, generating a meal plan, checking off a grocery item, logging a cooked meal, scanning a barcode — is captured as an immutable event in a single append-only event store. The current state of a user's pantry, active meal plan, grocery list, and nutritional dashboard is derived by replaying or projecting events into purpose-built read models (CQRS pattern). The event store is the source of truth; read models are disposable and rebuildable.

Meal planning platforms benefit from event sourcing because the temporal dimension is integral to optimisation: "what did we cook last week?" drives variety in the next plan, "how has our grocery spending trended over the past 3 months?" drives budget recommendations, "when did each pantry item arrive and how fast was it consumed?" drives waste-reduction analytics. An event-sourced architecture makes these temporal queries natural — every state transition is preserved with its timestamp, actor, and context.

The trade-off is query complexity: the current pantry state can't be answered by a direct SELECT — it requires a materialised read model. But for a meal planning platform where pantry-aware plan generation, nutritional continuity across weeks, grocery spending trends, AI-powered ingredient substitution history, and post-cooking feedback loops (what was actually eaten vs. planned) are core requirements, event sourcing provides capabilities that relational snapshots cannot replicate.

**Best for:** Teams building a meal planning platform where pantry consumption analytics, nutritional continuity tracking, grocery spending trends, AI plan refinement from cooking feedback, and the ability to retroactively recompute recommendations from historical eating data are priorities.

**Trade-offs:**
- Pro: Complete cooking history — every meal planned, cooked, skipped, or substituted is preserved
- Pro: Pantry consumption patterns enable accurate waste-reduction predictions
- Pro: Nutritional continuity: "how have my eating patterns changed over 6 months?"
- Pro: AI can replay full cooking feedback history to refine future plans
- Pro: Grocery spending trends computed from historical purchase events
- Con: Current pantry state requires materialised read model
- Con: Event replay for active households can be slow without snapshots
- Con: Higher storage costs — events are never deleted
- Con: More complex application code

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Event envelope format (ce_source, ce_type, ce_specversion, ce_time) |
| USDA FoodData Central | Food events carry fdc_id for nutritional lookup |
| Open Food Facts | Barcode scan events carry off_barcode |
| GS1 GTIN | Barcode scan events carry GTIN identifiers |
| Schema.org Recipe | Recipe event data follows Schema.org properties |
| Cooklang | Recipe events may carry Cooklang-formatted source |
| OpenAPI 3.1 | REST API for commands and read model queries |
| JSON Schema 2020-12 | Event data validation |
| OAuth 2.0 / OIDC | User auth; grocery delivery API authorisation |
| WebSocket (RFC 6455) | Real-time event broadcasting (pantry updates, plan changes) |
| GDPR | Crypto-shredding for user data erasure |
| OWASP MASVS 2.0 | Mobile security baseline |
| MCP | AI assistant integration via event-derived read models |

---

## Event Store (Infrastructure)

```sql
CREATE TABLE event_store (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type         TEXT NOT NULL CHECK (stream_type IN (
                            'user','household','recipe','pantry',
                            'meal_plan','grocery','nutrition',
                            'ai','config'
                        )),
    stream_id           UUID NOT NULL,
    sequence_num        BIGINT NOT NULL,
    event_type          TEXT NOT NULL,
    event_data          JSONB NOT NULL,
    metadata            JSONB NOT NULL DEFAULT '{}',
    ce_source           TEXT NOT NULL DEFAULT '/recipe-meal-planning',
    ce_specversion      TEXT NOT NULL DEFAULT '1.0',
    ce_type             TEXT NOT NULL,
    ce_time             TIMESTAMPTZ NOT NULL DEFAULT now(),
    actor_id            UUID,
    actor_type          TEXT NOT NULL CHECK (actor_type IN (
                            'user','system','ai','delivery_api'
                        )),
    encryption_key_ref  TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_num)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_id, sequence_num);
CREATE INDEX idx_events_type ON event_store (event_type, created_at);
CREATE INDEX idx_events_actor ON event_store (actor_id, created_at);
CREATE INDEX idx_events_ce_type ON event_store (ce_type, ce_time);
```

---

## Stream Snapshots (Infrastructure)

```sql
CREATE TABLE stream_snapshots (
    stream_id           UUID NOT NULL,
    sequence_num        BIGINT NOT NULL,
    snapshot_data       JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, sequence_num)
);
```

---

## Projection Checkpoints (Infrastructure)

```sql
CREATE TABLE projection_checkpoints (
    projection_name     TEXT PRIMARY KEY,
    last_event_id       UUID NOT NULL,
    last_sequence_num   BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Types by Stream

### User Stream
- `user_registered` — profile, auth method, timezone, locale
- `user_profile_updated` — display name, avatar, preferences
- `dietary_preferences_updated` — dietary tags, allergens, excluded ingredients, cuisines
- `nutritional_goals_set` — calorie, protein, carb, fat targets
- `budget_target_set` — weekly grocery budget
- `user_gdpr_erasure_requested`
- `user_deactivated`

### Household Stream
- `household_created` — name, default servings
- `member_added` — name, role, age, dietary preferences, allergens
- `member_updated` — changed fields
- `member_removed`

### Recipe Stream
- `recipe_created` — title, ingredients, instructions, nutrition, source
- `recipe_imported_from_url` — source_url, parsed data
- `recipe_extracted_from_social` — platform (tiktok/instagram/youtube), source_url, parsed data
- `recipe_imported_from_cooklang` — cooklang source text
- `recipe_updated` — changed fields
- `recipe_ai_generated` — prompt, generated recipe data
- `recipe_rated` — rating, review, would_make_again
- `recipe_cooked` — servings, household members, actual_time_minutes
- `recipe_version_created` — parent_recipe_id, modifications
- `recipe_deleted`

### Pantry Stream
- `pantry_item_added` — name, category, quantity, unit, expiry_date, location
- `pantry_item_barcode_scanned` — barcode, resolved food_id, product data
- `pantry_item_photo_scanned` — photo_url, ai_identified items
- `pantry_item_quantity_updated` — new quantity, reason (purchase/consumed/expired/manual)
- `pantry_item_consumed` — quantity consumed, recipe_id (if cooked from plan)
- `pantry_item_expired` — item marked as expired
- `pantry_item_removed` — reason
- `pantry_staple_flagged` — item marked as always-keep-in-stock

### Meal Plan Stream
- `meal_plan_created` — name, start_date, end_date, is_ai_generated
- `meal_plan_ai_generated` — prompt, household context, pantry snapshot, generated schedule
- `meal_entry_added` — date, meal_slot, recipe_id, servings
- `meal_entry_swapped` — old recipe_id, new recipe_id, reason
- `meal_entry_removed` — date, meal_slot, reason
- `meal_marked_as_leftover` — source entry, target date/slot
- `meal_cooked` — entry_id, actual_time, servings_consumed
- `meal_skipped` — entry_id, reason (ate_out/not_hungry/substituted)
- `meal_plan_completed`
- `meal_plan_archived`

### Grocery Stream
- `grocery_list_generated` — from meal_plan_id, items with quantities
- `grocery_item_pantry_deducted` — item_id, pantry_quantity_available
- `grocery_item_checked` — item_id, actual_price_cents
- `grocery_item_unchecked` — item_id
- `grocery_item_added_manually` — name, quantity, unit
- `grocery_delivery_ordered` — provider, order details
- `grocery_delivery_completed` — total_cents, delivery details
- `grocery_receipt_scanned` — receipt_url, parsed items with prices

### Nutrition Stream
- `daily_nutrition_computed` — date, per-meal breakdown, daily totals, goal adherence
- `weekly_nutrition_summarised` — weekly totals, daily averages, micronutrient gaps
- `nutritional_gap_detected` — nutrient, deficit amount, suggested foods
- `nutritional_continuity_updated` — rolling trends across weeks

### AI Stream
- `plan_generation_requested` — prompt, constraints, household context
- `plan_generation_completed` — generated plan, model, tokens
- `ingredient_substitution_suggested` — original, substitute, reason, nutritional impact
- `ingredient_substitution_accepted` / `ingredient_substitution_rejected`
- `budget_optimization_suggested` — current spend, suggested swaps, projected savings
- `pantry_waste_alert_generated` — expiring items, suggested recipes
- `query_response_generated` — question, answer, context

---

## Read Model: Plan Dashboard

```sql
CREATE TABLE rm_plan_dashboard (
    user_id             UUID NOT NULL,
    meal_plan_id        UUID NOT NULL,
    name                TEXT,
    start_date          DATE NOT NULL,
    end_date            DATE NOT NULL,
    status              TEXT NOT NULL,
    schedule_json       JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "date": "2026-05-26",
    --   "meals": [{
    --     "id": "uuid", "slot": "breakfast",
    --     "recipe_id": "uuid", "recipe_title": "Greek yogurt parfait",
    --     "servings": 2, "is_leftover": false,
    --     "is_cooked": true, "cooked_at": "...",
    --     "nutrition": {"calories": 320, "protein_g": 22, "carbs_g": 38, "fat_g": 10}
    --   }],
    --   "daily_totals": {"calories": 1850, "protein_g": 128, "carbs_g": 185, "fat_g": 62}
    -- }]
    grocery_json        JSONB NOT NULL DEFAULT '[]',
    grocery_status      TEXT NOT NULL DEFAULT 'not_generated',
    nutrition_summary_json JSONB NOT NULL DEFAULT '{}',
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, meal_plan_id)
);
```

---

## Read Model: Pantry Status

```sql
CREATE TABLE rm_pantry_status (
    user_id             UUID NOT NULL PRIMARY KEY,
    items_json          JSONB NOT NULL DEFAULT '[]',
    -- [{
    --   "id": "uuid", "food_id": "uuid", "name": "Chicken breast",
    --   "category": "meat", "quantity": 2, "unit": "lb",
    --   "location": "freezer", "expiry_date": "2026-06-20",
    --   "days_until_expiry": 26, "is_staple": false, "is_low": false,
    --   "consumption_rate_per_week": 1.5
    -- }]
    expiring_soon_json  JSONB NOT NULL DEFAULT '[]',
    staples_low_json    JSONB NOT NULL DEFAULT '[]',
    total_items         INTEGER NOT NULL DEFAULT 0,
    total_value_cents   BIGINT,
    waste_stats_json    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "items_expired_this_month": 2,
    --   "estimated_waste_cents": 850,
    --   "waste_trend": "decreasing"
    -- }
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Read Model: Nutrition Analytics

```sql
CREATE TABLE rm_nutrition_analytics (
    user_id             UUID NOT NULL,
    period_type         TEXT NOT NULL CHECK (period_type IN ('weekly','monthly','yearly')),
    period_start        DATE NOT NULL,
    nutrition_json      JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "avg_daily_calories": 1886,
    --   "avg_daily_protein_g": 127, "avg_daily_carbs_g": 189, "avg_daily_fat_g": 63,
    --   "goal_adherence": {
    --     "calories_pct": 94.3, "protein_pct": 105.8,
    --     "carbs_pct": 75.6, "fat_pct": 96.9
    --   },
    --   "micronutrient_gaps": ["vitamin_d","iron"],
    --   "meals_cooked": 18, "meals_skipped": 3,
    --   "cuisines": {"italian": 5, "mexican": 4, "thai": 3},
    --   "top_recipes": [{"recipe_id": "uuid", "title": "...", "cook_count": 3}]
    -- }
    budget_json         JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "grocery_total_cents": 8500,
    --   "budget_target_cents": 15000,
    --   "budget_adherence_pct": 56.7,
    --   "avg_cost_per_meal_cents": 472,
    --   "spending_by_category": {"produce": 2500, "meat": 3200, "dairy": 1200}
    -- }
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, period_type, period_start)
);
```

---

## Read Model: Recipe Catalog

```sql
CREATE TABLE rm_recipe_catalog (
    recipe_id           UUID NOT NULL PRIMARY KEY,
    user_id             UUID NOT NULL,
    title               TEXT NOT NULL,
    cuisine             TEXT,
    meal_type           TEXT[] NOT NULL DEFAULT '{}',
    dietary_tags        TEXT[] NOT NULL DEFAULT '{}',
    allergen_free       TEXT[] NOT NULL DEFAULT '{}',
    total_time_minutes  INTEGER,
    difficulty          TEXT,
    servings            INTEGER,
    cover_photo_url     TEXT,
    source_type         TEXT NOT NULL,
    source_platform     TEXT,
    avg_rating          NUMERIC(3,2),
    ratings_count       INTEGER NOT NULL DEFAULT 0,
    cook_count          INTEGER NOT NULL DEFAULT 0,
    last_cooked_at      TIMESTAMPTZ,
    calories_per_serving NUMERIC(7,1),
    protein_per_serving NUMERIC(7,2),
    estimated_cost_cents BIGINT,
    ingredients_json    JSONB NOT NULL DEFAULT '[]',
    is_public           BOOLEAN NOT NULL DEFAULT FALSE,
    is_ai_generated     BOOLEAN NOT NULL DEFAULT FALSE,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_recipes_user ON rm_recipe_catalog (user_id);
CREATE INDEX idx_rm_recipes_title ON rm_recipe_catalog USING GIN (
    to_tsvector('english', title)
);
CREATE INDEX idx_rm_recipes_dietary ON rm_recipe_catalog USING GIN (dietary_tags);
CREATE INDEX idx_rm_recipes_meal ON rm_recipe_catalog USING GIN (meal_type);
CREATE INDEX idx_rm_recipes_public ON rm_recipe_catalog (is_public, avg_rating DESC)
    WHERE is_public = TRUE;
```

---

## Read Model: Grocery Spending

```sql
CREATE TABLE rm_grocery_spending (
    user_id             UUID NOT NULL,
    month               DATE NOT NULL,
    spending_json       JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "total_cents": 42500,
    --   "by_category": {
    --     "produce": 8500, "meat": 12000, "dairy": 5500,
    --     "grains": 3200, "frozen": 4800, "other": 8500
    --   },
    --   "by_store": {
    --     "Kroger": 25000, "Costco": 12500, "Instacart": 5000
    --   },
    --   "orders": [{
    --     "date": "2026-05-25", "provider": "instacart",
    --     "total_cents": 8500, "items_count": 22
    --   }],
    --   "avg_per_meal_cents": 472,
    --   "budget_target_cents": 60000,
    --   "budget_adherence_pct": 70.8,
    --   "month_over_month_change_pct": -5.2
    -- }
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, month)
);
```

---

## Example Event Sequences

### AI generates a pantry-aware meal plan

```
1. plan_generation_requested {stream: ai, actor: user}
   → prompt: "Plan a week of Mediterranean meals for 4, under $100"
   → household context, pantry snapshot attached

2. meal_plan_ai_generated {stream: meal_plan, actor: ai}
   → 7 days × 3 meals generated
   → pantry items matched to recipe ingredients
   → rm_plan_dashboard created

3. grocery_list_generated {stream: grocery, actor: system}
   → items aggregated from plan recipes
   → pantry deductions applied
   → rm_plan_dashboard.grocery_json updated

4. grocery_item_pantry_deducted {stream: grocery, actor: system}
   → 8 items already in pantry, removed from list
```

### User cooks a meal and pantry updates

```
1. meal_cooked {stream: meal_plan, actor: user}
   → entry: "Chicken stir-fry", 4 servings
   → rm_plan_dashboard updated (is_cooked: true)

2. pantry_item_consumed {stream: pantry, actor: system}
   → chicken breast: -1.5 lb, soy sauce: -2 tbsp, vegetables: -2 cups
   → rm_pantry_status updated

3. daily_nutrition_computed {stream: nutrition, actor: system}
   → daily totals recalculated
   → rm_nutrition_analytics updated

4. recipe_cooked {stream: recipe, actor: system}
   → cook_count incremented
   → rm_recipe_catalog updated
```

### Pantry waste reduction alert

```
1. pantry_item_added {stream: pantry, actor: user}
   → "Avocados", quantity: 4, expiry: 2026-05-28

2. pantry_waste_alert_generated {stream: ai, actor: system}
   → "4 avocados expire in 3 days"
   → suggested recipes: guacamole, avocado toast, smoothie
   → rm_pantry_status.expiring_soon_json updated

3. ingredient_substitution_suggested {stream: ai, actor: ai}
   → swap Thursday's salad dressing for avocado-based dressing
   → uses expiring avocados, minimal nutritional change
```

### GDPR erasure via crypto-shredding

```
1. user_gdpr_erasure_requested {stream: user, user: U1}
   → encryption_key_ref destroyed
   → all U1's events undecryptable
   → read models for U1 deleted
   → public recipe ratings preserved anonymously
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_plan_dashboard, rm_pantry_status, rm_nutrition_analytics, rm_recipe_catalog, rm_grocery_spending |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Pantry stream as a first-class aggregate** — every pantry action (add, consume, expire, scan) is an event. This enables consumption rate analytics ("how fast do you go through milk?"), waste tracking ("how many items expired this month?"), and predictive restocking.

2. **`meal_cooked` and `meal_skipped` events** — tracking what was actually cooked vs. planned creates a feedback loop for the AI planner. If a user consistently skips Thursday dinners or substitutes recipes, future plans can adapt.

3. **`rm_pantry_status` with consumption rate** — the pantry read model includes `consumption_rate_per_week` computed from historical events. This enables the AI planner to predict when staples will run out and add them to grocery lists proactively.

4. **`rm_nutrition_analytics` for weekly/monthly/yearly periods** — nutritional statistics (goal adherence, micronutrient gaps, cuisine distribution) are pre-computed per period so the analytics dashboard doesn't require on-the-fly event replay.

5. **`rm_grocery_spending` as a monthly aggregate** — grocery spending by category, by store, and month-over-month trends are computed from purchase and delivery events, enabling budget-aware plan generation.

6. **`grocery_receipt_scanned` event** — receipt scanning events capture actual prices paid, enabling the system to build a price database over time and improve future cost estimates for meal plans.

7. **AI events with full context** — plan generation events capture the prompt, household context, pantry snapshot, and generated plan. Ingredient substitution events capture the original, substitute, reason, and nutritional impact. This enables AI quality analysis and model improvement.

8. **`meal_plan_ai_generated` captures pantry snapshot** — the pantry state at plan generation time is embedded in the event, enabling retrospective analysis of how well the planner used available ingredients.

9. **CloudEvents envelope** — every event carries standard CloudEvents fields, enabling integration with external event processing systems and potential real-time notifications (pantry alerts, delivery updates) via WebSocket.

10. **8 tables (3 infrastructure + 5 read models)** — the event-sourced architecture separates the write path (event store) from the read path (materialised views), with read models tailored to each view: plan dashboard, pantry status, nutrition analytics, recipe catalog, and grocery spending.
