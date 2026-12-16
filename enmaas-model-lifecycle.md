# EnMaaS model lifecycle cheatsheet

How to add or remove a model in EnMaaS without breaking routing, `/v1/models`, metering, pricing, or access policy.

> **Read the canonical runbooks first.** This cheatsheet is the decision map, not a replacement for them:
>
> - [Adding a Curvebender model](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-curvebender-models.md) — hosted models served through `cb-glm`
> - [Adding a first-party OpenAI model](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-openai-models.md) — OpenAI-dialect frontier models
> - [Model access rollout](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/operations/model-access-rollout.md) — catalog, roles, `Default`, `Platform admins`, and Safety Net policy
> - [Adding or removing an inference-probe model](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-probe-models.md) — synthetic monitoring after routing works
>
> All `pricetag-metering` paths in this guide refer to branch `main`. The repository default is now `v2`, which does not contain them. Do not open pricing-path implementation PRs against `v2`.
>
> The repository can drift from live production. If the live catalog or model-access control plane differs from the committed source, stop and reconcile before adding the next model.
>
> Never paste or commit provider credentials. Use the normal AppSRE/EnMaaS production path and stage/dogfood validation where it is valid for that provider.

## Model classes

| Class | Example | Cost | Typical upstream |
| --- | --- | --- | --- |
| Hosted, free | GLM 5.3, Muse Spark Open, Inkling 2 Small, Ergo | $0 in `model_pricing` | IBM Curvebender / LiteLLM (`cb-glm`) |
| Frontier, budgeted | OpenAI models | Paid, monthly budget enforced | OpenAI endpoint (`openai` cluster) |
| Retained but policy-limited | DeepSeek when existing users keep access | Keep routing/pricing; narrow grants | IBM Curvebender / LiteLLM |

“Hosted” in the dashboard and cost queries means `provider` is `vllm` or `qwen` in `model_pricing`; it is not inferred from `$0`.

## Source map

| Area | Where it lives | What to change |
| --- | --- | --- |
| Public routing and gateway `/v1/models` | `EnMaaS-opps/base/projects/enmaas/routing-overlays.yaml` | Add/remove the exact routing candidate and its `catalog` envelope |
| Metering model catalog | `EnMaaS-opps/base/projects/enmaas/model-catalog.yaml` | Regenerate with `make generate-model-catalog`; do not hand-edit |
| Upstream clusters and credentials | `EnMaaS-opps/base/projects/enmaas/praxis-config.template.yaml` | Add a cluster only for a genuinely new upstream or credential |
| Hosted local pricing | `pricetag-metering/internal/pricing/pricing.go` (branch `main`) | Add/deprecate a `LocalPrices()` row and keep its parity test in sync |
| Pricing display and cost | `pricetag-metering/internal/storage/` (branch `main`) | Usually no code change; add/deprecate the `model_pricing` row |
| Dashboard pricing modal | `pricetag-metering/internal/handler/pricing.go` (branch `main`) and `internal/dashboard/*.html` (also branch `main`) | Usually no change |
| Model-access roles | Metering service admin UI/API and `model_access_*` tables | Add the model to `Default`, `Platform admins`, or another intentionally granted role |
| Safety Net / post-cap | Metering `quota_policy.allowed_over_limit_models` | Verify `$0` models are already present (auto-derived); add explicitly only to align the admin-visible list |
| Partner restrictions | `partner_user_model_allowlists` in metering DB | Only if that legacy compatibility path is still in use; do not assume new models arrive there automatically |
| Client docs/configs | `redhat-et/ai-gateway-docs`, EnMaaS harness configs | Optional; never authorization |

---

## Case 1 — Ergo, hosted in Curvebender, free

Use the Curvebender runbook rather than a generic stage workflow:
[docs/adding-curvebender-models.md](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-curvebender-models.md).

### 1. Confirm it is approved and callable

Confirm:

- Exact model ID, including the `rits/` prefix
- Whether it accepts text only or text + image
- Supported envelopes: Chat Completions, Responses, Anthropic Messages
- Whether it emits reasoning tokens and its output/context limits
- Whether external partner users should get it (default: no; `Default` + `Platform admins` only)
- Curvebender confirms the shared `CB_LITELLM_API_KEY` can reach it

