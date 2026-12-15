# EnMaaS model lifecycle cheatsheet

How to add or remove a model from EnMaaS without breaking routing, `/v1/models`, metering, pricing, or budget policy.

> **Production warning:** do not paste a new model directly into the live cluster. Update the source of truth, render or package the change, apply through the normal EnMaaS/AppSRE path, and verify in stage or dogfood first. Never paste or commit provider credentials.
>
> The committed manifests and `rendered/` output can drift from the live cluster. Before changing anything, confirm which revision the running gateway actually uses. If the live `/v1/models` output does not match the repository, stop and reconcile before adding the next model.

## Model classes

| Class | Example | Budget/cost | Typical upstream |
| --- | --- | --- | --- |
| Hosted, free | GLM 5.3, Muse Spark Open, Inkling 2 Small, Ergo | $0 in `model_pricing` | IBM Curvebender / LiteLLM (`cb-glm`) |
| Frontier, budgeted | GPT-6.3 Astra, Claude, Gemini | Paid, monthly budget enforced | OpenAI, Vertex AI |
| Retained but policy-limited | DeepSeek when existing users keep access | Keep routing/pricing; narrow new/default access | IBM Curvebender / LiteLLM |

"Hosted" in the dashboard and cost queries means `provider` is `vllm` or `qwen` in `model_pricing`. It is not inferred from the rate being `$0`.

## Source map

| Area | Where it lives | What to change |
| --- | --- | --- |
| Routing and `/v1/models` | `EnMaaS-opps/base/projects/enmaas/routing-overlays.yaml` | Add/remove the routing candidate and its `catalog` envelope |
| Upstream clusters and credentials | `EnMaaS-opps/base/projects/enmaas/praxis-config.template.yaml` | Add a cluster only for a genuinely new upstream or credential |
| Hosted local pricing | `pricetag-metering/internal/pricing/pricing.go` | Add/remove/deprecate a `LocalPrices()` row |
| Pricing display and cost | `pricetag-metering/internal/storage/postgres.go` | Usually no code change; add/deprecate the `model_pricing` row |
| Dashboard pricing modal | `pricetag-metering/internal/handler/pricing.go` and `internal/dashboard/*.html` | Usually no change |
| External-partner model allowlists | Metering DB, `EnMaaS-opps/base/projects/enmaas/database/allowlist-reconciler.yaml` | Update only if the model should be available to external partner users |
| Over-limit and quota policy | Metering admin/API and `quota_policy` | Usually no change; exact model IDs must match |
| Client configs and docs | `redhat-et/ai-gateway-docs`, EnMaaS harness configs | Optional, not enforcement |

---

## Case 1 — Ergo, hosted in Curvebender, free

Assumptions to confirm before starting:

- Exact model ID, for example `rits/<owner>/ergo-...`
- Whether it accepts text only or text + image
- Which envelopes serve it: OpenAI Chat Completions, Responses, Anthropic Messages
- Whether its output needs special penalties, reasoning settings, or context limits
- Whether external partner users should receive it
- The Curvebender owner confirms the shared `CB_LITELLM_API_KEY` can call it and agrees to add it
- It is free to EnMaaS users, not merely “subsidized” or “discounted”

### 1. Verify before exposing it

Ask the Curvebender owner for the exact upstream model ID and a one-shot smoke result. Verify from the approved stage/dogfood environment:

```sh
curl --fail-with-body https://<gateway>/v1/messages \
  -H "x-api-key: $ENMAAS_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model":"<exact-model-id>","max_tokens":32,"messages":[{"role":"user","content":"Reply with OK"}]}'
```

If OpenAI clients will use it, also verify Chat Completions and Responses as applicable. A model that answers one dialect is not automatically verified on all three.

### 2. Add routing candidates

If it uses the existing `cb-glm` cluster, add the same logical model to **both** overlays. See `routing-overlays.yaml`.

OpenAI envelope, normally `praxis-routing-openai`:

