---
name: eliyte-google-ads-api
description: >
  Complete, production-grade Google Ads API (v26.3) skill for Eliyte agentic
  workflows. Covers GAQL reporting, full service taxonomy, FieldMask mutations,
  BatchJobs, SharedSet exclusions, conversions, billing, policy exemptions, and
  campaign creation recipes across Search, PMax, Demand Gen, Shopping, Video,
  Display, and App campaigns.
version: 2026.12
api_version: v26.3
---

# Eliyte Google Ads API — Master Agentic Skill (v26.3)

## 1. Reference Routing (Progressive Disclosure)

Load only the reference file required for the active task:

* **Finding the right service or resource:** Read `references/services-complete.md`
* **Writing or debugging GAQL queries:** Read `references/gaql-grammar.md`
* **Executing mutations, FieldMasks, BatchJobs, quotas, or policy exemptions:** Read `references/mutations-and-masks.md`
* **Creating campaigns (Search, PMax, Demand Gen, Shopping, Video, Display, App):** Read `references/campaign-recipes.md`

---

## 2. 2026 Breaking Rules & Core Constraints

Enforce these API v26.3 realities in every script, query, and tool call:

* **API Version:** Default to **v26.3** (v22 and earlier are sunset).
* **Authentication (No Legacy Developer Token):** Access tiers (Test, Explorer, Basic, Standard) are bound to the **Google Cloud Project** (Cloud Console → Google Ads API Overview). Use OAuth2 (`APPLICATION` mode) or Application Default Credentials (`GOOGLE_ADS_USE_APPLICATION_DEFAULT_CREDENTIALS=true`).
* **Customer ID Format:** Always strip hyphens (10 digits, e.g., `1234567890`). Always send the `login-customer-id` header when acting through an MCC (Manager) account.
* **Currency Micros:** All monetary values use micros (`1_000_000` micros = 1 unit of account currency).
* **No Legacy Feeds:** All `Feed*` entities are removed. Use `Asset` and `AssetSet` resources exclusively.
* **Date/Time Fields:** Use `Campaign.start_date_time` and `Campaign.end_date_time` (legacy `start_date`/`end_date` are removed).
* **Retired / Restricted Features:**
  * Creating new **Smart Campaigns** is blocked.
  * Manual language targeting is retired for **Search** and **AI Max** campaigns.
  * `VIDEO_OUTSTREAM` is removed.
  * Enhanced Conversions status is inspected via `ConversionTrackingSetting.enablement_setting` (legacy `enhanced_conversions_for_leads_enabled` is removed).

---

## 3. Agentic Safety & HITL Guardrails

Follow this strict execution protocol on all production accounts:

1. **Read Before Write:** Always query current state via `GoogleAdsService.SearchStream` before mutating.
2. **Dry-Run Validation:** Set `validate_only = true` on complex `Mutate` calls before executing live.
3. **Partial Failure for Bulk Ops:** Set `partial_failure = true` when mutating multiple keywords, placements, or criteria so a single invalid item does not roll back the batch.
4. **Default to `PAUSED`:** Create all new campaigns, ad groups, and ads in `PAUSED` status unless explicitly instructed otherwise.
5. **Mandatory Human-in-the-Loop (HITL) Confirmation:** Stop and ask the user before:
   * Increasing daily budgets by more than 20%.
   * Modifying bidding strategies, Target CPA, or Target ROAS.
   * Pausing or removing active campaigns/ad groups with recent spend.
   * Enabling newly created campaigns (`PAUSED` → `ENABLED`).
   * Modifying billing setups or account budgets.
6. **Immutable Criteria Rule:** Never call `update` on keywords, placements, or shared criteria. Always execute `remove` + `create`.
