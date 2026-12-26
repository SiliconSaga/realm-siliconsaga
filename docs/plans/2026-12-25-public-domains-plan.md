# Public domains Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move GKE's platform tooling to `terasology.io`, open `siliconsaga.org` as the second production domain, and close the two open doors in Heimdall.

**Architecture:** The cluster identity's `domain` names the platform's one domain and every other host is written by its app. Compositions already read `domain`; Keycloak starts to, through an ApplicationSet. Spec: [2026-12-25-public-domains-design.md](2026-12-25-public-domains-design.md).

**Tech Stack:** ArgoCD ApplicationSets, Crossplane go-templating compositions, External Secrets with OpenBao, Gateway API on Traefik, bash render checks (`crossplane render` needs Docker running).

## Global Constraints

- Run everything from the yggdrasil root. Use `ws` for commit, push, CR and review; one command per call.
- The owner merges every CR. Finish a branch before pushing it; each push spends a review cycle.
- The kube context is GKE production (`gke_teralivekubernetes_us-east1-d_ttf-cluster`). Never switch it. Cluster writes in this plan are marked **[cluster]** and need the owner's go-ahead at the time.
- A merge reaches GKE through Forgejo's hourly puller, on the hour.
- Never sync the legacy `ingress-control` Application in namespace `argocd`.
- One paragraph per line in prose; no hard wrapping. Commit bodies stay under about 50 words, CR bodies under 120, using `templates/commit.md` and `templates/change.md`.

---

### Task 1: The forum carries its own probe (xenforo-k8s)

**Files:**
- Create: `components/xenforo-k8s/kustomize/overlays/gitops/probe.yaml`
- Modify: `components/xenforo-k8s/kustomize/overlays/gitops/kustomization.yaml`

**Interfaces:**
- Produces: `Probe xenforo/forum-public`, which must be live before Task 3 removes `Probe heimdall/forum`.

- [ ] **Step 1: Clone and branch**

```bash
ws clone xenforo-k8s
ws checkout xenforo-k8s feat/public-probe -b
```

- [ ] **Step 2: Write `probe.yaml`**

```yaml
# Reachability of the public forum, scraped by Heimdall's blackbox exporter.
# It lives here because the forum's name is the forum's to know: the platform's
# own domain is not terasology.org.
#
# The front page on purpose. Caddy answers /healthz without PHP or the database,
# so that would read UP through an outage; XenForo's 503 during an upgrade
# should read DOWN.
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: forum-public
spec:
  prober:
    url: heimdall-blackbox.heimdall.svc:9115
  module: http_2xx
  interval: 30s
  targets:
    staticConfig:
      static:
        - https://forum.terasology.org/
      labels:
        watched: "true"
        service: "Forum"
```

- [ ] **Step 3: Add it to the overlay**

```yaml
resources:
  - ../../base
  - httproute.yaml
  - probe.yaml
```

- [ ] **Step 4: Render**

Run: `ws test xenforo-k8s`
Expected: `PASS: gitops`, `0 failed`.

Run: `kubectl kustomize components/xenforo-k8s/kustomize/overlays/gitops`
Expected: contains `name: forum-public` with `namespace: xenforo`.

- [ ] **Step 5: Commit, push, CR**

Bodyfile `.commits/forum-probe.md`: message `feat(gitops): probe the public forum from its own overlay`; add `kustomize/overlays/gitops/probe.yaml` and `kustomize/overlays/gitops/kustomization.yaml`.

```bash
ws commit xenforo-k8s .commits/forum-probe.md
ws push xenforo-k8s
ws cr xenforo-k8s "feat(gitops): probe the public forum from its own overlay" .crs/forum-probe.md
```

- [ ] **Step 6: After the merge and the next puller run, confirm it reports**

Run: `kubectl get probe -n xenforo forum-public`
Expected: one row. The overview dashboard shows two Forum entries until Task 3 lands.

---

### Task 2: Seed Grafana's password and wire Heimdall's test (realm)

