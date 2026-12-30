# ocp-gitops

Everything that runs on the single-node OpenShift cluster `ocp.kounex.com`,
deployed by OpenShift GitOps (Argo CD) from this repo. Push to `main` and Argo
syncs it.

Agents and anyone operating the cluster: read [AGENTS.md](AGENTS.md) first.

## What's in here

| Path | What |
|---|---|
| `_init/` | One-time bootstrap: the OpenShift GitOps operator Subscription and cluster-wide rights for the Argo controller. |
| `cluster/` | One-time bootstrap: the three `bootstrap-*` Applications. `event/` is the retired workshop cluster ([README](cluster/event/README.md)). |
| `environment/` | AppProjects and the three "manager" Applications that read `manifests/`. |
| `manifests/operators/` | Operator Subscriptions: `external-secrets` (Red Hat ESO, `stable-v1`), `cert-manager` (Red Hat), `lvm-storage` (channel follows the OpenShift minor), `openshift-ai` (`rhods-operator`, channel `beta`, from the [additional AI lab catalog](manifests/operators/redhat-ai-catalog/README.md) `redhat-ai-catalog`: a v4.22 catalog next to the cluster's default ones, installs no operator), `lightspeed` (`lightspeed-operator`, channel `stable`). |
| `manifests/configs/` | Cluster configuration: `external-secrets` (ExternalSecretsConfig + Doppler store), `oauth` (htpasswd IdP + login pages built from `apps/login-theme/*.html`), `gitops` (ArgoCD CR, GitopsService, ntfy notifications), `cert-manager` (Let's Encrypt via Cloudflare DNS, API + wildcard certs), `lvm-storage`, `cpu-reservations` (caps the CPU requests of operator pods), `cloudflared` (Cloudflare Tunnel `ocp`, rules in `apps/config.yaml`), and the AI lab: `openshift-ai` (DSCI, DataScienceCluster, dashboard config, CPU hardware profile, llama.cpp runtime template, model catalog, CPU admission policy), `lightspeed` (OLSConfig, thread policy), `ai-showcase` (the CPU model showcase, see [docs/ai-lab.md](docs/ai-lab.md)). |
| `manifests/apps/` | Workloads: `it-tools`, [`ctfd`](manifests/apps/ctfd/README.md) (`otq.apps.ocp.kounex.com`, Open Tech Quest frontend/plugin on CTFd + MariaDB + Redis). |
| `tools/` | Manifest validation (also run in CI). |

## Bootstrap a fresh cluster

```sh
oc apply -k _init                     # GitOps operator + controller rights
# wait until the openshift-gitops namespace and Argo CD are running
oc apply -k cluster/operators
oc apply -k cluster/day1
oc apply -k cluster/day2
```

From there Argo CD installs the operators, then the cluster configuration,
then the apps (sync waves order them). Secrets come from Doppler through
External Secrets, so the Doppler token Secret has to exist before the secret
store can work.

## Validate locally

```sh
tools/validate.sh   # needs kustomize and kubeconform on PATH
```

The same check runs on every push and pull request
(`.github/workflows/validate.yml`). Renovate keeps image and chart versions
current and merges minor and patch updates once that check passes.