```json
{
  "kind": "inference_model",
  "name": "<exact-model-id>",
  "site": "enmaas",
  "cluster": "cb-glm",
  "catalog": ["openai"],
  "owned_by": "curvebender"
}
```

Anthropic envelope, normally `praxis-routing-unified`:

```json
{
  "kind": "inference_model",
  "name": "<exact-model-id>",
  "site": "enmaas",
  "cluster": "cb-glm",
  "catalog": ["anthropic"],
  "owned_by": "curvebender"
}
```

Do not set a `paths` restriction unless you know it cannot serve a dialect. Add one only for runtime path-limited models such as Gemini on Vertex.

No Prax config restart is needed for the normal overlay path: the overlay is live-reloaded after the ConfigMap is synced and its debounce fires. If you add a new cluster, credential, filter, or path instead of only overlay candidates, follow the normal praxis rollout procedure.

### 3. Seed the free pricing row

Curvebender models are not in LiteLLM's public catalog reliably. Add the exact ID to `LocalPrices()` in `pricetag-metering/internal/pricing/pricing.go`:

```go
{Model: "<exact-model-id>", Provider: "vllm"},
```

That produces a zero-rate `model_pricing` row. Without it, the cost expression falls back to a paid default and the free model will look like phantom spend.

Do **not** add Ergo to `LocalListPrices()`. Local/vendor savings display treats a zero-rate local model as having no vendor-list baseline. Adding a list baseline would fabricate savings for a model that was never replacing paid vendor traffic.

If Ergo is subsidized but not free, do not pass `$0` merely to hide it. Use the discount-policy mechanism and agree on the displayed effective rate and reporting treatment instead.

### 4. Decide the external-partner policy

Router availability does not by itself grant a restricted external partner user access.

- If Ergo should be available to the existing external-partner cohort, extend the partner allowlist reconciliation deliberately.
- If it is internal-only, do not add it to partner allowlists.
- If only a subset should receive it, update those `partner_user_model_allowlists` rows through the admin/API path, with an audit trail and a named approver.
- Never use a wildcard. Exact model IDs are the contract.

For a one-time backfill, prefer new, append-only reconciliation data rather than hand-editing production rows. Record what was appended, when, why, and by whom. If the model is later withdrawn, stale allowlist entries do not make it reachable after the overlay is removed, but they should be reviewed for cleanup.

### 5. Deploy and verify

- Render/package the manifests and diff them against the intended live generation.
- Apply through the normal stage → dogfood → production path.
- Wait for the overlay watcher.
- Confirm `/v1/models` with both dialect auth styles:

```sh
# OpenAI envelope
curl --fail-with-body https://<gateway>/v1/models \
  -H "Authorization: Bearer $ENMAAS_API_KEY"

# Anthropic envelope
curl --fail-with-body https://<gateway>/v1/models \
  -H "x-api-key: $ENMAAS_API_KEY" \
  -H "anthropic-version: 2023-06-01"
```

- Send one approved test request per offered dialect.
- Confirm the metering dashboard shows the exact model ID and $0 cost.
- Confirm the price list behavior: hosted rows are visible by default; unused models appear only with **Show price list for unused models too**.
- Confirm partner and journal/exporter visibility if Ergo is in reporting scope.

---

## Case 2 — Astra 6.3, frontier and available

Current public EnMaaS discovery includes `gpt-6.3-astra`. Treat the exact string as the billing and routing key.

Assumptions to confirm:

- The OpenAI credential/cluster used by EnMaaS has access to `gpt-6.3-astra`
- EnMaaS wants it visible before broad rollout, not merely because the vendor made it available
- Whether it belongs in the OpenAI envelope only, or also in another routed envelope
- Whether it needs usage attribution, discounting, or a launch allowlist
- Whether external partner users get it

### 1. Add the routing candidate

For OpenAI routing, add the exact ID to `praxis-routing-openai`, normally without a target rewrite:

