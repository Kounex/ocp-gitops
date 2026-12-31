# AI lab (OpenShift AI + Lightspeed)

A CPU-only showcase. OpenShift AI serves a small GGUF model with llama.cpp in
`showcase-models` (InferenceService `qwen3-cpu`, public Route
`qwen3-cpu-showcase-models.apps.ocp.kounex.com`, API-key protected). A
ModelRegistry `showcase-registry` with its own PostgreSQL records it, and
Lightspeed uses it as its LLM provider.

Installed by hand on 2026-11-12, in Git since 2026-11-26. Argo apps:
`openshift-ai-operator-app`, `lightspeed-operator-app`, `openshift-ai-app`,
`lightspeed-app`, `ai-showcase-app`. Manifests: `manifests/operators/{redhat-ai-catalog,openshift-ai,lightspeed}/`
and `manifests/configs/{openshift-ai,lightspeed,ai-showcase}/`. Origin and
replay notes (local only): `docs/private/ai-lab.md`.

The short rules are in `AGENTS.md` → "AI lab". The detail:

## Manifests

- **The manifests are the hand-applied objects verbatim** (their kubectl
  last-applied configuration) plus Argo annotations. Client-side apply on
  purpose: operator-defaulted fields stay outside the three-way diff.
- **Keep the literal names.** Hash-suffixed ConfigMaps and versioned Job names
  are referenced by the Jobs, and a Job spec is immutable, so changing a Job
  means a new Job name. Completed Jobs stay; if one is deleted, selfHeal runs
  it again (download, registry registration, smoke test; all idempotent).
- **Prune=false** on the Namespaces, OperatorGroups, Subscriptions, DSCI,
  DataScienceCluster, OLSConfig, PVCs, ModelRegistry, InferenceService and
  Jobs. Removing them from Git leaves them running; delete by hand if that is
  meant. Never add `Replace`/`Force` here.
- **`model-catalog-sources`** is also applied by the model registry operator.
  If Argo and the operator start fighting over it, add a targeted
  `ignoreDifferences` (+ `RespectIgnoreDifferences=true`) as `oauth-app` does.

## CPU workarounds are policies

MutatingAdmissionPolicy `showcase-ai-cpu-reservations` caps the CPU requests
of AI pods at creation: 10m in `redhat-ods-applications`,
`rhoai-model-registries` and `mcp-demo`, 50m for the gateway pods (`istiod`,
`kube-auth-proxy`, the data-science and `mcp-demo` gateways). Do not lower the
50m: those pods autoscale at 70-80% of their request, and at 10m a few
millicores of use added replicas (2026-12-31). MutatingAdmissionPolicy
`showcase-lightspeed-cpu-threads` limits Lightspeed's threads.
Removing either pushes requests past the CPU budget on the next pod restart.
Subscriptions and OLSConfig also carry small requests.

## MLflow

`openshift-ai-app` enables the MLflow operator in `default-dsc` and owns the
cluster-scoped `MLflow/mlflow` resource. The operator runs one tracking-server
replica in `redhat-ods-applications`, with SQLite on a 10 GiB `lvms-vg1` volume.
This demo exposes only the `showcase-app` workspace and uses the existing
authenticated OpenShift AI gateway. The tracking server serves artifacts from
the same volume.

Verify the operator, server and bound volume before the demo. In the OpenShift
AI dashboard, open **Applications → MLflow** and select `showcase-app`.

## InferenceService

Editing the InferenceService restarts the model: KServe copies its annotations
into the predictor pod (strategy Recreate). Git carries
`serving.kserve.io/deploymentMode: Standard`, the value the webhook stores for
`RawDeployment`; writing `RawDeployment` makes the app OutOfSync forever.

## Images

Images are pinned by digest only (as installed), and `renovate.json5` disables
Renovate for `manifests/configs/{ai-showcase,openshift-ai}/`: a digest bump
would hit immutable Job specs or swap the model runtime. Moving to readable
`tag@sha256` pins restarts those pods; do it with the next deliberate
model/runtime change, by hand.

## Secrets

From Doppler since 2026-11-26 (created by hand on 2026-11-12, then adopted by
ESO with the same values). Doppler `ocp/main`:

| Doppler key | Secret (namespace/name) | Keys |
|---|---|---|
| `AI_LAB_MODEL_API_KEY` (one key, shared) | `showcase-models/model-api-key` | `api-key` |
| | `openshift-lightspeed/showcase-model-credentials` | `apitoken`, `OPENAI_API_KEY` |
| `AI_LAB_REGISTRY_DB_PASSWORD` | `rhoai-model-registries/showcase-registry-db` | `database-password` |

ExternalSecrets: `manifests/configs/ai-showcase/apps/external-secrets.yml`
(wave 105) and `manifests/configs/lightspeed/apps/external-secret.yml`
(wave 130).

**Rotating:** change the value in Doppler. ESO refreshes within the hour (or
annotate the ExternalSecret `force-sync=$(date +%s)`). For the API key, then
restart the predictor and the Lightspeed app server. The registry DB password
also has to be changed inside PostgreSQL first.

## Fresh cluster

Not rehearsed. Order: catalog → operators (wait for the CSVs and CRDs) →
`openshift-ai-app` (creates `rhoai-model-registries`, which the registry
ExternalSecret needs; Argo retries until it exists) → `ai-showcase-app` →
`lightspeed-app`. CRs carry `SkipDryRunOnMissingResource=true`.
`rhoai-model-registries` is created by the operator from the DSC, not by Git.
