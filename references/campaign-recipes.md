# Campaign Creation Recipes & Mandatory Schemas (v26.3)

Always create campaigns in `status = PAUSED` and set `contains_eu_political_advertising` explicitly (`DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING` or `CONTAINS_EU_POLITICAL_ADVERTISING`).

## 1. Search Campaign + Responsive Search Ad (RSA)
* **Campaign:** `advertising_channel_type = SEARCH`, `campaign_budget`, bidding strategy (e.g., `maximize_conversions` or `manual_cpc`), `network_settings` (`target_google_search = true`, `target_search_network = true/false`).
* **AdGroup:** `type = SEARCH_STANDARD`.
* **RSA (`AdGroupAd`):**
  * **Headlines:** Min **3**, max **15** (max 30 chars each).
  * **Descriptions:** Min **2**, max **4** (max 90 chars each).
  * **Final URLs:** At least 1 valid URL.
  * **Pinning:** Optional `pinned_field` (`HEADLINE_1`, `DESCRIPTION_1`, etc.).

## 2. Performance Max (PMax)
* **Campaign:** `advertising_channel_type = PERFORMANCE_MAX`, `url_expansion_opt_out` (optional), `maximize_conversions` or `maximize_conversion_value` (with optional `target_cpa_micros` / `target_roas`).
  * *Local Services PMax:* `local_services_pmax_campaign_settings` requires `country_code` and `listing_id`.
  * *Retail PMax:* Set `shopping_setting.merchant_id` and `feed_label`.
* **AssetGroup (`AssetGroupService`):** Mandatory container (replaces AdGroup).
* **Minimum Required Assets (`AssetGroupAssetService`):**
  * 3× `HEADLINE` (≤30 chars), 1× `LONG_HEADLINE` (≤90 chars), 2× `DESCRIPTION` (≤90 chars).
  * 1× `BUSINESS_NAME` (≤25 chars).
  * 1× `MARKETING_IMAGE` (1.91:1), 1× `SQUARE_MARKETING_IMAGE` (1:1), 1× `LOGO` (1:1).
* **Signals & Products:** Attach audience/search theme signals via `AssetGroupSignalService`; filter products via `AssetGroupListingGroupFilterService`.
* **Exclusions:** Campaign-level placement exclusions are unsupported; use `CustomerNegativeCriterionService` at account level.

## 3. Demand Gen
* **Campaign:** `advertising_channel_type = DEMAND_GEN`, bidding strategy (`maximize_conversions`, `maximize_clicks`, or `target_cpa`).
* **AdGroup:** Controls channel selection (`demand_gen_ad_group_settings.channel_controls` for YouTube, Discover, Gmail).
* **Ads (`AdGroupAdService`):** `demand_gen_multi_asset_ad`, `demand_gen_carousel_ad`, `demand_gen_video_responsive_ad`, or `demand_gen_product_ad`.

## 4. Standard Shopping
* **Campaign:** `advertising_channel_type = SHOPPING`, `shopping_setting.merchant_id`, `feed_label` (or `sales_country`), `campaign_priority` (0, 1, 2).
* **AdGroup:** `type = SHOPPING_PRODUCT_ADS`.
* **Ad:** `AdGroupAd` with `shopping_product_ad = {}`.
* **Product Groups:** Manage partitions via `AdGroupCriterionService` (`listing_group`).

## 5. Video / Display / App
* **Video:** `advertising_channel_type = VIDEO` (`VIDEO_OUTSTREAM` is removed). AdGroup types: `VIDEO_TRUE_VIEW_IN_STREAM`, `VIDEO_RESPONSIVE`, `VIDEO_EFFICIENT_REACH`. Requires YouTube `Asset` (`youtube_video_asset`).
* **Display:** `advertising_channel_type = DISPLAY`. Use `responsive_display_ad` (requires marketing image, square image, logo, headlines, long headline, descriptions, business name).
* **App:** `advertising_channel_type = MULTI_CHANNEL`, `advertising_channel_sub_type = APP_CAMPAIGN` (or `APP_CAMPAIGN_FOR_ENGAGEMENT`). Requires `app_campaign_setting.app_id`, `app_store` (`GOOGLE_APP_STORE` / `APPLE_APP_STORE`), and `bidding_strategy_goal_type`.
