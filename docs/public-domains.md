# Public domains on GKE

| Domain | Used for |
|---|---|
| `terasology.io` | Internal tooling, and the platform's own hosts (`keycloak`, `forgejo`, `grafana`, `openbao`) |
| `terasology.org` | The Terasology audience, such as the forum |
| `siliconsaga.org` | SiliconSaga applications |
| `cmdbee.org` | Tests only |

The reasons are in the [design](plans/2026-12-25-public-domains-design.md).

## Two load balancers, for now

| Address | What it is |
|---|---|
| `34.75.13.183` | The Traefik Gateway. Everything new goes here. |
| `35.243.206.250` | The old nginx ingress. It goes away once its last site has moved. |

The `*` record of `terasology.io` and `siliconsaga.org` points at the Gateway. A site still on nginx has its own A record, because an exact record beats a wildcard:

- `terasology.io`: `argocd`, `artifactory`, `jenkins`, `content`, `django`, `meta-server`, `mascot`
- `siliconsaga.org`: `vordu`

`terasology.org` is different: it has no `*` record, and its bare name and `www` are hosted outside the cluster. Each host on the Gateway, such as `forum`, has its own A record.

Any other exact record, such as a CNAME to GitHub Pages, is untouched by the wildcard in the same way. DNS for all three domains is at Namecheap.

## Add a subdomain

Give the application an HTTPRoute on `traefik-gateway` in `kube-system`, listener `websecure`, with the new host. The certificate already covers `<name>.<domain>`, one level deep, and so does DNS on every domain except `terasology.org`. There, also add an A record for the name, pointing at `34.75.13.183`.

## Move a site off nginx

1. Add its HTTPRoute, and test it before touching DNS: `curl --resolve <host>:443:34.75.13.183 https://<host>/`
2. Delete the site's own A record, so the wildcard takes over.
3. Remove its Ingress once the old record has expired.

## Add a domain

1. Add a CNAME from `_acme-challenge.<domain>` to `_acme-challenge.<domain>.cmdbee.org`, so the certificate can be issued.
2. Point `*.<domain>` at the Gateway, after giving anything that must stay elsewhere its own record.
3. Add the domain to `tlsDomains` in `clusters/gke-prod.yaml`. Once merged, apply it from the workspace root: `bash components/nordri/scripts/identity.sh apply realm-siliconsaga gke-prod`