**Files:**
- Modify: `realms/realm-siliconsaga/openbao-seeds`
- Modify: `realms/realm-siliconsaga/adapters/heimdall.yaml`

**Interfaces:**
- Produces: OpenBao path `secret/heimdall/grafana`, key `admin-password`; `ws test heimdall` running `bash tests/render/check-platform-access.sh` (written in Task 3).

- [ ] **Step 1: Branch**

```bash
ws checkout realm-siliconsaga feat/grafana-admin-seed -b
```

- [ ] **Step 2: Append to `openbao-seeds`**

```text

# Heimdall's Grafana break-glass admin (heimdall crossplane/grafana-admin.yaml)
secret/heimdall/grafana admin-password
```

- [ ] **Step 3: Replace the head of `adapters/heimdall.yaml`, keeping `ai_context`**

```yaml
# heimdall adapter — test command and AI context pointers for the observability stack
commands:
  # Offline: crossplane render, so Docker must be running. The kuttl suites need
  # a live cluster and stay separate.
  test: "bash tests/render/check-platform-access.sh"

```

- [ ] **Step 4: Commit with this spec and plan, push, CR**

Bodyfile `.commits/grafana-seed.md`: message `feat: seed Grafana's break-glass admin password; public domains design and plan`; add `openbao-seeds`, `adapters/heimdall.yaml`, `docs/plans/2026-12-25-public-domains-design.md`, `docs/plans/2026-12-25-public-domains-plan.md`.

```bash
ws commit realm-siliconsaga .commits/grafana-seed.md
ws push realm-siliconsaga
ws cr realm-siliconsaga "feat: seed Grafana's break-glass admin password" .crs/grafana-seed.md
```

- [ ] **Step 5: [cluster] Seed it, once merged**

```bash
bash components/nordri/openbao-configure.sh gke realm-siliconsaga
```

Expected: `secret/heimdall/grafana seeded (1 generated value(s): admin-password)`, and `secret/leidangr/oidc present — leaving it alone`. Any other cluster running Heimdall needs the same run before it takes Task 3, or its new Grafana pod waits for a Secret that never comes; the old pod keeps serving meanwhile.

---

### Task 3: Close Prometheus, replace Grafana's admin, drop the old probe (heimdall)

Needs Task 1 live and Task 2 step 5 done before the merge.

**Files:**
- Create: `components/heimdall/crossplane/grafana-admin.yaml`
- Create: `components/heimdall/tests/render/check-platform-access.sh`
- Modify: `components/heimdall/crossplane/composition.yaml` (Grafana values near line 208, the forum probe near 1576, the routes from 1662)
- Modify: `components/heimdall/tests/e2e/grafana-reachable/00-cmd.yaml`
- Modify: `components/heimdall/docs/grafana-admin-credentials.md`, `components/heimdall/README.md`

**Interfaces:**
- Consumes: `secret/heimdall/grafana` key `admin-password` (Task 2).
- Produces: Secret `heimdall/grafana-admin-credentials` with keys `admin-user` and `admin-password`.

- [ ] **Step 1: Branch**

```bash
ws checkout heimdall feat/platform-access -b
```

- [ ] **Step 2: Write the failing check, `tests/render/check-platform-access.sh`**

