# EnMaaS model lifecycle cheatsheet

**A model is ready when the right users can call it and the ledger charges the right amount.** A listing in `/v1/models`, a successful request, or a merged PR proves only part of that.

| Goal | Routing and catalog | Pricing | Access |
| --- | --- | --- | --- |
| Add Ergo (hosted) | Both dialects | Verify all four rates are zero **before routing** | Grant approved roles; verify Safety Net |
| Add Astra 6.3 (frontier) | OpenAI only | Verify imported paid rates **before routing** | Normal budget; no automatic partner grant |
| Narrow DeepSeek to approved users | Keep both | Keep active | Preserve explicit grants, remove broad grants, verify enforcement |
| Retire for everyone | Remove every route and alias; regenerate catalog | Preserve historical rates | Remove grants and update clients and probes |

For an addition, follow steps 1–6. For access changes or retirement, start with [removal scenarios](#removal-scenarios). Record the exact case-sensitive public ID, audience, supported endpoints, owner and rollback revision per environment. Keep credentials and user data out of review evidence.

## 1. Confirm the provider and API paths

- **Curvebender:** follow [adding Curvebender models](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-curvebender-models.md) and the [Ergo checklist](https://github.com/redhat-et/EnMaaS-opps/issues/84). Confirm the upstream listing and a bounded completion through the documented VPN proxy or approved production-pod preflight. The documented stage egress restriction returns an nginx HTML 403. Validate configuration and policy in stage; that 403 proves neither successful inference nor a policy denial. Verify the actual AppSRE target's connectivity before scheduling probes.
- **First-party OpenAI:** follow [adding OpenAI models](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-openai-models.md). Verify the exact vendor ID, upstream entitlement, supported endpoints and rates. Compare both live discovery and committed overlays before adding a candidate. A provider announcement or LiteLLM entry alone does not establish EnMaaS availability.
- **New backend:** review endpoint, TLS/SNI, egress, credential references, translation, QoS and usage parsing in the active Praxis templates. For path-limited models, restrict `paths` to supported endpoints (e.g. Gemini Chat Completions). Reuse existing clusters where applicable.

## 2. Verify pricing before exposing traffic

Use `pricetag-metering` **branch `main`** for the deployed pricing code; the repository default is `v2`. A source merge does not change a running image or prove that the target database is seeded.

**Free hosted model:** add the exact ID to [LocalPrices()](https://github.com/redhat-et/pricetag-metering/blob/main/internal/pricing/pricing.go), update `TestLocalPrices_OpenRouterParity` in `internal/pricing/pricing_test.go`, and run `go test ./internal/pricing/...`. Leave `LocalListPrices()` unchanged.

```go
{Model: "rits/Amazon-FMR/Ergo", Provider: "vllm"},
```

Track the released image containing the change through `METERING_IMAGE_REPOSITORY` and `METERING_IMAGE_DIGEST` in the relevant EnMaaS-opps environment parameters. Verify the running digest. Have the authorized operator pre-seed the row per the Curvebender runbook §6 in **each target database**. An insert with `ON CONFLICT DO NOTHING` leaves an existing incorrect row unchanged. Read it back.

**Paid frontier model:** metering imports supported LiteLLM prices on startup or approved pricing refresh. The bundled fallback can lag. Verify provider, input, output, cache read/write and applicable discounts against the approved rates. A normal paid GPT model needs no `LocalPrices()` entry. If missing, refresh or correct the pricing source and verify again before promotion.

```sql
SELECT model, provider, input_cost_per_mtok, output_cost_per_mtok,
       cache_read_cost_per_mtok, cache_write_cost_per_mtok, deprecated
FROM model_pricing
WHERE model IN ('rits/Amazon-FMR/Ergo', 'gpt-6.3-astra');
```

**Stop if a row is missing, deprecated or wrong.** Expect `vllm` and four zeros for Ergo, `openai` and approved paid rates for Astra. Missing rows can incur fallback charges. Client-side `$0` settings do not control the ledger.

## 3. Prepare the EnMaaS-opps PR

Edit [routing-overlays.yaml](https://github.com/redhat-et/EnMaaS-opps/blob/main/base/projects/enmaas/routing-overlays.yaml) on current `main`. Each candidate uses `kind: inference_model`, `site: enmaas` and the exact public ID as `name`. For these pass-through examples omit `provider`, `target_model` and `paths`.

| Name | ConfigMap | Cluster | `catalog` | `owned_by` |
| --- | --- | --- | --- | --- |
| `rits/Amazon-FMR/Ergo` | `praxis-routing-openai` | `cb-glm` | `["openai"]` | `curvebender` |
| `rits/Amazon-FMR/Ergo` | `praxis-routing-unified` | `cb-glm` | `["anthropic"]` | `curvebender` |
| `gpt-6.3-astra` | `praxis-routing-openai` | `openai` | `["openai"]` | `openai` |

```sh
make generate-model-catalog
make render-app-sre
make validate
git diff --check
```

- Review `base/projects/enmaas/model-catalog.yaml`, both `rendered/app-sre-{stage,prod}/praxis-ai/` and `metering-service/` outputs. Commit the generated changes with their source. Never edit generated YAML by hand. [#101](https://github.com/redhat-et/EnMaaS-opps/pull/101) removed standalone render targets.
- Check the actual candidate IDs, clusters and dialects in the plain and mounted A/B overlays. For Friday's **combined** change OpenAI went 31 → 33 and unified 13 → 14. For future changes calculate the delta from the target's current pin.
- When the envelope revision check fails, compare the rendered candidate sets against the intended change first. Update only the affected `ROUTING_ENVELOPE_DIGESTS` in `scripts/test_qos_config.py` from the verified generated revisions and rerun `make validate`. Keep the guards enabled.

## 4. Promote through AppSRE

**Merging EnMaaS-opps does not deploy it.** Follow the [operations guide](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/enmaas-operation-guide.md). The image digest selects the binary; the app-interface `ref` selects the Git revision of the rendered manifests.

1. Fork [service/app-interface](https://gitlab.cee.redhat.com/service/app-interface) on internal GitLab. Add the verified `@AppSRE_Bot` as **Maintainer on your fork**. Start a branch from the latest upstream `master` and push to your fork. Target `service/app-interface:master`.
2. After the ops PR merges, obtain the full **merged** SHA, for example `gh pr view 103 -R redhat-et/EnMaaS-opps --json mergeCommit --jq '.mergeCommit.oid'`. Verify it on `main`. Never guess the suffix, use the PR head, or reuse a historical pin.
3. In [data/services/enmaas/cicd/saas.yaml](https://gitlab.cee.redhat.com/service/app-interface/-/blob/master/data/services/enmaas/cicd/saas.yaml), record each current `resourceTemplates[].targets[].ref` by name. Compare **each old pin** to the merge SHA in EnMaaS-opps: `git diff OLD_SHA NEW_SHA -- rendered/app-sre-prod/metering-service/` (substitute the actual refs and target directory). Stage and production may start from different commits. Review intervening route, certificate, SSO, image and policy changes too.
4. Update only the intended targets. If promoting a coordinated set, explain every component in the MR. Avoid global search-and-replace. Promote stage first, verify it, then request production approval. A combined MR changes both environments on reconciliation; it does not give you a stage validation gate.

| Rendered content | Stage target | Production target |
| --- | --- | --- |
| Praxis routing overlays | `praxis-ai-stage` | `praxis-ai-production` |
| Generated catalog, metering image and enforcement | `metering-service-stage` | `metering-service-production` |
| Platform resources, if affected | `platform-stage` | `platform-production` |
| MaaS API, if affected | `maas-api-stage` | `maas-api-production` |

5. Name the environments in the MR title. Link the source PRs, old/new refs, pricing evidence, expected access behavior and rollback. Check the actual draft state, AppSRE Bot diff links, validation and required approvals. If the bot reports missing fork membership, correct it and comment `/retest`. Recheck CI against the latest commit.
6. After merge, verify AppSRE reconciliation and the running resources in the intended namespace (`enmaas-stage` or `enmaas-production`; confirm against the target). Verify the active Praxis slots loaded the expected revisions. Routing overlays hot-reload; the role picker has a separate import step.

## 5. Sync the role picker and check enforcement

Follow the [model access rollout](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/operations/model-access-rollout.md). Gateway discovery, the admin picker, role grants and actual enforcement are separate checks.

1. Confirm the live `enmaas-model-catalog` ConfigMap and the mounted `MODEL_CATALOG_FILE` (`/etc/praxis-catalog/praxis.yaml`) contain the new IDs. A stale mount will import old data.
2. The picker reads `catalog_models`. Use **Admin → Model access → Import catalog** where available (`POST /api/v2/tenants/default/model-access/catalog/sync`, authorized admin). Alternatively, an approved `metering-service` rollout imports on startup. A ConfigMap-only change does not trigger a rollout; changing the Deployment environment does. Check `model catalog synced` or `model catalog sync failed` on startup. Refresh the picker and search for each exact ID. No manual catalog SQL is needed.
3. Grant via the admin UI/API only to approved roles. `Default` and `Platform admins` are snapshots; import does not grant access. Check direct grants, additional roles, exclusions and restrictions in effective access. AI Budget Help's per-user allowlist narrows existing access; it cannot grant a missing model. Preserve partner restrictions unless explicitly approved.
4. Check the **API deployment**, not `metering-rollup`. Inspect the desired mode and running pods separately using an explicit context and namespace:

```sh
oc --context "$CTX" -n "$NS" get deploy metering-service \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="metering-service")].env[?(@.name=="MODEL_ACCESS_ENFORCEMENT")].value}{"\n"}'
oc --context "$CTX" -n "$NS" rollout status deployment/metering-service
oc --context "$CTX" -n "$NS" get pods -l app=metering-service \
  -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.containers[?(@.name=="metering-service")].env[?(@.name=="MODEL_ACCESS_ENFORCEMENT")].value}{"\n"}{end}'
```

| `MODEL_ACCESS_ENFORCEMENT` | Entitlement behavior |
| --- | --- |
| `off` | Legacy checks only; removing a role grant alone will not block the model |
| `observe` | Records `would_allow` / `would_deny`; legacy decision remains authoritative |
| `enforce` | Applies the effective role decision alongside quota checks |

For role-based restrictions require `enforce` on all serving replicas. Confirm Praxis uses the policy decision for each listener and check `metering_model_access_decisions_total` during tests. An empty metric alone is inconclusive. If mode needs changing, review `clusters/app-sre-{stage,prod}/params/enmaas.params`, render, validate and promote through AppSRE. Follow `off` → `observe` → `enforce` with catalog, subject and role parity checks before enabling denials. A role edit alone needs no restart.

**Safety Net:** verify zero-cost models are automatically eligible after the dollar cap; avoid duplicate manual entries. Check explicit `allowed_over_limit_models` exceptions separately. Paid Astra stays budgeted. Token limits and model authorization still apply to hosted requests.

## 6. Verify and publish

- Check `/v1/models` with the OpenAI and Anthropic envelopes independently. Use approved test identities for one bounded call per supported path: Chat Completions, Responses where supported, and Messages for dual-dialect models. Allow reasoning headroom for Ergo. Check the returned ID, usable content and usage counters.
- Test an entitled user and a restricted user. Expect successful inference for the former where the upstream is reachable and a gateway policy denial (`model_not_allowed`) for the latter. Record the reason, not just the HTTP status. A catalog listing is not authorization evidence.
- Check the new events in the target environment. Confirm Ergo uses **`cb-glm` in events** but **`vllm` in pricing** and costs exactly zero. Check Astra against expected token rates and discounts, not just a nonzero total.

```sql
SELECT timestamp, model, provider, status_code, prompt_tokens, completion_tokens,
       cached_input_tokens, cache_creation_tokens, cost_usd
FROM usage_events
WHERE model IN ('rits/Amazon-FMR/Ergo', 'gpt-6.3-astra')
  AND timestamp >= :rollout_start
ORDER BY timestamp DESC LIMIT 20;
```

Bind `:rollout_start` to the rollout timestamp and match each test event. **If free usage shows a charge**, pause expansion, verify the exact rate row, correct it through the approved pricing process and retest. Costs may be frozen at insert. Quantify affected users and the time range, then request a scoped historical correction and reconcile rollups, monthly spend and affected budgets. A restart or client config edit cannot undo past charges.

- **Clients:** update [harness-configs](https://gitlab.cee.redhat.com/global-engineering/harness-configs) mapping, metadata cache, client recipes, docs and smoke coverage. Check the optional subsidy mapping if used. Run `just models-check`, `just models-test` and `just build`. Check hand-maintained OpenCode provider/agent entries separately from automatic version pins. Verify the published Pages recipe after the main pipeline succeeds.
- **Monitoring:** follow [adding/removing probe models](https://github.com/redhat-et/EnMaaS-opps/blob/main/docs/adding-probe-models.md). Ensure the probe identity is entitled and the endpoint reachable. Promote inventory separately via `saas-enmaas-synthetics.yaml`; `saas-tests.yaml` and `saas-dashboards.yaml` have separate pins. Verify a published batch and alerts.

## Removal scenarios

**Policy only (DeepSeek):** keep `rits/deepseek-ai/DeepSeek-V4.1-Flash-1017` routed, cataloged and priced. Inventory effective access and establish the approved users' explicit grants **before** removing broad grants from `Default` or other roles. Review partner provisioning and client defaults. Test a Default-only user (denied) and an explicitly retained user (allowed). An admin-only test is insufficient. Discovery can still list the model. Change the probe if its identity loses access.

**Full retirement:** migrate clients and probes first. Remove grants, partner references and explicit post-cap exceptions. Remove all candidates and aliases from the relevant overlays, regenerate, validate and promote as above. Verify absence from discovery and rejection of direct requests on every former path. Catalog sync **upserts** and does not prune absent rows; verify stale picker entries separately with the catalog owner. Retain pricing, audit and usage history.

**Price-list behavior:** the default view includes non-deprecated hosted rows (`vllm`/`qwen`) and models with recorded usage. **Show price list for unused models too** (`?used=0`) includes all non-deprecated rows. `Deprecated: true` hides a row in both price views. A previously used or hosted model cannot be made checkbox-only by removing a grant or setting this flag. That requires a separate display change.

**Rollback:** restore the previous approved grants for a policy-only change. For a failed launch, revert affected AppSRE refs to their recorded good revisions, verify overlay reload and reimport the prior catalog, then reconcile grants and stale rows. Keep valid pricing and history. Treat any rollback of enforcement as a separate access decision because it can reopen restricted models.

## Review checklist per environment

- [ ] Record source PRs, released image digest, previous and proposed refs, promotion MR and rollout status.
- [ ] Verify the actual price row before routing and the event cost after routing.
- [ ] Check both gateway catalogs, the admin picker and effective grants independently.
- [ ] Verify enforcement on all API pods, one allowed request, one expected denial and post-cap behavior.
- [ ] Confirm client defaults, probe coverage, rollback owner and any historical pricing correction.

## Worked example: December 18, 2026

Use these reviews for context, not as current deployment pins. Check live state independently.

| Change | Source review | Promotion or follow-up |
| --- | --- | --- |
| Ergo zero-cost seed and test | [pricetag-metering #212](https://github.com/redhat-et/pricetag-metering/pull/212) | Verify released digest and database rates independently |
| Ergo + Astra 6.3 routing and generated catalog | [EnMaaS-opps #103](https://github.com/redhat-et/EnMaaS-opps/pull/103) | [app-interface !224605](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/224605) |
| Intervening dashboard route/cert change | [EnMaaS-opps #104](https://github.com/redhat-et/EnMaaS-opps/pull/104) | [Stage !224606](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/224606); compare production separately |
| Role enforcement | [EnMaaS-opps #105](https://github.com/redhat-et/EnMaaS-opps/pull/105) | [app-interface !224608](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/224608) |
| Probe replacement | [EnMaaS-opps #106](https://github.com/redhat-et/EnMaaS-opps/pull/106) | Verify separate synthetics pin |
| Client catalogs and OpenCode provider | [harness-configs !31](https://gitlab.cee.redhat.com/global-engineering/harness-configs/-/merge_requests/31) | [OpenCode !32](https://gitlab.cee.redhat.com/global-engineering/harness-configs/-/merge_requests/32) |
