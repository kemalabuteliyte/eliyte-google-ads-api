# Mutations, FieldMasks, Quotas & Policy Exemptions

## 1. FieldMask (`update_mask`) Rules
Every `update` operation requires a `FieldMask` listing the exact snake_case field paths being modified:
* **Only listed paths are updated.** Unlisted fields are ignored; listed fields with empty values are cleared.
* **Nested fields:** Specify the leaf path (e.g., `manual_cpc.enhanced_cpc_enabled`), not just the parent message, unless replacing the entire message.
* **Client Libraries:** Use the built-in helper (e.g., Python `protobuf_helpers.field_mask(None, resource)` or `field_mask(original, modified)`).
* **Immutable Criteria:** Keywords, placements, and shared criteria cannot be updated via `update_mask`. Execute `remove` + `create`.

## 2. Atomic Cross-Resource Mutations (Temporary Negative IDs)
Use `GoogleAdsService.Mutate` to create dependent resources in a single atomic transaction by assigning negative integers (`-1`, `-2`, `-3`) as temporary IDs:
1. `CampaignBudget`: `resource_name = "customers/1234567890/campaignBudgets/-1"`
2. `Campaign`: `campaign_budget = "customers/1234567890/campaignBudgets/-1"`, `resource_name = "customers/1234567890/campaigns/-2"`
3. `AdGroup`: `campaign = "customers/1234567890/campaigns/-2"`, `resource_name = "customers/1234567890/adGroups/-3"`
4. `AdGroupAd`: `ad_group = "customers/1234567890/adGroups/-3"`

## 3. Quotas & BatchJobService
* **Single `Mutate` Limit:** Max **10,000 operations** per request (keep batches around 1,000–5,000 for stability).
* **Access Tier Daily Limits (Cloud Project):**
  * **Test / Explorer:** Limited daily operations (Explorer: ~2,880 ops/day; Test: test accounts only).
  * **Basic:** 15,000 operations/day.
  * **Standard:** Unlimited daily operations (subject to rate limits / QPS).
* **`BatchJobService` Async Flow (for >10,000 ops):**
  1. `MutateBatchJob` → create job, get `batch_job_resource_name`.
  2. `AddBatchJobOperations` → upload operations in chunks (max 1,000–5,000 per call, using `sequence_token`).
  3. `RunBatchJob` → returns a Long Running Operation (LRO).
  4. Poll LRO status until `done == true`.
  5. `ListBatchJobResults` → inspect per-operation success or `partial_failure_error`.

## 4. Policy Violations & Exemptions
When a mutation fails with `POLICY_FINDING`:
* Inspect `policy_topic_entries` in the error details.
* **`ignorable_policy_topics`:** Pass inside `PolicyValidationParameter` for topics that can be bypassed without review.
* **`exempt_policy_violation_keys`:** Pass inside `PolicyValidationParameter` (matching the returned `PolicyViolationKey`) to request an exemption review for exemptible violations (e.g., trademarks, healthcare).

## 5. Error Handling & Retry Strategy
| Error Code | Action |
| :--- | :--- |
| `CLOUD_PROJECT_NOT_APPROVED_FOR_PRODUCTION` | Cloud project is on Test Access. Apply for Explorer/Basic/Standard in Cloud Console. |
| `RESOURCE_EXHAUSTED` / `RATE_EXCEEDED` | Exponential backoff with jitter; switch to `SearchStream` or `BatchJobService`. |
| `CONCURRENT_MODIFICATION` | Retry with backoff; serialize mutations targeting the same campaign/budget. |
| `INTERNAL_ERROR` / `TRANSIENT_ERROR` | Safe to retry with exponential backoff (max 3–5 attempts). |
| `MUTATE_ERROR` | Check immutable criteria rule (`remove` + `create`) or invalid `update_mask`. |
