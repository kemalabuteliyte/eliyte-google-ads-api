# eliyte-google-ads-api

Complete, production-grade **Google Ads API (v26.3)** agent skill for agentic coding workflows (Claude Code, ZCode, or any agent that loads `SKILL.md` skills).

Covers GAQL reporting, the full service taxonomy, FieldMask mutations, BatchJobs, SharedSet exclusions, conversions, billing, policy exemptions, and campaign creation recipes across **Search, PMax, Demand Gen, Shopping, Video, Display, and App** campaigns.

## Install

Copy the folder into your agent's skills directory:

```bash
# Claude Code / ZCode (user-level skills)
git clone https://github.com/kemalabuteliyte/eliyte-google-ads-api.git
mkdir -p ~/.zcode/skills && cp -R eliyte-google-ads-api ~/.zcode/skills/
```

Then start a new session and invoke it via `/eliyte-google-ads-api` (or just ask the agent about Google Ads API tasks — the description routes it automatically).

## Structure

| File | Purpose |
|---|---|
| `SKILL.md` | Entry point — breaking rules, core constraints, routing to references |
| `references/services-complete.md` | Finding the right service or resource |
| `references/gaql-grammar.md` | Writing & debugging GAQL queries |
| `references/mutations-and-masks.md` | Mutations, FieldMasks, BatchJobs, quotas, policy exemptions |
| `references/campaign-recipes.md` | Creating campaigns (Search, PMax, Demand Gen, Shopping, Video, Display, App) |

## Key v26.3 rules enforced by the skill

- **Auth:** Access tiers bound to the Google Cloud Project; OAuth2 (APPLICATION mode) or Application Default Credentials. No legacy developer-token tiers.
- **Customer IDs:** strip hyphens (10 digits); always send `login-customer-id` through an MCC.
- **Money:** everything in micros (`1_000_000` micros = 1 unit).
- **No legacy feeds:** `Feed*` entities are gone — use `Asset` / `AssetSet` only.
- **Dates:** `Campaign.start_date_time` / `end_date_time` (legacy `start_date`/`end_date` removed).
- **Retired:** new Smart Campaigns blocked; manual language targeting retired for Search & AI Max; `VIDEO_OUTSTREAM` removed.

## License

MIT
