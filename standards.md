# Standards & API Reference

> Project: Recipe & Meal Planning · Generated: 2026-05-04

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/82875.html
- Relevance: Foundational security management standard applicable to any SaaS handling personal dietary and health data. Required for enterprise customers and recommended for GDPR technical-measures compliance.

**ISO 8000 — Data Quality**
- URL: https://www.iso.org/standard/60773.html
- Relevance: Applicable to the food/nutrition database layer: defines data quality characteristics (accuracy, completeness, currency) that a recipe and nutrient database must meet to be trustworthy for health-adjacent applications.

**ISO 22000:2018 — Food Safety Management Systems**
- URL: https://www.iso.org/standard/65464.html
- Relevance: While targeting food producers rather than software, the allergy and food safety labelling requirements in ISO 22000 inform what allergen metadata a recipe app must capture and surface accurately (relevant for clinical or institutional deployments).

**ISO 3166 — Country Codes**
- URL: https://www.iso.org/iso-3166-country-codes.html
- Relevance: Localisation of grocery delivery, regional food databases, and nutritional labelling regulations require ISO 3166-1 alpha-2 country codes for geographic scoping.

---

### W3C & IETF Standards

**Schema.org Recipe (W3C Community Group)**
- URL: https://schema.org/Recipe
- Relevance: The dominant structured-data vocabulary for recipes on the web. Defines machine-readable fields for recipe name, ingredients, cooking time, nutrition, ratings, and dietary restrictions. JSON-LD encoding is the Google-recommended format; supporting this enables recipe import from any compliant website and SEO-friendly export.

**Google Rich Results — Recipe Structured Data**
- URL: https://developers.google.com/search/docs/appearance/structured-data/recipe
- Relevance: Google's implementation guide for Schema.org Recipe markup. Defines the required and recommended fields for recipe pages to appear in Google Search rich results; relevant if the platform surfaces a public recipe library.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Relevance: Standard token format for stateless authentication between the app's mobile clients and backend API, and for third-party OAuth flows (grocery delivery, fitness tracker integrations).

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Relevance: Required for integrating with grocery delivery APIs (Kroger, Instacart), fitness platforms (MyFitnessPal API, Apple Health, Google Fit), and for allowing users to log in via social identity providers.

**RFC 7591 — OAuth 2.0 Dynamic Client Registration**
- URL: https://datatracker.ietf.org/doc/html/rfc7591
- Relevance: Relevant if the platform exposes a developer API or supports MCP server integration requiring dynamic client registration.

**RFC 8259 — The JavaScript Object Notation (JSON) Data Interchange Format**
- URL: https://datatracker.ietf.org/doc/html/rfc8259
- Relevance: All API endpoints, recipe storage, nutrition data, and plan structures should use JSON as the interchange format in line with this standard.

**RFC 7807 — Problem Details for HTTP APIs**
- URL: https://datatracker.ietf.org/doc/html/rfc7807
- Relevance: Standard error response format for REST APIs; relevant for public API and developer documentation.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1 (OAS 3.1)**
- URL: https://spec.openapis.org/oas/v3.1.0
- Relevance: The public REST API for recipe, meal plan, and grocery list resources should be documented using OAS 3.1, which introduced full JSON Schema 2020-12 compatibility. This enables auto-generation of client SDKs and interactive documentation.

**JSON Schema Draft 2020-12**
- URL: https://json-schema.org/specification
- Relevance: Define and validate the structure of recipe documents, nutrition payloads, and meal plan objects using JSON Schema. Compatible with OAS 3.1 and provides strong validation guarantees for data integrity.

**Cooklang Recipe Markup Language**
- URL: https://cooklang.org/docs/spec/
- GitHub Spec: https://github.com/cooklang/spec
- Relevance: Open-source recipe markup language with a formal EBNF grammar, 15+ reference parsers (Rust, TypeScript, Python, Go, Swift), and ecosystem conventions for pantry files and meal plan menus. Adopting Cooklang as an import/export format gives users data portability and attracts developer contributors. Licence: MIT.

