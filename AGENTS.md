# ocp-gitops

Argo CD source of truth for the single-node OpenShift cluster `ocp.kounex.com`
(apps under `*.apps.ocp.kounex.com`). Every push to `main` deploys. The
cluster runs as a VM on the big Hetzner host. Host facts, VM
size, SSH access and the cert-expiry recovery after a long shutdown are in
the private it-env repo: `~/agent/it-env/docs/machines/hetzner.md`. Read that
before touching the VM. Read current versions live (`o get clusterversion`,
`o get csv -A`); this file does not track them.

## Rules
<!-- [doc:removing-apps] -->

- **This repo is public, and stays public.** Nothing secret goes in here: no
  passwords, tokens, JWT secrets, DSNs with credentials, or private notes.
  Secrets come from Doppler through External Secrets
  (`ClusterSecretStore/doppler`). Private notes and audits go in the
  gitignored `docs/private/`.
- **Git first.** Change the repo, push to `main`, let Argo sync. A manual change
  on the cluster is break-glass only. Mirror it to Git in the same session, or
  list it under "Not in Git" below.
- **CI must pass.** `.github/workflows/validate.yml` runs `tools/validate.sh`
  (kustomize build + kubeconform). Run it before pushing when you can.
- **Image tags:** exact, readable versions, never `latest` (fleet rule in
  `it-env/docs/fleet-agents-shared.md` → Image tags). CTFd overlays pin
  `newTag: X.Y.Z@sha256:...` for init and runtime together. The AI lab is the
  exception (digest-only pins, see "AI lab").
- **CTFd rollout policy (owner, 2026-11-20):** playground (`prod`,
  `ctfd-app`) is the maintained instance and holds the completed-event living
  snapshot. CTFd changes (Renovate proposes image updates) need review and a test
  there. Deploy tested releases to playground only, preserving stored event
  data, exact image pins and resources; verify Argo and site version. No
  rehearsal is active; the old workshop is no rollout or promotion target.
- **Updates:** Renovate (Saturdays) automerges minor/patch/digest image and
  chart updates after CI passes; majors wait as PRs. Nothing updates the
  OpenShift version itself: z-streams on the ClusterVersion channel are applied
  by hand, a new minor is a channel change (channel: "Not in Git"). Operator
  subscriptions are `Automatic` within their channels.
- **CPU budget:** 7.5 CPU allocatable. The scheduler counts **requests**, not
  usage. Check before adding workloads:
  `oc describe node master-0 | grep -A5 "Allocated resources"` (5.4 of 7.5
  requested, checked 2026-12-31). A cluster update needs 2 CPU of requests free,
  so keep the total under 5.5. Keep requests small; limits can stay
  generous. Operator pods in `openshift-operators` and
  `external-secrets-operator` are capped at 25m on creation by
  `manifests/configs/cpu-reservations/`; add a namespace there when a new
  operator reserves far more than it uses. AI demo pods have their own cap (AI
  lab, below). OpenShift's own components are left alone.
- **Removing an app deletes it.** Workload apps (`manifests/apps/*`) carry the
  `resources-finalizer`: deleting the line in `manifests/apps/kustomization.yml`
  deletes the app's resources, **PVCs included**. Config and operator apps do
  **not** carry it on purpose: removing one leaves its resources running
  unmanaged. Clean those up by hand if that is the intent.
- **Never let Argo delete itself or cluster singletons.** The ArgoCD CR,
  GitopsService and NotificationsConfiguration have `Prune=false`. Moving a
  resource between Applications whose old owner prunes needs `Prune=false`
  first (push, sync), then the move.
- **NAS duplicates:** bracket, nayris, muse and update-day run on the NAS
  (`/volume1/docker/...`) and were removed from here on 2026-10-22. Do not
  bring a cluster copy back while the NAS one shares its tokens (update-day
  shares its Discord token).
- **Retired workshop scaffolding:** `cluster/event/` and overlay `event` stay
  until the external workshop cluster expires or its Argo is deliberately
  detached. Do not delete paths it may still use. No routine rollout or status
  work targets it. When removing those paths, preserve the personal
  entrypoint and the prod resources.

## Docs map

- `.cursor/rules/` (`gitops-conventions.mdc`, `app-template-chart.mdc`,
  `cluster-context.mdc`): detailed conventions for every agent, not just
  Cursor. Read before adding or restructuring an app; keep them and
  "Conventions" below in sync.
- [docs/ai-lab.md](docs/ai-lab.md): before changing the AI lab.
- READMEs: [ctfd](manifests/apps/ctfd/README.md) (Open Tech Quest hosting),
  [cluster/event](cluster/event/README.md) (retired workshop cluster; its
  backups are retired, recovery and remaining cleanup: private
  `~/agent/it-env/docs/ctfd-backup-worker.md`),
  [oauth](manifests/configs/oauth/README.md),
  [redhat-ai-catalog](manifests/operators/redhat-ai-catalog/README.md).
- `docs/private/` (local only): `audit-2026-10-22.md` (its status table says
  what was done), `ai-lab.md` (origin and replay notes).
