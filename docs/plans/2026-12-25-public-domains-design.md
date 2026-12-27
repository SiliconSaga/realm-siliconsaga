# Public domains and the platform domain — design

Status: approved by the owner 2026-12-25, with changes: no staged Keycloak migration, Prometheus folded into the first Heimdall change, Grafana gets a real admin. Arc: `public-domains-gateway`. First of three specs: this one moves names; the next two are multi-realm support with the Terasology realm split, and GKE/homelab failover with Harbor.

## Goal

GKE production answers on production names, from the Gateway, with `cmdbee.org` left as a test domain. Two communities share the one cluster: Terasology first, SiliconSaga second, some of it leaning on Terasology-hosted services. The design has to serve both without needing to be redone when the realm splits.

## Decision 1: which name goes where

| Domain | For | Who names the host |
|---|---|---|
| `terasology.io` | Tooling: Keycloak, Forgejo, Grafana, OpenBao, later Harbor; Jenkins and Artifactory already | The platform, from the identity's `domain`; Jenkins and Artifactory in Logistics |
| `terasology.org` | The general audience: the forum, the game servers | The app's own manifests |
| `siliconsaga.org` | SiliconSaga production: skipan, skipta, vordu, later leidangr | The app's own manifests |
| `cmdbee.org` | Test clusters, and old aliases until they are dropped | `identity/defaults-gke.yaml` |

The rule: **the identity names the platform's one domain, and every other host is written by the app that owns it.** Shared tooling sits on `terasology.io` even when SiliconSaga also uses it.

Rejected: a `publicDomain` key or a map of domains with roles. With `cmdbee.org` purely for test, no cluster needs two platform domains at once, and the audience-facing hosts belong to apps, not to the cluster.

## Decision 2: the identity change is two lines

In `clusters/gke-prod.yaml`:

```yaml
domain: terasology.io
tlsDomains: cmdbee.org,terasology.org,terasology.io,siliconsaga.org
```

No new key and no `identity.sh` change: `domain` can already be overridden per cluster. Forgejo, OpenBao, and Heimdall's Grafana route and Keycloak probe follow it. The certificate becomes `terasology.io` plus the wildcards of all four domains. The bare `cmdbee.org` name drops off it, which nothing found so far uses. The Secret keeps the name `wildcard-cmdbee-tls`; renaming it buys nothing.

## Decision 3: Keycloak follows the identity and pins its issuer

Today the HTTPRoute hardcodes `keycloak.cmdbee.org` on every cluster, and `hostname.strict: false` makes the issuer whatever host the request used. `keycloak-app.yaml` becomes an ApplicationSet, as vegvisir is, whose `templatePatch` sets:

- the HTTPRoute hostname to `keycloak.<domain>`, from the existing `domain` annotation, on every cluster;
- on `gke` only, `hostname: https://keycloak.<domain>`, `strict: true` and `backchannelDynamic: true`, so in-cluster clients can still use the Service. Homelab stays dynamic because CoreDNS there serves `keycloak.localhost`.

A missing `domain` annotation fails the render. There is one Keycloak and one issuer host, with one Keycloak realm per community under it. The existing `siliconsaga` realm stays; a `terasology` realm for the tooling logins comes with the SSO work.

**One change, and a wipe is fine.** Keycloak holds only test data (owner, 2026-12-25). The live Application carries `resources-finalizer`, so the conversion may delete Keycloak and its database and build them again, which is acceptable. One consequence needs a hand: a `KeycloakRealmImport` runs once, so if the database was rebuilt, `siliconsaga-realm` has to be deleted and ArgoCD recreates it. The new ApplicationSet carries no finalizer.

`demos/sso` also hardcodes `keycloak.cmdbee.org` and `sso-demo.cmdbee.org`; both change to `<domain>` in the same change, or the demo breaks once the issuer is pinned.

## Decision 4: close the public Prometheus and give Grafana a real admin

`http://prometheus.cmdbee.org` answers API queries from the internet with no login (checked 2026-12-25). Grafana also accepts logins over plain HTTP. In Heimdall's composition, the Prometheus route renders only on homelab, and Grafana's route on `gke` drops the `web` entry point. Prometheus on GKE is then reached by port-forward or through Grafana.

Grafana's login is `admin` / `admin`, hardcoded in the composition. It becomes one break-glass account, `admin`, with a generated password born in OpenBao at `secret/heimdall/grafana` through the realm's `openbao-seeds`, delivered by ESO as Secret `grafana-admin-credentials`. Grafana has no persistent volume, so its user table is rebuilt from that Secret on every pod start: the password survives restarts and a later move to SSO, and no reset step is needed. The local login form stays enabled when SSO arrives.

## Decision 5: the forum's probe moves to the forum

