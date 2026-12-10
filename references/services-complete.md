# Complete Google Ads API Service Map (v26.3)

## 1. Reporting & Schema Discovery
* `GoogleAdsService.SearchStream`: Primary reporting endpoint (streaming, no pagination overhead).
* `GoogleAdsService.Search`: Paginated fallback (10,000 rows/page).
* `GoogleAdsFieldService`: Inspect selectable fields, segments, metrics, and compatibility before building complex GAQL.

## 2. Accounts, Hierarchy & Access
* `CustomerService`: Account details, `ListAccessibleCustomers`, `CreateCustomerClient`.
* `CustomerClientLinkService` / `CustomerManagerLinkService`: MCC-to-client account linking.
* `CustomerUserAccessService` / `CustomerUserAccessInvitationService`: User permissions and invitations.
* `IdentityVerificationService`: Advertiser identity verification status and initiation.
* `AccountLinkService` / `DataLinkService` / `ProductLinkService` / `ProductLinkInvitationService`: Link YouTube, Merchant Center, GA4, Google Play, Data Partner, and third-party platforms.

## 3. Campaigns, Budgets, Bidding & Experiments
* `CampaignBudgetService`: Individual or shared daily/total budgets (`amount_micros`).
* `CampaignService`: Manage Search, PMax, Demand Gen, Shopping, Display, Video, App campaigns. Supports `text_guidelines`, `brand_guidelines`, `lift_measurement_config`, `contains_eu_political_advertising`.
* `BiddingStrategyService`: Portfolio bidding strategies (Target CPA, Target ROAS, Maximize Conversions/Clicks).
* `BiddingSeasonalityAdjustmentService`: Short-term conversion rate adjustments (Search, Display, Shopping, PMax, Demand Gen).
* `BiddingDataExclusionService`: Exclude broken tracking windows from Smart Bidding.
* `CampaignDraftService` / `ExperimentService` / `ExperimentArmService`: A/B testing and campaign experiments.

## 4. Ad Groups, Ads & Assets
* `AdGroupService`: Ad group status, CPC bids, targeting settings.
* `AdGroupAdService`: Manage RSA, Demand Gen, Video, Display, App ads. Supports `ad_group_ad_asset_automation_settings` (e.g., `OVERLAY_TEXT_ON_VIDEOS`).
* `AssetService` / `AssetSetService` / `AssetSetAssetService`: Images, YouTube videos, text, sitelinks, callouts, structured snippets, lead forms, `business_message_asset`, `PromotionAsset` (`external_redeem_info`).
* `AssetGroupService` / `AssetGroupAssetService` / `AssetGroupSignalService` / `AssetGroupListingGroupFilterService`: Performance Max asset groups, audience/search theme signals, and product listing filters.
* `CustomerAssetService` / `CampaignAssetService` / `AdGroupAssetService`: Attach assets at account, campaign, or ad group level.
* `CustomerAssetSetService` / `CampaignAssetSetService`: Attach AssetSets (e.g., dynamic remarketing, location sets).

## 5. Targeting, Criteria & Exclusions
* `CampaignCriterionService` / `AdGroupCriterionService`: Positive targeting and single negative criteria (`negative = true`) for keywords, locations, proximity, ad schedules, devices, demographics, placements.
* `CustomerNegativeCriterionService`: Account-level exclusions (applies to **Performance Max**) for placements, content labels, YouTube channels/videos, or linking `placement_list.shared_set`.
* **Shared Exclusion Lists (SharedSets):**
  * `SharedSetService`: Create/rename list (`type = NEGATIVE_KEYWORDS` or `NEGATIVE_PLACEMENTS`).
  * `SharedCriterionService`: Add/remove keywords, URLs, mobile apps, YouTube channels/videos.
  * `CampaignSharedSetService`: Link a `SharedSet` to specific campaigns.
* `GeoTargetConstantService` / `LanguageConstantService` / `CarrierConstantService` / `UserInterestService`: Resolve targeting criterion IDs.

## 6. Labels (Organization & Automation)
* `LabelService`: Create/update/remove labels (name, color, description).
* `CustomerLabelService` / `CampaignLabelService` / `AdGroupLabelService` / `AdGroupAdLabelService` / `AdGroupCriterionLabelService`: Attach labels at any hierarchy level.

## 7. Audiences, Insights & Planning
* `UserListService`: Remarketing lists, Customer Match, CRM-based lists.
* `AudienceService`: Combined audiences and custom segments.
* `CustomAudienceService`: Custom intent and custom affinity audiences.
* `AudienceInsightsService` / `ContentCreatorInsightsService`: Audience discovery, `GenerateAudienceDefinition`, `LIFE_EVENT_USER_INTEREST`.
* `KeywordPlanIdeaService` / `KeywordPlanService`: Keyword ideas, historical metrics, forecasts.
* `ReachPlanService`: Video and Demand Gen reach/conversion forecasting.

## 8. Conversions, Goals & Offline Data
* `ConversionActionService`: Create/manage web, app, phone, and import conversion actions.
* `CustomConversionGoalService` / `CampaignConversionGoalService` / `CustomerConversionGoalService`: Configure account-level and campaign-level conversion goals.
* `ConversionUploadService`: `UploadClickConversions` (GCLID/GBRAID/WBRAID) and `UploadCallConversions`.
* `ConversionAdjustmentUploadService`: Retract, restate, or upload Enhanced Conversions for Web adjustments.
* `ConversionValueRuleService` / `ConversionValueRuleSetService`: Adjust conversion values by audience, device, location, or itinerary.
* `OfflineUserDataJobService`: Asynchronous bulk uploads for Customer Match and Store Sales.

## 9. Optimization, Bulk Ops, Billing & Auditing
* `RecommendationService`: Fetch, `ApplyRecommendation`, or `DismissRecommendation`.
* `BatchJobService`: Asynchronous bulk mutations (up to 1M operations).
* `GoogleAdsService.Mutate`: Atomic cross-resource mutations with temporary negative IDs.
* `BillingSetupService` / `AccountBudgetService` / `AccountBudgetProposalService`: Billing setups and account-level budget orders.
* `InvoiceService`: Retrieve invoices (`include_granular_level_invoice_details`).
* `LocalServicesLeadService`: Manage Local Services Ads (LSA) leads and feedback.
* `ShareablePreviewService`: Generate shareable ad preview links.
* `ChangeEventService` / `ChangeStatusService`: Audit trail of who changed what and when.