```json
{
  "kind": "inference_model",
  "name": "gpt-6.3-astra",
  "site": "enmaas",
  "cluster": "openai",
  "catalog": ["openai"],
  "owned_by": "openai"
}
```

Do not add an Anthropic-envelope candidate. Astra is an OpenAI model through the OpenAI path; making it appear in `/v1/messages` would imply a dialect EnMaaS is not serving.

If Vertex or another route should carry it, follow that provider's target-model and path pattern. Do not guess a Vertex target ID.

### 2. Keep paid pricing, normally no local pricing hack

Astra should remain a paid frontier model. Do not add it to `LocalPrices()` and do not give it `$0` rates.

The pricing loader reads LiteLLM data and keeps relevant `gpt-*` entries. If the deployed metering service seeds from a LiteLLM revision that includes `gpt-6.3-astra`, its `model_pricing` row will refresh from the catalog. Confirm the production-scoring source rather than assuming it.

If the deployed revision does not include it:

1. Update the metering source's bundled price file or refresh source as appropriate.
2. Preserve vendor cache-read and cache-write rates.
3. Do not insert a hand-written production row as the only record of pricing.
4. If EnMaaS negotiates a subsidized rate, use the discount policy (`pricing_discount_policy`) rather than replacing list rates in `model_pricing`.

A missing price row is not neutral: the cost query falls back to a paid default, so understand which default will be charged before calling the launch “done.”

### 3. Budget and partner policy

Astra spends the user's existing monthly budget when routed to a paid frontier model. A new model is not automatically “free” because it is newly available.

- The global budget check and QoS classify traffic by upstream provider/cluster. OpenAI traffic continues to count normally.
- Explicit external-partner allowlists must be updated if the partner cohort is intended to get access.
- The quota-policy over-limit list needs Astra's exact ID only if Astra is deliberately permitted after the dollar gate closes. Free hosted models normally do not need this because their spend is $0.
- There is no global hardcoded list of permitted “supported” models in `model_policy_check`. The routing overlay is the primary availability boundary, and exact IDs are checked where an allowlist exists.

Do not test Astra casually in production; one request may consume meaningful budget. Use dogfood/stage and an approved test key.

---

## Adding a genuinely new upstream

Most models are an overlay change only. Add upstream infrastructure only when no existing cluster can reach the provider safely.

For a new upstream:

1. Obtain the endpoint, TLS/hostname, required headers, allowed egress source, credentials, request/response dialect, and rate limits.
2. Create the provider secret out-of-band. Do not commit it.
3. Add the smallest cluster-specific changes to `praxis-config.template.yaml`: listener/endpoint, routing cluster, credential injection, TLS/SNI, and only the filters the dialect needs.
4. Keep request processing inside the existing chain where possible. Do not create a parallel gateway or chain for one model without a documented reason.
5. Add health and provider-denial semantics. A 401 from one model usually means provider credential mismatch, not the EnMaaS key.
6. If the new backend is hosted and free, give it the metering stack the same `provider = "vllm"` quality signals: local price row, dashboard hosted classification, QoS behavior, and docs.
7. If the new backend is not hosted on `cb-glm`, check `QOS_PROVIDERS` and related metering settings before calling it complete.

For a new Gemini or other path-limited model, set `paths` explicitly. For example, Gemini on Vertex serves Chat Completions but does not offer a Responses endpoint.

## Policy-only removal — retain existing users

Use this when a model must disappear from broad/default access but remain available to a defined cohort, for example DeepSeek. Do **not** treat this like a decommission.

Example goal: “New or default EnMaaS users should not get DeepSeek, but existing approved users should keep it.”

1. **Keep routing**
   - Leave the exact ID in `praxis-routing-openai` and `praxis-routing-unified`.
   - Do not remove the upstream cluster, credential, or provider allowance.
   - Do not deprecate the `model_pricing` row.