**Stage will not prove Ergo end-to-end.** The Curvebender upstream is not reachable from EnMaaS stage and rejects stage egress with an nginx-style HTTP 403. Validate the upstream using the VPN-proxy preflight from the runbook, or from a prod pod that has the approved egress path. Do not report “works” based on an nginx 403.

Ask Curvebender for the model’s metadata and run the documented direct model-list and completion checks before changing routing.

### 2. Add the two routing candidates

Add the same exact ID to both overlays unless the owner confirms otherwise:

```json
{
  "kind": "inference_model",
  "name": "rits/Amazon-FMR/Ergo",
  "site": "enmaas",
  "cluster": "cb-glm",
  "catalog": ["openai"],
  "owned_by": "curvebender"
}
```

and, for the unified/Anthropic envelope:

```json
{
  "kind": "inference_model",
  "name": "rits/Amazon-FMR/Ergo",
  "site": "enmaas",
  "cluster": "cb-glm",
  "catalog": ["anthropic"],
  "owned_by": "curvebender"
}
```

Do not add `provider`, `target_model`, or `paths` for a normal Curvebender model. The model ID passes through unchanged.

### 3. Regenerate and validate

Run the documented sequence in the correct environment:

```sh
make generate-model-catalog
make render-all
make render-app-sre
make validate
python3 scripts/test_render_integrity.py prod stage int
```

Verify:

- The routing candidate appears in both rendered ConfigMaps.
- Candidate counts are `praxis-routing-openai` 31 → 32 and `praxis-routing-unified` 13 → 14.
- `enmaas-model-catalog` contains `rits/Amazon-FMR/Ergo` in both `enmaas-openai` and `enmaas-anthropic`.
- No unrelated rendered files changed.

The metering catalog is generated from the routing overlays. If it is stale, `/v1/models` can look correct while model-access enforcement returns `403 model_not_allowed`.

### 4. Create the zero-cost row **before routing goes live**

Curvebender models are not reliably in LiteLLM. Without a `model_pricing` row, usage can fall back to a default paid rate and generate phantom spend.

The current runbook documents the repair-before-launch step: insert the exact ID with provider `vllm` and all-zero rates before applying the overlay. Use that procedure, in the affected environment’s database, rather than applying routing first and fixing pricing afterwards.

The durable guard is also code:

1. Add the exact ID to `LocalPrices()` in `pricetag-metering/internal/pricing/pricing.go` (branch `main`).
2. Update `TestLocalPrices_OpenRouterParity` in the same change.
3. Confirm the deployed metering image contains that code before relying on source-managed seeding.

Do not add Ergo to `LocalListPrices()` merely to give it a “savings” column; zero-rate models have no honest vendor-list baseline.

### 5. Update model access, not just routing

Follow [Model access rollout](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/operations/model-access-rollout.md).