- Fleet board: every app on the cluster has an entry in
  `~/agent/it-env/catalog/fleet.json` with `"runs_in": "ocp"`, which nests it
  under the OpenShift card. Add one with each new app, remove it with the app.
- Fleet fit (updates; when a new project belongs here, not on the NAS or
  Hetzner): `~/agent/it-env/docs/version-management.md`, `new-project.md`.

## Access

From the NAS (no `argocd` CLI; drive Argo through its CRs with `oc`):

```sh
ssh hetzner
export KUBECONFIG=/root/hetzner-ocp4/ocp/auth/kubeconfig
alias o='oc --insecure-skip-tls-verify'   # why: see it-env hetzner.md
o -n openshift-gitops get applications
```

- Validate locally: `tools/validate.sh` needs kustomize and kubeconform. Neither
  is installed on the NAS; run it on the Hetzner host with throwaway binaries
  in a temp dir, or rely on CI.
- Refresh now: `o -n openshift-gitops annotate application <app> argocd.argoproj.io/refresh=hard --overwrite`
- Sync now (Argo does not retry a revision that already failed):
  `o -n openshift-gitops patch application <app> --type merge -p '{"operation":{"initiatedBy":{"username":"agent"},"sync":{"syncStrategy":{"hook":{}}}}}'`