**USDA FoodData Central API (OpenAPI)**
- URL: https://fdc.nal.usda.gov/api-spec/fdc_api.html
- API Guide: https://fdc.nal.usda.gov/api-guide/
- Relevance: Public-domain nutrition database with REST/OpenAPI interface. Provides four data layers: Foundation Foods (lab-analysed), SR Legacy, FNDDS (dietary studies), and Global Branded Foods. Rate limit: 1,000 requests/hour per IP. Licence: CC0 1.0 — no permission needed for use. The canonical data source for accurate nutritional values.

**HL7 FHIR R5 — NutritionOrder & AllergyIntolerance Resources**
- URL: https://www.hl7.org/fhir/nutritionorder.html
- AllergyIntolerance: http://hl7.org/fhir/allergyintolerance.html
- HL7 Nutrition Care Domain Analysis Model: https://www.hl7.org/implement/standards/product_brief.cfm?product_id=609
- Relevance: If the platform integrates with clinical or enterprise healthcare workflows (dietitian-prescribed plans, hospital food service), the HL7 FHIR NutritionOrder resource defines the standardised data model for dietary orders including allergen and food preference data. Not required for consumer apps but relevant for any clinical extension.

**GS1 GTIN / Barcode Standards**
- URL: https://www.gs1.org/standards/barcodes
- Relevance: GS1 Global Trade Item Numbers (GTINs) are the standard identifiers for food products encoded in barcodes (EAN-13, UPC-A) and QR codes. Barcode scanning for pantry entry requires parsing GTINs and resolving them against product databases (Open Food Facts, FatSecret). GS1-128 barcodes additionally carry lot, batch, and expiry date information (relevant for pantry expiry tracking).

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) + PKCE (RFC 7636)**
- URL: https://datatracker.ietf.org/doc/html/rfc7636
- Relevance: PKCE (Proof Key for Code Exchange) is mandatory for mobile OAuth flows (iOS/Android apps). All grocery delivery and fitness integrations require OAuth 2.0 with PKCE for secure token exchange.

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Relevance: Standard for federated identity (Sign in with Google/Apple). Using OIDC for user authentication removes the need to store passwords and simplifies multi-platform onboarding.

**OWASP Mobile Application Security Verification Standard (MASVS)**
- URL: https://mas.owasp.org/MASVS/
- Relevance: Dietary and health data is sensitive. OWASP MASVS defines security controls for mobile apps handling personal data: secure storage, certificate pinning, authentication, and data-at-rest encryption requirements for iOS and Android clients.

**OWASP API Security Top 10**
- URL: https://owasp.org/www-project-api-security/
- Relevance: The REST API exposing meal plans, recipes, and nutritional data must be hardened against the OWASP API Top 10 (Broken Object Level Authorisation, Excessive Data Exposure, etc.) particularly where multi-household accounts share data.

**GDPR (EU) 2016/679**
- URL: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Relevance: Health and dietary data is classified as sensitive personal data under GDPR Article 9. Explicit consent, data minimisation, right to erasure, and data portability obligations apply to any app targeting EU users. Privacy-by-design is required from the architecture stage.

**FTC Health Breach Notification Rule (US)**
- URL: https://www.ftc.gov/legal-library/browse/rules/health-breach-notification-rule
- Relevance: US health and wellness apps not covered by HIPAA are still subject to the FTC Health Breach Notification Rule, which requires notification of users when personal health records are breached.

**HIPAA (US) — Health Insurance Portability and Accountability Act**
- URL: https://www.hhs.gov/hipaa/
- Relevance: Direct-to-consumer meal planning apps without provider relationships generally do not trigger HIPAA requirements. However, any integration with EHR systems, clinical dietitian workflows, or hospital food service that processes identifiable Protected Health Information (PHI) requires HIPAA compliance including a Business Associate Agreement (BAA).

---

### MCP Server Specifications

**Model Context Protocol (MCP)**
- URL: https://modelcontextprotocol.io/
- Specification: https://spec.modelcontextprotocol.io/
- Relevance: An MCP server exposing recipe search, meal plan generation, pantry status, and grocery list management as tools would allow AI agents (Claude, GPT, Gemini) to act as a natural-language interface to the platform. This is an emerging integration pattern with no current adoption in the meal planning category — a genuine first-mover opportunity. MCP servers use JSON-RPC 2.0 over stdio or HTTP with SSE.