```bash
#!/usr/bin/env bash
# Offline check of who can reach the platform's own dashboards: Prometheus has
# no login, so only homelab routes it; Grafana is HTTPS-only on gke and takes
# its admin from a Secret; the forum's probe belongs to the forum.
# Needs Docker, the crossplane CLI and yq.
set -euo pipefail
cd "$(dirname "$0")/../.."
fail=0
want() { # $1=label $2=got $3=wanted
    if [[ "$2" != "$3" ]]; then echo "FAIL $1: got '$2', wanted '$3'" >&2; fail=1; fi
}
tmp=$(mktemp -d "${TMPDIR:-/tmp}/heimdall-render.XXXXXX"); trap 'rm -rf "$tmp"' EXIT
for env in gke homelab; do
    crossplane render tests/render/heimdall-xr.yaml crossplane/composition.yaml \
        tests/render/functions.yaml --extra-resources "tests/render/cluster-identity-$env.yaml" > "$tmp/$env.yaml"
done
entrypoints() { # $1=env $2=IngressRoute name
    yq -N 'select(.spec.forProvider.manifest.kind == "IngressRoute" and .spec.forProvider.manifest.metadata.name == "'"$2"'") | .spec.forProvider.manifest.spec.entryPoints | join(",")' "$tmp/$1.yaml" | tr -d '\r'
}
want "gke grafana entry points"        "$(entrypoints gke grafana)"        "websecure"
want "homelab grafana entry points"    "$(entrypoints homelab grafana)"    "web,websecure"
want "gke prometheus route"            "$(entrypoints gke prometheus)"     ""
want "homelab prometheus route"        "$(entrypoints homelab prometheus)" "web"
for env in gke homelab; do
    want "$env grafana admin Secret" \
        "$(yq -N 'select(.kind == "Release") | .spec.forProvider.values.grafana.admin.existingSecret | select(. != null)' "$tmp/$env.yaml" | tr -d '\r')" \
        "grafana-admin-credentials"
    want "$env literal admin password" "$(grep -c 'adminPassword:' "$tmp/$env.yaml" || true)" "0"
    want "$env forum probe"            "$(grep -c 'https://forum\.' "$tmp/$env.yaml" || true)" "0"
done
[[ $fail -eq 0 ]] && echo "platform access checks: PASS"
exit $fail
```

- [ ] **Step 3: Run it and see it fail**