- Pause one app (survives its parent's self-heal):
  `o -n openshift-gitops annotate application <app> argocd.argoproj.io/skip-reconcile=true`;
  resume with `argocd.argoproj.io/skip-reconcile-`.
- `oc exec` fails cluster-wide while the DevWorkspace webhook pods are not
  running. Fall back to `crictl` on the node (`ssh core@<node>` from the host).
- Argo UI: `https://openshift-gitops-server-openshift-gitops.apps.ocp.kounex.com`
  (OpenShift login; group `cluster-admins` is Argo admin). Cluster console:
  `https://console-openshift-console.apps.ocp.kounex.com`.

## Layout

Bootstrap chain (manual steps only on a fresh cluster, see README):

1. `_init/`: GitOps operator (own namespace, channel `gitops-1.22`) and
   cluster-wide rights for the Argo controller.
2. `cluster/{day1,day2,operators}/`: the `bootstrap-*` Applications.
3. `environment/*`: AppProjects (`configs`, `apps`, `operators`) and the three
   managers: `configs-manager` → `manifests/configs`, `apps-manager` →
   `manifests/apps`, `operators-manager` → `manifests/operators`.
4. `manifests/<area>/<name>/application.yml` is a parent Application whose
   `apps/` folder holds the resources or child Applications.

What each area under `manifests/` holds: the table in README.md.

Projects: `apps` permits this repo. It may deploy to `openshift-gitops` and
`ctfd`, and create Namespaces. Each child app has its own project (e.g.
`it-tools`: the bjw-s chart repo, its own namespace). A new app needs its
namespace added to `apps` if the parent deploys into it.

## Conventions

Full form in `.cursor/rules/` (sync waves 200–230 for apps, sync policy
`automated: {prune: true, selfHeal: true}` + `CreateNamespace=true`,
ExternalSecret shape with `ClusterSecretStore/doppler` and
`SkipDryRunOnMissingResource=true`, app-template values). Also:

- Configs and operators use sync waves 100–160.
- Single-image apps use the bjw-s `app-template` chart. Multi-part apps use
  plain manifests with a Kustomize `overlays/prod` (ctfd).
- Client-side apply by default. Server-side apply only where another
  controller owns fields (ArgoCD CR, APIServer, IngressController, OAuth,
  GitopsService, NotificationsConfiguration, the login Secrets). When applying
  those by hand, use `--server-side --field-manager=argocd-controller`.

## Operations

- **Notifications:** Argo pushes to the workspace's ntfy topic when a sync
  fails or an app has been Degraded/Missing for 10 minutes
  (`manifests/configs/gitops/apps/notifications.yml`). The wait hides the short
  "Degraded" of operator apps when an OLM catalog query times out. The GitOps
  operator itself is not an Argo app, so a stuck update of it never pushes.
  Test a template (sends a real push): `o -n openshift-gitops exec deploy/openshift-gitops-notifications-controller -- argocd admin notifications template notify ntfy-health <app> --recipient ntfy`
- **Cluster updates:** before an update take an etcd backup
  (`cluster-backup.sh` on the node, copy to `/root/ocp-backups/` on the host).
  Move lvm-storage's channel with the OpenShift minor. On one node the API
  drops several times during an update; "Failing" in between is normal.
- **Public hostname via Cloudflare Tunnel** (`<name>.kounex.com`, Cloudflare
  TLS, optional Authentik login, no Route or cert): add a rule pointing at
  the Service (`http://<svc>.<ns>.svc:<port>`) above the catch-all in
  `manifests/configs/cloudflared/apps/config.yaml`, push, then on the NAS run
  `~/agent/it-env/scripts/tunnel-route.sh add <host> ocp <service> --access|--public`
  (Access app + DNS). Guide: `~/agent/it-env/services/cloudflare-tunnels/AGENTS.md`.
- **Renovate:** dashboard is issue #44.
- **MariaDB (CTFd):** stay on the base's 10.11 line until the native fresh-install
  migration issue is resolved; Renovate offers only 10.11 patches. A major cannot
  be undone by an image revert: qualify recovery from a dump first.

## AI lab

CPU-only OpenShift AI + Lightspeed showcase. Detail and reasons:
[docs/ai-lab.md](docs/ai-lab.md).

- **Keep literal names** (manifests are the hand-applied objects verbatim);
  Job specs are immutable, so a changed Job needs a new name.
- **Prune=false** on Namespaces, OperatorGroups, Subscriptions, DSCI,
  DataScienceCluster, OLSConfig, PVCs, ModelRegistry, InferenceService and
  Jobs. Never add `Replace`/`Force` here.
- **Keep the CPU admission policies**, or requests exceed the budget on the
  next pod restart.
- **Editing the InferenceService restarts the model.** Its deployment mode in
  Git is `Standard`; `RawDeployment` leaves the app OutOfSync forever.
- **Digest-only pins, Renovate disabled** for
  `manifests/configs/{ai-showcase,openshift-ai}/`; change by hand only.

## Gotchas

- **A stuck sync blocks the next one.** If the running operation waits for a
  resource that can never become healthy, Argo will not start a new auto-sync
  for a newer commit. Apply the Git-rendered fix by hand, or let it time out.
- **Argo 2.x leftovers:** objects created before Argo 3 may carry only the old
  `app.kubernetes.io/instance` label and no tracking annotation. Their parent
  then neither prunes nor manages them. A sync of the parent stamps the
  annotation (done for all Applications on 2026-10-22).
- **OAuth changes restart the OAuth server.** Re-applying OAuth or the login
  Secrets rolls `oauth-openshift`; the authentication operator and the
  ClusterVersion show "not available" for 1–3 minutes.
- **OLM can deadlock on a replace chain** (seen with DevWorkspace 0.42 → 0.43
  → 1.0.0, 2026-10-22). The CSV status can be stale; read the `olm-operator`
  log for the CSV, then delete the stuck middle CSV.
- **GitOps operator update stuck on the conversion webhook** (new CSV
  `Pending`, InstallPlan `Failed` with "conversion webhook for ... ArgoCD
  failed", seen with 1.22.8, 2026-12-22): an interrupted install leaves the
  `argocds.argoproj.io` CRD pointing at `...-webhook-service`, which the running
  operator's certificate does not cover, so every retry fails. Do not delete the
  old CSV (that removes the webhook the install needs). Set the CRD's
  `spec.conversion.webhook.clientConfig` to service
  `openshift-gitops-operator-controller-manager-service` with `caBundle` =
  `olmCAKey` from Secret `...-controller-manager-service-cert`, check
  `o get argocds.v1alpha1.argoproj.io -A`, then resume the plan:
  `o -n openshift-gitops-operator patch installplan <name> --subresource=status --type merge -p '{"status":{"phase":"Installing","startTime":"<now, UTC>"}}'`.
  Check the node's free memory first: the install rewrites 28 CRDs, and on
  2026-12-30 that pushed the node into memory thrashing.

## Not in Git
<!-- [doc:not-in-git] -->

Cluster state that this repo does not describe:

- Secret `openshift-operators/doppler-token`: the ClusterSecretStore's
  Doppler service token, read-only for project `ocp`, config `main`
  (workplace `rh`); keep it read-only. Without it no ExternalSecret works.
  Add new keys with the personal `DOPPLER_TOKEN` in the NAS's `~/.localrc`.
- Key `ntfyTopic` in Secret `openshift-gitops/argocd-notifications-secret`
  (the ntfy topic is the credential; value in `~/.localrc` as `NTFY_TOPIC`).
- Argo's local `admin` account and its non-expiring API token (issued
  2026-05-29), most likely used by Cursor's Argo MCP. A dedicated account with
  its own token would be cleaner; it needs a Cursor config change.
- The ClusterVersion channel: `stable-5.0` (owner's call 2026-11-26), set with
  `o patch clusterversion version --type merge -p '{"spec":{"channel":"stable-5.0"}}'`.
- The GitOps Subscription's live object (`_init/` describes it, but `_init` is
  not synced by Argo).
- Namespace `hm-playground` (a playground deployed by hand, May 2026; stays
  as is).
- Operators installed from the console: Web Terminal and the DevWorkspace
  operator it needs.
- The VM size and CPU weight (libvirt, see it-env).

## Git

Public `github.com/Kounex/ocp-gitops`, branch `main`. Every push to `main`
deploys, so commit finished units only. Argo reads `environment/`,
`manifests/` and (event cluster) `cluster/event/`; `AGENTS.md`, `README.md`
and `docs/` are not synced.

Not tracked (`.gitignore`): `docs/private/` (audits, private notes), `.env`,
`.DS_Store`.