2. **Remove broad/default grants**
   - Stop any reconciler or template from adding the ID to new partner allowlists.
   - Remove it from default access bundles, onboarding docs, harness defaults, discount rules, and quota over-limit lists if those were the thing granting broad access.
   - If the “default policy” is a MaaS subscription/CRD bundle used by the owner, narrow it there, but only after confirming it is really the enforcement source.
3. **Preserve explicit/grandfathered access**
   - Inventory every exact-ID match in `partner_user_model_allowlists`, per-user restrictions, quota policy, and subscription/CRD references.
   - Keep approved existing users' entries unchanged.
   - Do **not** delete rows merely because the model is no longer the broad default.
   - If access must migrate to a replacement model, do that as a deliberate, audited migration with an owner, deadline, and rollback.
4. **Handle the discovery gap**
   - EnMaaS `/v1/models` is a global catalog from the routing overlay, not a per-user entitlement view.
   - Removing DeepSeek from an allowlist can stop a restricted user from **calling** it, but does not necessarily hide it from `/v1/models`.
   - To hide it from all clients, remove the routing candidate. That is a full retirement, not policy-only narrowing.
5. **Verify both sides of the change**
   - An existing approved/restricted user can still call DeepSeek.
   - A new/default user is denied when they call it, or receives no allowlist entry if the broad default was the only grant.
   - Dashboard pricing, `usage_events`, and quota accounting continue to use the exact same ID.

If it is not possible to identify a broad default policy and an explicit existing-user set, stop and ask for the exact policy owner before editing. Creating restricted rows for every user to emulate a withdrawn default can accidentally revoke access or expand it.

## Full retirement, for example DeepSeek when it must stop completely

Use this only when no users should call the model anymore.

1. **Remove reachability**
   - Delete the exact routing candidate from `praxis-routing-openai` and `praxis-routing-unified`.
   - Do not leave a half-removed model in one envelope.
2. **Do not delete billing history**
   - Keep its `model_pricing` row.
   - Mark the local price row `Deprecated: true` if it should stop advertising itself on the pricing list.
   - Historical `usage_events` still need the row for stable cost reporting and backfills.
3. **Check partner allowlists**
   - Decide whether to remove or replace the ID for external partner users.
   - Deleting it from the overlay already blocks access; cleanup is for hygiene and confusion reduction.
4. **Check explicit assignments**
   - Quota over-limit lists
   - Per-user model restrictions
   - Client defaults and documentation
5. **Deprecate presentation, not history**
   - Deprecated rows disappear from `/api/v1/pricing` and the dashboard pricing list.
   - Historical events remain readable and correctly priced.

Removing a model does not require deleting usage rows, invoice history, audit logs, or before/after pricing.

---

## Pricing-list semantics

The dashboard modal has a checkbox labeled:

> Show price list for unused models too

Behavior comes from `GetPricingCatalog()`:

- **Default (`usedOnly=true`)**: show models present in `usage_events`, plus hosted rows whose provider is `vllm` or `qwen`.
- **Checkbox on (`usedOnly=false`)**: show every non-deprecated `model_pricing` row, even unused ones.
- **Deprecated rows never show**: they remain for historical pricing only.
- Hosted models always appear while not deprecated, which lets the table explain a hosted badge before the first event.

Implications:

| Intended user-visible behavior | Action |
| --- | --- |
| Free hosted model, show immediately | Add `Provider: "vllm"` zero-cost row |
| Paid unused model, hide from normal list | Add/refresh paid row; do not mark `vllm`; it appears only with the checkbox |
| Drop a model completely from the price list | `Deprecated: true` on the row; keep historical rates |
| Force historical events to keep pricing | Do not delete the row |
| Give model a discounted or subsidized effective price | Use `pricing_discount_policy`, not a false `$0` row |

`/api/v1/admin/pricing/refresh` re-seeds from the pricing refresh path in the metering service. Treat it as a production action, report the source and changed models, and require the usual approval.

## Policy impact matrix