Heimdall's composition probes `forum.<domain>`, which after the flip would be `forum.terasology.io`: the wrong name, resolving to nginx. The probe moves into `xenforo-k8s`'s gitops overlay as `forum-public`, checking `https://forum.terasology.org/` with the same labels, and the composition's copy is removed once the new one reports. A Terasology app stops being hardcoded in the platform, and the probe will move with the forum when the realm splits.

## DNS (owner, at Namecheap)

Done 2026-12-26, the other way round from the first draft: both wildcards now point at the Gateway, and the sites still on nginx have their own records. A specific record wins over the wildcard. The current layout is in [`../public-domains.md`](../public-domains.md).

| Record | Type | Value | When |
|---|---|---|---|
| `_acme-challenge.siliconsaga.org` | CNAME | `_acme-challenge.siliconsaga.org.cmdbee.org` | Before the identity change |
| Each site still on nginx | A | 35.243.206.250 | Before the wildcards; deleted when the site moves |
| `*` on `terasology.io` and `siliconsaga.org` | A | 34.75.13.183 | Before the identity change |

## Order of work

Each step is its own CR.

1. **xenforo-k8s:** the forum gets its own probe (Decision 5).
2. **Realm seed, then Heimdall:** the Grafana password is seeded, then one Heimdall change closes Prometheus, drops plain HTTP on Grafana, switches its admin, and removes the old forum probe (Decisions 4 and 5).
3. **nidavellir:** make Keycloak follow the identity (Decision 3). With `domain` still `cmdbee.org`, the only visible effect is the pinned issuer.
4. **DNS:** the ACME CNAME, the records for sites still on nginx, then the two wildcards.
5. **Realm:** the identity change (Decision 2), then `identity.sh diff` and `identity.sh apply` on GKE. The tooling moves to `terasology.io` here, and its `cmdbee.org` names stop routing.
6. **skipan and skipta:** add the `siliconsaga.org` hosts beside the current ones. Their routes were applied by hand with kubectl, so the change starts in their repositories.
7. **Logistics (owner pushes):** Jenkins and Artifactory HTTPRoutes. This needs only the certificate from step 0 of the arc, so it can run at any time.

The rest of the nginx tail (legacy ArgoCD, django, meta-server, mascot, vordu, the cert-manager CRD hand-over) stays as the arc notes have it. leidangr takes a `siliconsaga.org` host when it first deploys.

## Checks

- **Render tests, before merge:** the Keycloak ApplicationSet with a `gke` and a `homelab` cluster Secret, and with `domain` missing (must fail); Heimdall on `gke` renders no Prometheus route and no `web` entry point for Grafana, and on `homelab` still renders both.
- **Before step 5:** the four names resolve to 34.75.13.183 from a public resolver, and the ACME CNAME resolves.
- **After step 5:** the certificate is Ready with `*.siliconsaga.org`; each tooling host answers over verified HTTPS; the `siliconsaga` realm's discovery document names `https://keycloak.terasology.io` as issuer, including when asked through the Service; every Application is Synced and Healthy; the Heimdall probes are up.
- **After step 2:** `http://prometheus.cmdbee.org` returns 404, and Grafana refuses `admin` / `admin`.

**Rollback:** revert the two identity lines and re-apply. The `cmdbee.org` wildcard DNS and certificate name both stay, so the old names work again as soon as the routes re-render. Do this before SSO clients are configured against the new issuer; afterwards each client would need changing too.

## Next spec: multi-realm support and the Terasology split

Deferred here, wanted soon, and recommended as the next arc, before SSO adds more realm-owned config to move. Two separate pieces of tooling assume a single realm:

- **`ws`** merges upstream, one active realm, then local overrides.
- **nordri** hydrates one realm per cluster, and `lib/gitops.sh` refuses any org but `siliconsaga`.

This design prepares for it: the platform domain sits in the cluster file, not in either community's config, and each app names its own hosts. `cluster/terasology/` and the `xenforo-k8s` entry in `cluster/forgejo/claim.yaml` are already marked as the unit that moves. The main question for that spec is which realm owns a cluster that two communities share.

## Later spec: GKE and homelab

Settled with the owner on 2026-12-25, recorded here so the failover spec starts from it:

- **Warm standby.** GKE is the only writer. Homelab holds the shipped certificate and a regularly restored copy of Keycloak's data, and already answers to the production names. Failover is a manual DNS change.
- **Homelab's everyday Keycloak is a separate test instance** on a local or `cmdbee.org` name. The spec has to keep the standby copy apart from it.
- **Changes made on homelab during an outage** are recorded by hand and replayed on GKE. This needs an incident-handling process; it is deferred as unlikely, but not forgotten.
- **Harbor** is rebuilt to test layering: GKE caches the origins, homelab caches through GKE, and nodes fall back to the origins. `harborCentral` in `defaults-homelab.yaml` moves to `harbor.terasology.io` then. It was parked on 2026-08-18 because its external database path never worked; the `sslmode` fix in the composition has not been shown to work.