---

## Similar Products — Developer Documentation & APIs

### USDA FoodData Central API
- **Description:** The US government's canonical nutrition database providing lab-analysed food composition data for 1M+ foods across four datasets (Foundation, SR Legacy, FNDDS, Branded Foods). Public domain and free to use.
- **API Documentation:** https://fdc.nal.usda.gov/api-guide/
- **OpenAPI Spec:** https://fdc.nal.usda.gov/api-spec/fdc_api.html
- **SDKs/Libraries:** No official SDKs; community libraries exist for Python and JavaScript. Postman collection available at https://www.postman.com/api-evangelist/agricultural-research-service-ars/
- **Developer Guide:** https://fdc.nal.usda.gov/api-guide/
- **Standards:** REST/JSON, OpenAPI 3.0
- **Authentication:** API key (free registration at https://fdc.nal.usda.gov/)

---

### Edamam Food Database & Nutrition Analysis API
- **Description:** Commercial food and recipe API providing nutrition analysis for arbitrary recipe text, food search with 28-nutrient detail, and 90+ automatic diet/allergy labels (vegan, paleo, gluten-free, etc.). Powers many consumer apps.
- **API Documentation:** https://developer.edamam.com/
- **Nutrition Analysis API Docs:** https://developer.edamam.com/edamam-docs-nutrition-api
- **Food Database API Docs:** https://developer.edamam.com/food-database-api-docs
- **Recipe Search API Docs:** https://developer.edamam.com/edamam-docs-recipe-api
- **SDKs/Libraries:** No official SDKs; REST/JSON with standard HTTP clients.
- **Standards:** REST/JSON; proprietary nutrition labelling ontology
- **Authentication:** API key + Application ID (two-credential pattern)

---

### Open Food Facts API
- **Description:** Open-source, community-maintained database of 4M+ food products from 150 countries with barcode lookup, ingredient parsing, Nutri-Score, NOVA food processing group, eco-score, and allergen data. Free, CC0 licence.
- **API Documentation:** https://openfoodfacts.github.io/openfoodfacts-server/api/
- **OpenAPI Spec:** https://openfoodfacts.github.io/openfoodfacts-server/api/
- **SDKs/Libraries:** Official SDKs for JavaScript, Python, Dart/Flutter, Swift, Kotlin, Java, Ruby, PHP. GitHub: https://github.com/openfoodfacts
- **Developer Guide:** https://openfoodfacts.github.io/openfoodfacts-server/api/tutorial-off-api/
- **Standards:** REST/JSON; OpenAPI v3
- **Authentication:** None required for read; write requires user account credentials

---

### Spoonacular Recipe, Food & Nutrition API
- **Description:** Commercial recipe and food API with 5,000+ recipes, semantic search, ingredient extraction, meal plan generation, nutrition computation, diet/allergen labelling, and wine pairing. Commonly used as a backend for recipe apps.
- **API Documentation:** https://spoonacular.com/food-api/docs
- **SDKs/Libraries:** Official SDKs for JavaScript, Python, Java, PHP, Go, Ruby, C#, Swift, Kotlin. GitHub: https://github.com/ddsky/spoonacular-api-clients
- **Developer Guide:** https://spoonacular.com/food-api/docs#Getting-Started
- **Standards:** REST/JSON; OpenAPI 3.0 spec available
- **Authentication:** API key (header-based); OAuth 2.0 for user-linked meal plans

---

### FatSecret Platform API
- **Description:** Largest verified global nutrition database: 2.3M foods across 58 countries, 26 languages, macro and micronutrient data, allergen information, and branded food images. Powers 700M+ API calls/month across 50,000+ developer apps.
- **API Documentation:** https://platform.fatsecret.com/docs/guides
- **SDKs/Libraries:** No official SDK; REST-like API. Community Python client available on PyPI.
- **Developer Guide:** https://platform.fatsecret.com/docs/guides
- **Standards:** REST/JSON; OAuth 1.0a for user-linked data; OAuth 2.0 for 3-legged user flows
- **Authentication:** OAuth 1.0a (Consumer Key + Consumer Secret); OAuth 2.0 for user-delegated access

---

### Instacart Developer Platform API
- **Description:** Instacart's public API for embedding grocery shopping into third-party apps. Enables shopping list creation from ingredients (with product matching), recipe page integration with buy-now functionality, and delivery orchestration from 1,400+ retailers.
- **API Documentation:** https://docs.instacart.com/developer_platform_api/
- **Connect (Fulfillment) API:** https://docs.instacart.com/connect/
- **SDKs/Libraries:** No official SDK; REST/JSON. Average integration time 30–40 days including approval.
- **Developer Guide:** https://docs.instacart.com/developer_platform_api/get_started/overview/
- **Standards:** REST/JSON; OpenAPI documented
- **Authentication:** API key (header-based); OAuth 2.0 for user-delegated cart access

---

### Kroger Developer API
- **Description:** Kroger's public API providing access to product catalogue, store locations, pricing, promotions, and cart/order management across Kroger family brands (Kroger, Ralphs, Fred Meyer, etc.). Used by MyFitnessPal and Mealime for grocery integration.
- **API Documentation:** https://developer.kroger.com/reference/
- **Products API:** https://developer.kroger.com/documentation/api-products/public/products/overview
- **SDKs/Libraries:** Community Python client: https://github.com/CupOfOwls/kroger-api. Postman collection: https://www.postman.com/kroger/
- **Developer Guide:** https://developer.kroger.com/documentation/public/getting-started/quick-start
- **Standards:** REST/JSON; OpenAPI documented
- **Authentication:** OAuth 2.0 (client credentials for product search; authorization code + PKCE for user cart)

---

### Walmart Developer Portal (Marketplace API)
- **Description:** Walmart's developer APIs for marketplace integration including product catalogue, inventory, orders, and pricing. Walmart grocery integration for consumer apps (as used by MyFitnessPal) is through a partner programme rather than a fully public API.
- **API Documentation:** https://developer.walmart.com/
- **API Reference:** https://walmart.io/apirefservices
- **SDKs/Libraries:** No official SDK; REST/JSON. Postman collection available.
- **Developer Guide:** https://developer.walmart.com/us-marketplace/docs/introduction-to-marketplace-apis
- **Standards:** REST/JSON; OpenAPI
- **Authentication:** OAuth 2.0 (Client ID + Client Secret)

---

### MyFitnessPal API (Partner)
- **Description:** MyFitnessPal's partner API enables fitness trackers, wearables, and health apps to sync exercise, food logs, and biometrics with user accounts. Direct meal plan data is not exposed publicly. Access is via partnership application.
- **API Documentation:** https://support.myfitnesspal.com/hc/en-us/categories/200260300-API
- **SDKs/Libraries:** No official SDK; REST/JSON
- **Standards:** REST/JSON; OAuth 2.0 for user data access
- **Authentication:** OAuth 2.0 (authorization code flow)

---

## Notes

**Emerging standard — MCP for food agents:** Model Context Protocol (MCP) has no current adoption in the recipe/meal planning category as of May 2026. An open-source MCP server exposing recipe search, pantry management, meal plan generation, and grocery list tools would position the platform as infrastructure for AI agents and voice assistants — a differentiated, developer-friendly approach with no current equivalent.

**Recipe format fragmentation:** No single open recipe data format has achieved universal adoption. Schema.org JSON-LD is ubiquitous on the web for SEO but is a presentation format, not a storage format. Cooklang is the most developer-friendly plain-text format but has limited mainstream consumer adoption. RecipeML is XML-based and largely historical. Building import support for all three plus social media extraction covers the full landscape.

**Nutrition data accuracy gap:** The USDA FoodData Central database (public domain) provides lab-verified data for ~600,000 foods. Open Food Facts covers 4M+ products but is crowd-sourced with variable accuracy. FatSecret and Edamam are commercial and comprehensive but require licensing fees at scale. A production application will need a hybrid strategy: USDA/Open Food Facts for the free tier, with a commercial data provider (FatSecret, Edamam) for higher accuracy at scale.

**Grocery delivery API access:** Instacart and Kroger both offer public developer APIs with documented OAuth 2.0 authentication. Walmart and Amazon Fresh grocery integrations are partner programmes requiring commercial agreements and are not available via self-serve developer registration.