A model addition is not complete just because inference works. Check every policy surface instead of assuming one global allowlist contains all models.

| Policy surface | Add behavior | Remove behavior |
| --- | --- | --- |
| Routing overlay | Add the exact ID to the intended envelope(s). This is the primary availability boundary. | Full retirement: delete it from both overlays. Policy-only narrowing: keep it and narrow the granting policy instead. |
| `external_metering.model_policy_check` | Leave enabled. Praxis calls metering before forwarding, and metering returns the caller's explicit model allowlist. | Full retirement: no model-specific edit is normally needed because the overlay no longer routes it. Policy-only narrowing: this is the enforcement point for restricted users; keep it enabled and correct the relevant policy instead. |
| Metering per-user/partner allowlists | Existing explicit lists do not automatically gain the new model. Add the exact ID only for cohorts intended to use it. No row/list means no per-user model restriction. | Full retirement: optionally append a replacement or scrub the ID from lists; overlay removal blocks access. Policy-only narrowing: keep approved existing users' rows and remove new/default grants; never silently rewrite rows. |
| `quota_policy.allowed_over_limit_models` | Only add the model if it may run after the monthly dollar gate closes. Free hosted models usually do not need it because their cost is $0. | Remove the exact ID when decommissioning, unless another route variant is still intended. |
| Monthly budget and QoS | No exemption by default. Budgeted paid traffic continues normally. Free hosted traffic must have a real zero-cost `model_pricing` row. | Keep zero-cost history. Do not make the removed model paid retroactively. |
| Discount policy | Only for negotiated EnMaaS discounts/subsidies. Apply to exact IDs or the documented prefix rules. | Remove or replace rules only if the model or its treatment is being retired; preserve historical audit/report interpretation. |
| MaaS CRD pairings | Conditional. The CRDs exist, but standalone EnMaaS primarily depends on Praxis overlays plus metering policy. Do not edit CRDs as a speculative substitute for routing. | Conditional. If the operating control plane confirms a MaaSModelRef/AuthPolicy/Subscription pairing is required, update it with the owner; otherwise leave CRDs out of the model-change checklist. |
| External partner reconciliation | For a newly approved hosted free model with broad partner access, extend the reconciler so existing partner allowlists gain the exact ID. | Policy-only narrowing: change the reconciler so it no longer appends the ID to new lists. Full retirement: remove or replace entries in a deliberate migration, not by ad-hoc production SQL. |
| Client defaults and docs | Update OpenCode/Codex/Claude harness docs only when users should select it. This is not an authorization boundary. | Remove it from defaults and docs when it stops working. |
| Monitoring and exporters | Confirm the new model emits metering events under the exact ID and the dashboard's model filters work. | Check dashboards and exporters that hard-code a model or hosted/free classification. |

### Concrete answers for Ergo and Astra

**Ergo, hosted free**

- Add to routing only after Curvebender confirms the provider/model ID and dialect support.
- Give it the zero-cost `vllm` pricing row. That is what keeps hosted traffic from being charged as paid traffic.
- Decide explicitly whether the external-partner cohort gets Ergo. If yes, extend the partner allowlist reconciler or use the admin/API allowlist path. If internal-only, do not.
- Do not add it to `allowed_over_limit_models` unless its effective price is not actually zero.
- No model-specific Prax policy filter edit is normally required.

**Astra 6.3, paid frontier**

- Add `gpt-6.3-astra` to the OpenAI routing candidate list if approved.
- Leave it budgeted. It counts toward the user's existing monthly limit and the OpenAI/provider QoS path.
- Add it to external partner allowlists only if those users are intended to spend on it.
- Add it to `allowed_over_limit_models` only if Product explicitly permits post-budget use.
- If LiteLLM or the deployed metering catalog does not carry its rate, update the catalog/refresh source before advertising it. Do not replace vendor pricing with a permanent zero or hand-authored rate.
- No Prax filter list or global hardcoded supported-model enum normally exists to add; the overlay and metering policy are the controls.