Run: `ws test heimdall` (or `bash components/heimdall/tests/render/check-platform-access.sh` if Task 2's adapter is not on your realm checkout)
Expected: FAIL on the gke Grafana entry points, the gke Prometheus route, the admin Secret, the literal password and the forum probe.

- [ ] **Step 4: Point Grafana at the Secret.** In `composition.yaml`, replace `adminPassword: admin` with:

```yaml
                  admin:
                    existingSecret: grafana-admin-credentials
                    userKey: admin-user
                    passwordKey: admin-password
```

- [ ] **Step 5: Restrict the routes.** In the `deploy-ingress-routes` step, Grafana's entry points become:

```yaml
                  entryPoints:
                    {{- /* Plain HTTP only where there is no public address. */}}
                    {{- if eq $identity.environment "homelab" }}
                    - web
                    {{- end }}
                    - websecure
```

and the Prometheus document, from its leading `---` to its `port: 9090`, is wrapped:

```yaml
          {{- /* Prometheus has no login, so it gets no route on a public cluster:
               use Grafana, or kubectl port-forward. */}}
          {{- if eq $identity.environment "homelab" }}
          ---
          apiVersion: kubernetes.crossplane.io/v1alpha2
          kind: Object
          metadata:
            name: {{ .observed.composite.resource.metadata.name }}-prometheus-ingress
            annotations:
              gotemplating.fn.crossplane.io/composition-resource-name: prometheus-ingress
          spec:
            forProvider:
              manifest:
                apiVersion: traefik.io/v1alpha1
                kind: IngressRoute
                metadata:
                  name: prometheus
                  namespace: heimdall
                spec:
                  entryPoints:
                    - web
                  routes:
                    - match: Host(`prometheus.{{ $domain }}`)
                      kind: Rule
                      services:
                        - name: {{ .observed.composite.resource.metadata.name }}-kube-promet-prometheus
                          port: 9090
          {{- end }}
```

- [ ] **Step 6: Remove the forum probe.** Delete the document that starts at the comment `# The forum. Platform ingress on $domain like Grafana` through `service: "Forum"`, with one `---`. In the Keycloak probe's comment, change `like Grafana and the forum` to `like Grafana`.

- [ ] **Step 7: Write `crossplane/grafana-admin.yaml`**

```yaml
# Grafana's break-glass admin. The password is born in OpenBao (the realm's
# openbao-seeds) and never in Git. Grafana keeps no volume, so it recreates this
# user from the Secret on every start; it stays when SSO arrives.
#
# The spelled-out defaults match what admission writes, so ArgoCD sees no drift.
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: grafana-admin-credentials
  namespace: heimdall
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: openbao-kv
    kind: ClusterSecretStore
  target:
    name: grafana-admin-credentials
    creationPolicy: Owner
    deletionPolicy: Retain
    template:
      engineVersion: v2
      mergePolicy: Replace
      data:
        admin-user: admin
        admin-password: '{{ index . "admin-password" }}'
  data:
    - secretKey: admin-password
      remoteRef:
        key: secret/heimdall/grafana
        property: admin-password
        conversionStrategy: Default
        decodingStrategy: None
        metadataPolicy: None
        nullBytePolicy: Ignore
```

- [ ] **Step 8: Run the check again**

Run: `ws test heimdall`
Expected: `platform access checks: PASS`

- [ ] **Step 9: Fix the e2e step.** In `grafana-reachable/00-cmd.yaml` the password lookup by label would now miss, so it becomes:

```bash
      # Read Grafana admin password from the ESO-delivered Secret
      GRAFANA_PW=$(kubectl get secret -n heimdall grafana-admin-credentials \
        -o jsonpath='{.data.admin-password}' | base64 -d)
```

- [ ] **Step 10: Rewrite `docs/grafana-admin-credentials.md`** to exactly this:

```markdown
# Grafana admin credentials

Grafana has one local account, `admin`: the break-glass login, kept when SSO arrives. Its password is generated into OpenBao at `secret/heimdall/grafana` by the realm's `openbao-seeds`, and External Secrets delivers it as the Secret `grafana-admin-credentials`. The general model is in nidavellir `docs/secrets-management.md`.

## Read it

\`\`\`bash
kubectl get secret grafana-admin-credentials -n heimdall -o jsonpath='{.data.admin-password}' | base64 -d
\`\`\`

## A cluster that does not have it yet

Seed OpenBao before syncing Heimdall, from the nordri checkout: `./openbao-configure.sh <gke|homelab> <realm>`. Without the Secret the new Grafana pod cannot start; an older pod keeps serving.

## Rotate it

Grafana reads the password only when it creates the user. It has no persistent volume, so every pod start creates the user again: write the new value to OpenBao, wait for the ExternalSecret to refresh (up to an hour), then restart the Grafana deployment. **If Grafana is ever given a volume, a restart stops being enough** and the password must also be reset with `grafana-cli admin reset-admin-password`.

## Check it

The old password must be refused. A new Secret alone does not prove that.

\`\`\`bash
curl -s -o /dev/null -w '%{http_code}\n' -u admin:admin https://grafana.<domain>/api/org   # 401
\`\`\`
```

(Drop the backslashes before the inner fences.) In `README.md` line 10, change the Prometheus address to `http://prometheus.<domain> (homelab only; port-forward elsewhere)`.

- [ ] **Step 11: Commit, push, CR**

Bodyfile `.commits/platform-access.md`: message `fix: close public Prometheus and replace Grafana's default admin`; add `crossplane/composition.yaml`, `crossplane/grafana-admin.yaml`, `tests/render/check-platform-access.sh`, `tests/e2e/grafana-reachable/00-cmd.yaml`, `docs/grafana-admin-credentials.md`, `README.md`.

```bash
ws commit heimdall .commits/platform-access.md
ws push heimdall
ws cr heimdall "fix: close public Prometheus and replace Grafana's default admin" .crs/platform-access.md
```

- [ ] **Step 12: Verify on GKE after the puller run**

| Command | Expected |
|---|---|
| `kubectl get externalsecret -n heimdall grafana-admin-credentials` | `SecretSynced`, `True` |
| `curl -s -o /dev/null -w "%{http_code}" http://prometheus.cmdbee.org/-/healthy` | `404` |
| `curl -s -o /dev/null -w "%{http_code}" http://grafana.cmdbee.org/login` | `404` |
| `curl -s -o /dev/null -w "%{http_code}" -u admin:admin https://grafana.cmdbee.org/api/org` | `401` |

The owner logs in with the new password to confirm it works.

---

### Task 4: Keycloak follows the identity (nidavellir)

**Files:**
- Create: `components/nidavellir/keycloak/kustomization.yaml`
- Modify: `components/nidavellir/apps/keycloak-app.yaml`, `components/nidavellir/keycloak/httproute.yaml`, `components/nidavellir/keycloak/keycloak.yaml`, `components/nidavellir/demos/sso/composition.yaml`
- Test: `components/nidavellir/tests/render/check-appsets.sh`, `components/nidavellir/tests/render/check-sso-demo.sh`

**Interfaces:**
- Consumes: annotation `nordri.siliconsaga.org/domain` and label `nordri.siliconsaga.org/environment` on Secret `argo/in-cluster` (both live today).
- Produces: issuer `https://keycloak.<domain>/realms/<realm>` on gke.

- [ ] **Step 1: Branch**

```bash
ws checkout nidavellir feat/keycloak-identity-host -b
```

- [ ] **Step 2: Extend the checks.** In `check-appsets.sh`, add after the last `check yes` line:

```bash
check yes "$tmp" 'fail "identity: domain annotation missing on the in-cluster Secret"'
check yes "$tmp" 'printf "keycloak.%s" $domain'
check yes "$tmp" 'printf "https://keycloak.%s" $domain'
kubectl kustomize keycloak > /dev/null || { echo "FAIL: keycloak/ does not build" >&2; fail=1; }
if grep -rq 'cmdbee' keycloak apps/keycloak-app.yaml; then echo "FAIL: keycloak still names cmdbee" >&2; fail=1; fi
```

and add the file to the finalizer loop:

```bash
for f in apps/vegvisir-app.yaml apps/tailscale-operator-app.yaml apps/keycloak-app.yaml; do
```

In `check-sso-demo.sh`, add before the placeholder checks:

```bash
if grep -q 'cmdbee' demos/sso/composition.yaml; then echo "FAIL: the demo hardcodes a domain" >&2; fail=1; fi
```

- [ ] **Step 3: Run and see them fail**

Run: `ws test nidavellir`
Expected: `check-appsets.sh` and `check-sso-demo.sh` fail; the rest pass.

- [ ] **Step 4: Write `keycloak/kustomization.yaml`** (kustomize patches need one)

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - dataservice.yaml
  - keycloak.yaml
  - httproute.yaml
```

- [ ] **Step 5: Make the base neutral.** In `httproute.yaml` the hostname becomes the following, and its header comment says TLS comes from the platform's wildcard certificate and the host from `apps/keycloak-app.yaml`:

```yaml
  hostnames:
    # Replaced per cluster by apps/keycloak-app.yaml with keycloak.<domain>.
    - "keycloak.invalid"
```

In `keycloak.yaml` the comment above `hostname:` becomes:

```yaml
  # Dynamic issuer, following the request host. This is the homelab setting,
  # where CoreDNS serves keycloak.localhost; on gke apps/keycloak-app.yaml pins
  # it to https://keycloak.<domain>.
```

- [ ] **Step 6: Convert `apps/keycloak-app.yaml`.** Keep the header comments about sync-wave, bring-up order and the 2026-09-15 resume, and replace the manifest:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: keycloak
  namespace: argo
  annotations:
    argocd.argoproj.io/sync-wave: "12"
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  syncPolicy:
    preserveResourcesOnDeletion: true
    applicationsSync: create-update
  generators:
    - clusters:
        selector:
          matchExpressions:
            - {key: nordri.siliconsaga.org/cluster, operator: Exists}
  template:
    metadata:
      name: keycloak
      namespace: argo
      annotations:
        argocd.argoproj.io/sync-wave: "12"
    spec:
      project: default
      source:
        repoURL: 'http://git.gitops.svc.cluster.local:3000/siliconsaga/nidavellir.git'
        targetRevision: HEAD
        path: keycloak
      destination:
        server: https://kubernetes.default.svc
        namespace: keycloak
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
          - SkipDryRunOnMissingResource=true
          - ServerSideApply=true
  # The host comes from the identity's domain. On gke the issuer is pinned to it,
  # because every OIDC client stores the issuer; backchannelDynamic still lets
  # in-cluster clients use the Service.
  templatePatch: |
    {{- $env := index .metadata.labels "nordri.siliconsaga.org/environment" }}
    {{- if not $env }}{{ fail "identity: environment label missing on the in-cluster Secret" }}{{ end }}
    {{- $domain := index .metadata.annotations "nordri.siliconsaga.org/domain" }}
    {{- if not $domain }}{{ fail "identity: domain annotation missing on the in-cluster Secret" }}{{ end }}
    spec:
      source:
        kustomize:
          patches:
            - target: {group: gateway.networking.k8s.io, version: v1, kind: HTTPRoute, name: keycloak}
              patch: |-
                - op: replace
                  path: /spec/hostnames
                  value:
                    - {{ printf "keycloak.%s" $domain | quote }}
    {{- if eq $env "gke" }}
            - target: {group: k8s.keycloak.org, version: v2beta1, kind: Keycloak, name: keycloak}
              patch: |-
                - op: replace
                  path: /spec/hostname
                  value:
                    hostname: {{ printf "https://keycloak.%s" $domain | quote }}
                    strict: true
                    backchannelDynamic: true
    {{- end }}
```

- [ ] **Step 7: Take the domain out of the SSO demo.** In `demos/sso/composition.yaml`, after the `$env` validation block add:

```yaml
          {{- $domain := $identity.domain -}}
          {{- if not $domain -}}
          {{- fail "SSODemo: cluster-identity has no domain" -}}
          {{- end -}}
```

then replace each host, comments included: `keycloak.cmdbee.org` with `keycloak.{{ $domain }}` and `sso-demo.cmdbee.org` with `sso-demo.{{ $domain }}` in the redirect URI, `--oidc-issuer-url`, `--redirect-url` and the route hostname; in the comment block and `xrd.yaml`'s description write `keycloak.<domain>` and `sso-demo.<domain>`.

- [ ] **Step 8: Run the checks**

Run: `ws test nidavellir`
Expected: `nidavellir: syntax clean + unit tests + render checks pass`. The demo's gke render still shows `cmdbee.org` hosts, now from the fixture's `domain`.

- [ ] **Step 9: Commit, push, CR**

Bodyfile `.commits/keycloak-host.md`: message `feat(keycloak): take the host and issuer from the cluster identity`; add `apps/keycloak-app.yaml`, `keycloak/`, `demos/sso/composition.yaml`, `demos/sso/xrd.yaml`, `tests/render/check-appsets.sh`, `tests/render/check-sso-demo.sh`. The CR body says the merge may rebuild Keycloak from empty, which the owner accepts.

```bash
ws commit nidavellir .commits/keycloak-host.md
ws push nidavellir
ws cr nidavellir "feat(keycloak): take the host and issuer from the cluster identity" .crs/keycloak-host.md
```

- [ ] **Step 10: Verify on GKE after the puller run**

Run: `kubectl get applicationset,application -n argo -o custom-columns=KIND:.kind,NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status`
Expected: ApplicationSet `keycloak` exists and Application `keycloak` is `Synced`, `Healthy`.

Run: `curl -s https://keycloak.cmdbee.org/realms/master/.well-known/openid-configuration`
Expected: `"issuer":"https://keycloak.cmdbee.org/realms/master"`.

- [ ] **Step 11: [cluster] Re-import the realm if the database was rebuilt**

Run: `curl -s -o /dev/null -w "%{http_code}" https://keycloak.cmdbee.org/realms/siliconsaga`
`200` means it is there: skip the rest. On `404`, with the owner's go-ahead:

```bash
kubectl delete keycloakrealmimport siliconsaga-realm -n keycloak
```

ArgoCD recreates the import and the operator runs it. Expected within a few minutes: `200`.

---

### Task 5: DNS records (owner, Namecheap)

- [x] **Step 1: Add the records** (done 2026-12-26 with wildcards instead; see [`../public-domains.md`](../public-domains.md))

| Domain | Host | Type | Value |
|---|---|---|---|
| siliconsaga.org | `_acme-challenge` | CNAME | `_acme-challenge.siliconsaga.org.cmdbee.org` |
| siliconsaga.org | `vordu` | A | 35.243.206.250 |
| terasology.io | `argocd`, `artifactory`, `jenkins`, `content`, `django`, `meta-server`, `mascot` | A | 35.243.206.250 |
| siliconsaga.org, terasology.io | `*` | A | 34.75.13.183 |

- [x] **Step 2: Check from a public resolver**

Run: `nslookup keycloak.terasology.io 8.8.8.8`
Expected: 34.75.13.183. The sites with their own record give 35.243.206.250.

Run: `nslookup -type=CNAME _acme-challenge.siliconsaga.org 8.8.8.8`
Expected: `_acme-challenge.siliconsaga.org.cmdbee.org`.

---

### Task 6: Move the platform to terasology.io (realm)

Needs Tasks 3, 4 and 5 finished.

**Files:**
- Modify: `realms/realm-siliconsaga/clusters/gke-prod.yaml`, `realms/realm-siliconsaga/clusters/README.md`, `realms/realm-siliconsaga/docs/forgejo.md`

- [ ] **Step 1: Branch and edit**

```bash
ws checkout realm-siliconsaga feat/platform-domain -b
```

In `gke-prod.yaml`, add the first line and replace the `tlsDomains` line:

```yaml
domain: terasology.io   # the platform's own hosts (keycloak, forgejo, grafana, openbao); apps name their own
tlsDomains: cmdbee.org,terasology.org,terasology.io,siliconsaga.org   # wildcard-only: vegvisir adds *.<d> per entry to the wildcard certificate via the tls-domains annotation
```

In `clusters/README.md`, make the `tlsDomains` example match and replace `(cmdbee.org does)` with `(the cluster's own \`domain\` gets one)`. In `docs/forgejo.md`, the GKE address becomes `https://forgejo.terasology.io`.

- [ ] **Step 2: [cluster, read-only] Preview**

Run: `bash components/nordri/scripts/identity.sh diff realm-siliconsaga gke-prod`
Expected: exactly two keys change, `domain` and `tlsDomains`. Exit code 2 means "differs" and is right here.

- [ ] **Step 3: Commit, push, CR**

Bodyfile `.commits/platform-domain.md`: message `feat(gke-prod): platform domain terasology.io, add siliconsaga.org to the certificate`; add the three files.

```bash
ws commit realm-siliconsaga .commits/platform-domain.md
ws push realm-siliconsaga
ws cr realm-siliconsaga "feat(gke-prod): platform domain terasology.io" .crs/platform-domain.md
```

- [ ] **Step 4: [cluster] Apply, once merged and pulled**

```bash
bash components/nordri/scripts/identity.sh apply realm-siliconsaga gke-prod
```

- [ ] **Step 5: Verify**

Run: `kubectl get certificate wildcard-cmdbee -n kube-system -o jsonpath='{.status.conditions[*].type}={.status.conditions[*].status} {.spec.dnsNames}'`
Expected: Ready is True; names are `terasology.io`, `*.terasology.io`, `*.cmdbee.org`, `*.terasology.org`, `*.siliconsaga.org`.

| Command | Expected |
|---|---|
| `curl -s https://keycloak.terasology.io/realms/siliconsaga/.well-known/openid-configuration` | issuer `https://keycloak.terasology.io/realms/siliconsaga` |
| `curl -s -o /dev/null -w "%{http_code}" https://forgejo.terasology.io/` | `200` |
| `curl -s -o /dev/null -w "%{http_code}" https://grafana.terasology.io/login` | `200` |
| `curl -s -o /dev/null -w "%{http_code}" https://openbao.terasology.io/v1/sys/health` | `200` |
| `curl -s -o /dev/null -w "%{http_code}" https://forum.terasology.org/` | `200` |

In-cluster, the issuer must be the same through the Service:

```bash
kubectl run issuer-probe -n keycloak --rm -i --restart=Never --image=curlimages/curl:8.11.1 -- -s http://keycloak-service.keycloak.svc:8080/realms/siliconsaga/.well-known/openid-configuration
```

Expected: `"issuer":"https://keycloak.terasology.io/realms/siliconsaga"`. **[cluster]**: this starts a throwaway pod.

Then `kubectl get applications -n argo`: all Synced and Healthy.

**Rollback:** revert the two lines, then run step 4 again.

---

### Task 7: skipan and skipta on siliconsaga.org

Needs Task 6 (the certificate).

**Files:**
- Modify: `components/skipan/k8s/base/httproute.yaml`, `components/skipan/k8s/base/configmap.yaml`
- Modify: `components/skipta/k8s/base/httproute.yaml`, `components/skipta/k8s/base/configmap.yaml`

- [ ] **Step 1: Clone and branch both**

```bash
ws clone skipan
ws clone skipta
ws checkout skipan feat/siliconsaga-host -b
ws checkout skipta feat/siliconsaga-host -b
```

- [ ] **Step 2: Edit skipan.** In `httproute.yaml`:

```yaml
  hostnames:
  - "skipan.siliconsaga.org"
  - "skipan.cmdbee.org"
```

In `configmap.yaml`: `base_url: "https://skipan.siliconsaga.org"`.

- [ ] **Step 3: Edit skipta.** In `httproute.yaml`:

```yaml
  hostnames:
  - "skipta.siliconsaga.org"
  - "skipta.cmdbee.org"
```

In `configmap.yaml`: `base_url: "https://skipta.siliconsaga.org"`.

- [ ] **Step 4: Render, commit, push, CR**

Run: `kubectl kustomize components/skipan/k8s/base` and `kubectl kustomize components/skipta/k8s/base`
Expected: each builds and shows the new host.

Bodyfiles `.commits/skipan-host.md` and `.commits/skipta-host.md`: message `feat(k8s): serve on siliconsaga.org`; add `k8s/base/httproute.yaml` and `k8s/base/configmap.yaml`.

```bash
ws commit skipan .commits/skipan-host.md
ws push skipan
ws cr skipan "feat(k8s): serve on siliconsaga.org" .crs/skipan-host.md
ws commit skipta .commits/skipta-host.md
ws push skipta
ws cr skipta "feat(k8s): serve on siliconsaga.org" .crs/skipta-host.md
```

- [ ] **Step 5: [cluster] Apply after the merges.** These two are applied by hand, so look first:

```bash
kubectl diff -k components/skipan/k8s/base
kubectl diff -k components/skipta/k8s/base
```

Expected: only the hostname and `base_url`. If anything else differs, stop and ask the owner. The restart picks up the new `base_url`, and because both run `:latest` with `imagePullPolicy: Always`, it also deploys whatever image is newest. Then:

```bash
kubectl apply -k components/skipan/k8s/base
kubectl apply -k components/skipta/k8s/base
kubectl rollout restart deployment/skipan -n skipan
kubectl rollout restart deployment/skipta -n skipta
```

- [ ] **Step 6: Verify**

Run: `curl -s -o /dev/null -w "%{http_code}" https://skipan.siliconsaga.org/` and the same for skipta.
Expected: `200` for both.

---

## Not in this plan

- **Jenkins and Artifactory.** The HTTPRoutes live in MovingBlocks/Logistics, which the owner pushes and the legacy ArgoCD syncs by hand. They depend on nothing here and get their own short plan.
- **The rest of the nginx tail**, multi-realm support and the Terasology split, failover, Harbor, and SSO for Grafana and Forgejo.