For the known enablement sequence, see [EnMaaS-opps issue #84](https://github.com/redhat-et/EnMaaS-opps/issues/84).

Routing and the generated catalog make the model known, but they do not grant it to every role:

- Add the exact ID to `Default`, `Platform admins`, or another intentionally selected role through the admin UI/API. The role’s model list is a snapshot, not an automatic consequence of routing.
- Confirm restricted roles do not accidentally receive it.
- Verify the zero-cost automatic Safety Net entry for `rits/Amazon-FMR/Ergo` is already present; do not hand-add a duplicate. If the admin-visible list needs explicit alignment, add it deliberately with an approver.
- If legacy partner allowlists remain enabled for the target cohort, decide whether to widen them. Do not append a paid model broadly merely because the catalog now contains it.
- The static `enmaas-model-catalog` ConfigMap must contain the model, and the metering service must be restarted after it changes so its mounted catalog is re-read.

### 6. Deploy and validate

- Apply the scoped routing ConfigMaps, not an unrelated rendered whole namespace.
- Check the overlay watcher: OpenAI `candidate_count=32`; unified `candidate_count=14`.
- Apply the generated `enmaas-model-catalog`, then restart `deployment/metering-service`.
- Confirm `/v1/models` in each offered envelope.
- Run one approved request per envelope.
- Check `usage_events`: exact model, provider `cb-glm`, `status_code = 200`, `cost_usd = 0`.
- Test an explicitly restricted role to verify model-access enforcement and the Safety Net path.
- If the model is in the synthetic probe, follow [adding-probe-models.md](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-probe-models.md) after the gateway serves it.

---

## Case 2 — Astra, frontier and paid

There are multiple similarly named Astra variants and the live catalog has changed. **Do not assume `gpt-6.3-astra` exists in EnMaaS.** Before writing the PR, verify the exact ID from:

- LiteLLM’s model catalog: `litellm_provider`, `mode`, `supported_endpoints`, prices, and cache rates
- `/v1/models` with the intended stage/prod key
- The committed routing overlays and generated `model-catalog.yaml`
- The person approving its rollout and credential availability

If EnMaaS is approved to route OpenAI’s current Astra model, add one candidate to `praxis-routing-openai` only:

```json
{
  "kind": "inference_model",
  "name": "<verified-astra-model-id>",
  "site": "enmaas",
  "cluster": "openai",
  "catalog": ["openai"],
  "owned_by": "openai"
}
```

Do not add an Anthropic-envelope candidate. Do not guess a Vertex target model.

Then:

1. `make generate-model-catalog` and verify the intended envelope(s).
2. Verify LiteLLM pricing and the live `model_pricing` row.
3. Do **not** add the model to `LocalPrices()` or make it `$0`.
4. Follow the first-party OpenAI runbook:
   [docs/adding-openai-models.md](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-openai-models.md).
5. Apply the scoped ConfigMap, then apply/restart the metering catalog if model access is enrolled.
6. Add the model to `Default`, `Platform admins`, or another intentionally selected role. Adding it to `Default` makes it broadly available; do that only if that is the approved behavior.
7. Keep paid usage on the existing monthly budget. Do not add it to the Safety Net list unless product explicitly approves post-cap access.
8. Test with stage/approved keys, then prod using an existing key according to the runbook. Do not mint production keys casually.
9. Check paid usage has non-zero cost in `usage_events`.

If LiteLLM lacks the exact ID or required cache prices, update the pricing source or obtain an approved explicit rate-table change first. Do not hide the gap with a permanent zero.

---

## Adding or changing genuinely new upstream infrastructure

Only add upstream infrastructure when no existing cluster can safely reach the provider.

1. Obtain endpoint, port, TLS/SNI, dialect, credentials, allowed egress source, limits, and provider denial behavior.
2. Create credentials out-of-band; never commit them.
3. Make the smallest `praxis-config.template.yaml` change: cluster, credential injection, TLS/SNI, and only the filters required by the dialect.
4. Preserve EnMaaS’s filter chain; do not fork a parallel path for one model without an architecture decision.
5. If it is hosted and free, give it the same treatment as `cb-glm`: zero-cost `model_pricing`, correct hosted marker, dashboard visibility, QoS review, and Safety Net verification.
6. If it is a new provider/class, check QoS provider gates and monitoring before rollout.
7. For path-limited providers such as Gemini, use explicit `paths`; do not expose unsupported endpoints.

---

## Policy-only narrowing — retain existing users

Use this to stop offering a model broadly while retaining service for approved users, for example DeepSeek.

This is different from unpublishing the model.

1. **Keep routing and pricing**
   - Leave the exact candidate in the envelopes it should continue serving.
   - Do not deprecate its `model_pricing` row.
   - Do not delete the upstream cluster.
2. **Narrow the intended default/role**
   - Remove the model from the default offering contract, not merely from a document.
   - In the current role-based model-access control plane, remove it from `Default` and any role that means “broad/default access.”
   - Retain it only in an explicitly approved role or restricted grant.
   - If legacy partner allowlists are still authoritative for the cohort, stop their reconciliation from appending the ID to new broad lists.
3. **Preserve existing explicit grants**
   - Inventory `partner_user_model_allowlists`, role assignments, quotas, and subscription references before changing anything.
   - Keep approved existing users intact.
   - Do not blanket-delete or blanket-add rows merely to make policy “look clean.”
4. **Accept discovery behavior**
   - Gateway `/v1/models` is global by routing overlay. Policy narrowing does not hide the model from discovery.
   - Per-user `403 model_not_allowed` can be enforced while everyone still sees the model advertised.
   - If the model must disappear from `/v1/models`, remove routing. That is retirement, not policy narrowing.
5. **Verify both paths**
   - An explicitly approved existing user/role can call it.
   - A user without that role is denied by the model-access path.
   - Dashboard and usage accounting still use the exact same model ID.

`database/allowlist-reconciler.yaml` is not presented here as available on `main`. Reviewers have noted it exists only on `feat/model-access-prod-prep`; do not instruct operators to apply it until it is merged and current. Prefer the runbook-backed admin/API path or a separately reviewed migration.

## Full retirement

Use only when nobody should call the model:

1. Remove the exact candidate from both routing envelopes.
2. Run `make generate-model-catalog`; do not leave `/v1/models` or the metering catalog exposing a deleted candidate.
3. Apply the generated ConfigMap and restart `metering-service` if the enforced catalog changed.
4. Remove the model from intended roles and the Safety Net list unless a zero-cost grant is still deliberately allowed.
5. Remove it from client defaults, onboarding docs, harness configs, and partner/default grants.
6. Do not delete historical events or audit rows.
7. Mark local pricing `Deprecated: true` only if the price list should stop advertising it; historical cost remains calculable.
8. Verify `/v1/models`, model-access denial, and price-list behavior.

---

## Pricing-list semantics

The dashboard checkbox is:

> Show price list for unused models too

Behavior:

- **Default:** models present in `usage_events`, plus hosted rows whose provider is `vllm` or `qwen`.
- **Checkbox on:** every non-deprecated price row is shown.
- **Deprecated:** hidden everywhere; kept for historical pricing.
- Hosted rows remain visible until deprecated so users understand the hosted badge before first use.

| Intended behavior | Action |
| --- | --- |
| Free hosted model, show immediately | `Provider: "vllm"` zero-cost row, seeded before routing |
| Paid unused model, show only with checkbox | Paid, non-`vllm` pricing row |
| Remove from price list but retain history | `Deprecated: true`; never delete the row |
| Keep historical events priced | Keep the row; mark deprecated, not deleted |
| Give a model a discounted rate | Use discount policy; do not falsify base pricing |

`/api/v1/admin/pricing/refresh` is a production action. Report source, changed rows, and approver.

## Policy matrix

| Surface | Add | Policy narrowing | Full retirement |
| --- | --- | --- | --- |
| Routing overlay | Add exact ID to the intended envelope | Keep routed | Remove from both envelopes |
| Generated model catalog | Regenerate with `make generate-model-catalog` | Keep only if model remains callable | Regenerate so it disappears |
| Metering service | Restart after catalog ConfigMap change | Restart only if catalog changed | Restart after removal |
| Model-access roles (`Default`, `Platform admins`, etc.) | Grant intentionally | Remove from broad/default roles; retain in explicit roles | Remove from all intended roles |
| Safety Net `allowed_over_limit_models` | Verify `$0` models are already present (auto-derived); add explicitly only to align the admin-visible list | Preserve only if retained access requires it | Remove unless a break-glass exception remains |
| Partner allowlists | Use only if that legacy compatibility path applies | Preserve explicit grants; stop adding broad defaults | Remove/migrate via audited process |
| Discounts | Use only for EnMaaS negotiated treatment | Preserve or remove intentionally | Remove or replace with audit awareness |
| MaaS/CRDs | Do not edit speculatively; confirm enforcement source first | Narrow only the confirmed source | Remove only the confirmed source |
| Probe inventory | Add after routing, using the probe runbook | Do not probe a model intentionally withheld from new users unless monitoring is intended | Remove and pin back |

## Review checklist

- Exact model ID came from the provider/catalog, not a friendly name
- Curvebender verification happened through the VPN-documented proxy or prod pod—not stage
- `model_pricing` contained the zero-cost row **before** routing went live
- `make generate-model-catalog` ran and the committed catalog is current
- Metering service restarted after the model catalog changed
- Intended role was granted; restricted roles were not changed accidentally
- Safety Net treatment is explicit, not inherited accidentally
- Paid model is not given a false zero-price row
- Frontier model has nonzero pricing and usage cost
- `/v1/models` was verified in every routed envelope
- Existing files were not hand-edited to bypass generated catalog checks
- Production validation used the approved key path, not casual production minting
- The enabling ticket/PR records who approved the role grants and Safety Net change