### DeepSeek: choose between policy-only narrowing and full retirement

**Policy-only narrowing — users keep access**

Use when the decision is “stop offering it broadly,” not “delete the model.”

Keep DeepSeek in both routing envelopes, keep the `vllm` zero-cost pricing row active, and narrow the granting policy:

- stop reconciler/default setup from adding `rits/deepseek-ai/DeepSeek-V4.1-Flash-1017` to new partner lists or broad onboarding bundles;
- keep explicitly approved existing users' rows intact;
- remove it from intentionally curated new-client defaults and onboarding docs;
- review quota over-limit and discount rules for broad/default grants;
- verify a retained user can call it and a new/default user cannot; and
- accept that `/v1/models` may still advertise it because discovery is global.

**Full retirement — no user should call it**

Use when DeepSeek should stop serving completely:

- remove the exact ID from both routing envelopes;
- remove it from any intentionally curated client defaults, onboarding docs, harness configs, and over-limit lists;
- review partner allowlists, per-user restrictions, discount rules, and setup/onboarding documentation for remaining grants; and
- mark the local pricing row `Deprecated: true` only when it should disappear from the dashboard price list, while keeping historical cost rows intact.

Do not delete pricing history in either path. A separately reviewed partner migration is required if DeepSeek access is to be moved to a replacement model.

## Policy checklist, condensed

Before add, ask:

- Is the model meant for everyone, an allowlist cohort, or nobody yet?
- Is it paid and counted against the existing monthly budget?
- Is it hosted/free and allowed to consume otherwise-unused capacity after budget close?
- Are external partner allowlists already explicit?
- Should it be accepted in `/v1/messages`, `/v1/chat/completions`, `/v1/responses`, or a restricted subset?
- Does the model support the parameters, reasoning mode, and context the gateway will send?
- Does the upstream have capacity and an egress authorization for EnMaaS?

Before removing or narrowing access, ask:

- Is this a full retirement, or only a removal from broad/default policies?
- Which users should retain access, and where is that explicit?
- Is there a per-user or partner allowlist we must preserve rather than delete?
- Should `/v1/models` still advertise it, or does the change require overlay removal?
- Is it still in any dashboard/default client bundle?
- Do we deprecate the price row, or keep it active because retained users still run it?
- Do we need a break-glass exception or a named substitute?

## Verification record

Attach this record to the enabling PR or change ticket:

```text
Model ID:
Class: hosted-free / frontier / retired
Owner and provider contact:
Routing PRs/commits:
Metering/pricing PRs/commits:
Applied to stages:
Applied to production:
/v1/models OpenAI envelope result:
/v1/models Anthropic envelope result:
Synthetic request result:
Metering event and cost result:
Partner allowlist result:
Rollback procedure tested or reviewed:
```

## Known drift and safety checks in December 2026

- The manifests in this repository historically drifted from live production. Do not trust `rendered/prod/enmaas.yaml` as proof of what is routed right now.
- Local command-line access used for enmaas namespace inspection may lack `get`/`list` permissions. If you cannot read the effective overlay, do not apply a change and hope; ask the owner holding the live deployment context.
- Live discovery has included models absent from an older committed overlay, such as `gpt-6.3-astra`. That is a signal that the deployed generation is newer than the snapshot, or that it was changed out-of-band and needs reconciliation.
- Use `/v1/models` and an approved synthetic request as evidence. Do not rely on a config diff alone.

## Reviewers should challenge

- Exact model IDs guessed from a friendly name
- Hosted model added without a `vllm` zero-cost row
- Frontier model given `$0` or missing from paid pricing
- One envelope updated but not the other
- A new provider credential represented as merely an overlay candidate
- Pricing row deleted instead of deprecated
- Partner access silently expanded
- “Available upstream” described as “approved by EnMaaS”
- Production verification performed on an unrelated stage key or endpoint
