# Phase 2 — geoTracker on Azure/AKS: design

Date: 2026-11-20. Status: accepted and validated by the user (2026-11-28). Prior context: `docs/KUBERNETES.md` (phased plan,
decisions D18–D44), `docs/DECISIONES.md`. Updated 2026-11-27: API access in the cloud (D49). Updated 2026-11-28:
learning only, with the data brought from a dump (D50). Updated 2026-11-30: Ansible out of the whole phase, secrets
loaded by hand and database traffic through the primary (D52).

## 1. Intent and why

- **What Azure is for (the user's words):** only learning. The infrastructure is deployed whenever the user wants to
  and destroyed afterwards, so the student credit is not wasted. (The 2026-11-20 version also had a "just in case"
  goal, running geoTracker externally if ever needed; D50 drops it.)
- **Where geoTracker really lives:** on a **second computer at home** that will act as a server, managed
  remotely from the current computer. That server is a separate project (see §4); Azure does not replace it.
- **What data the cloud runs on (decided):** the home history, brought over as a **logical dump** and restored in
  each session. It is only as fresh as the dump.
- **Success:** with one command everything is created in Azure from the repo, the home history is restored from a
  dump, it is verified to be identical (as in D43) and the system works (real route, database failover, access only
  with token and TLS), and with another command it is destroyed. The credit ($100 USD) pays for **sessions** of
  hours or days, not months switched on.

## 2. Goals, non-goals and anti-goals

**Goals**
1. Database on **CloudNativePG** (CNPG) in every environment, on a new image with supported versions.
2. **The home history in the cloud from a `pg_dump`** taken at home, uploaded and restored by the session scripts.
3. **Azure infrastructure as code** with Terraform: a persistent (cheap) part and an ephemeral AKS cluster.
4. A `nube` Kustomize overlay that deploys the same app as locally, with TLS, token, rate limiting and
   secrets from Azure Key Vault.
5. **Deploy and destroy on demand**, repeatably, with the restore verified in each session.
6. Measured costs with alarms.

**Non-goals (in this phase)**
- CI/CD (Jenkins or other): next phase.
- Installing the home server (separate project; it inherits whatever is done here in the local overlay).
- Continuous (WAL) backups to Azure, or any scheduled or off-site backup of the home database: separate work. The
  dumps of this phase exist to load the cloud, not to protect home.
- Takeover: running the live system (the active ETL) in the cloud.
- A permanent live standby in Azure (CNPG *replica cluster*): today keeping it on would cost money.
- Public API, multi-region, GitOps (Argo CD/Flux).

**Anti-goals (failure even if it "works")**
- Surprise spending: the cluster left on unnoticed eating the credit (with the spending limit, exhausting it
  also shuts down the persistent storage).
- **Two ETLs at once** with the same TomTom key (home and cloud): exceeds the quota (D29).
- Secrets or `tfstate` in git.
- The cloud diverging so much from home that the restore proves nothing real (another database version, another
  schema, another OSM network).
- Losing home data during the database upgrade.

## 3. Constraints

- **Azure for Students subscription:** $100 USD of credit for **12 months** (renewable every year while a
  student), no card and with a **spending limit**: when the credit runs out, Azure disables the resources —
  including the persistent storage. These subscriptions usually have an **allowed regions** policy
  and a low **vCPU quota**; both are checked at the start (`az policy assignment list`, `az vm list-usage`) and
  bound the region and node size. The persistent part has to cost cents per month: the credit must last the year.
- AKS with a free control plane; nodes, disk and load balancer cost money while they exist (unverified estimate:
  ~$90/month if left on; a session of a few hours, ~$1). Hence sessions.
- A single TomTom key (quotas: tiles 200 000/month, Segment Data 20 000/month, pool in `consumo_api`).
- The current database image is pinned (PG 15.2 / TimescaleDB 2.10.2 / PostGIS 3.3.2 / pgRouting 4.0.1, D17) and **is not
  compatible with CNPG** as-is (`03b` warns about it). PG 15 goes out of support in Nov. 2027.
- **TimescaleDB only restores a `pg_dump` on the same extension version** (then it is upgraded with
  `ALTER EXTENSION ... UPDATE`). This conditions the upgrade (§5.1) and the cloud restore (§5.4): home and cloud
  must run the same TimescaleDB version. The dump is independent of the physical format and the operator, not of the
  extension version.
- **Roles do not travel in `pg_dump`:** `grafana_ro` has to exist before restoring.
- **Measured on 2026-11-27** (current local database, PG 15): dump of 539 MB in 53 s; restore into a local
  container (2 GB of memory) in 120 s, with counts and sums identical to the live database. Upload time and restore
  time on AKS are not measured.
- Repo rules: dependencies and images at exact versions; schema changes only through `db/migrations/`; every
  decision with an entry in `DECISIONES.md`; one domain per tool (D18).
- Local computer with ~7.6 GiB for Docker; the local cluster is shut down daily.

## 4. Relationship with the home server

The `local` overlay is the template for the home server. Everything this phase changes locally (CNPG and the new
database versions) is inherited by the server. Installing the server (operating system, k3s or k3d, remote access,
and there Ansible) is a separate project planned afterwards or in parallel. Until then, **the current computer acts
as "home"**: the dumps come from k3d.

## 5. Design

### 5.0 Order of work (and why)

1. **Stage A — New database and upgrade (local).** A prerequisite: the cloud database runs on CNPG, whose image
   the current one is not compatible with, and a dump only restores on the same TimescaleDB version.
2. **Stage B — Persistent base in Azure.** Terraform creates the cheap, durable part (storage, Key Vault, budget).
3. **Stage C — Ephemeral AKS cluster + `nube` overlay.** Brought up, deployed, tested, destroyed.
4. **Stage D — Restore from a dump.** The home history in the cloud, verified. The goal of the phase.

Each stage ends with its verification and its decision in `DECISIONES.md` (D45–D48 for stage A).

**Target deployment (UML: deployment).** A session script takes a dump at home and uploads it to the persistent part
of Azure; the ephemeral cluster is created per session and restores from there.

```mermaid
flowchart LR
    subgraph CASA["«device» Home (PC / server)"]
        C_DB["«CNPG Cluster» geotracker-db ×1<br/>PG 17 + TimescaleDB + PostGIS + pgRouting"]
        C_ETL["«CronJob» geotracker-etl — ACTIVE"]
        C_APP["API, PgBouncer, Grafana/Prometheus"]
        C_SC["«script» nube-arriba.sh"]
    end

    subgraph AZP["«Azure» persistente/"]
        SA[("«Storage Account»<br/>dumps · tfstate")]
        KV["«Key Vault» secrets"]
        BUD["«Budget» alerts 25/50/80 %"]
    end

    subgraph AZE["«Azure» aks/ (per session)"]
        ACR["«ACR» session images"]
        PIP["«Public IP» + DNS label"]
        subgraph AKS["«AKS» 2 nodes"]
            N_ING["Traefik + cert-manager (TLS)"]
            N_API["API ×2, PgBouncer ×2"]
            N_RES["«Job» restore"]
            N_DB["«CNPG Cluster» geotracker-db ×2"]
            N_ETL["«CronJob» geotracker-etl — SUSPENDED"]
            N_ESO["External Secrets"]
            N_OBS["Grafana/Prometheus"]
        end
    end

    CEL["«actor» Phone"]

    C_SC -->|pg_dump -Fc| C_DB
    C_SC -->|upload dump + sha256| SA
    N_RES -->|downloads the dump| SA
    N_RES -->|pg_restore| N_DB
    N_ESO -->|Workload Identity| KV
    AKS -->|AcrPull| ACR
    CEL -->|HTTPS + X-API-Key| PIP --> N_ING --> N_API --> N_DB
```

### 5.1 Stage A — Database image for CNPG and version upgrade

- **New image** on top of the official CNPG image with PostGIS (`ghcr.io/cloudnative-pg/postgis`) + TimescaleDB +
  pgRouting, all at exact versions and with the base pinned by digest (as in D17). Version target: **PostgreSQL 17**
  with the most recent TimescaleDB, PostGIS and pgRouting versions packaged for PG 17 — accepted and validated:
  jumping to 17 now avoids repeating the migration before Nov. 2027. The builder confirms the exact versions.
- **Upgrade path (accepted and validated; the builder verifies it when executing):** because of the TimescaleDB constraint,
  1. `pg_dump -Fc` backup of the current database (as in D43);
  2. bring TimescaleDB from 2.10.2 to a version that exists **for both PG 15 and PG 17** (intermediate PG 15 image
     with that version + `ALTER EXTENSION timescaledb UPDATE`), on a **copy**, not on the live database;
  3. dump that copy → restore into the new CNPG `Cluster` (PG 17, same TimescaleDB version) with
     `timescaledb_pre_restore()` / `timescaledb_post_restore()`;
  4. `ALTER EXTENSION ... UPDATE` to the final versions (TimescaleDB, PostGIS, pgRouting);
  5. verification as in D43 (exact counts and sums per day and table, identical free-flow route) plus the
     test suite and `migrate.py` with nothing pending;
  6. cut-over: suspend the ETL `CronJob`, last dump/delta, repoint PgBouncer/API to `geotracker-db-rw`,
     resume the ETL. The old `StatefulSet` and its PVC are kept until the stage is closed.
- **Tooling:** the upgrade, the verification and the cut-over are bash scripts in the repo (stage A plan), run from
  the home computer. Ansible is not used anywhere in this phase (D52).

**Upgrade path (UML: activity).**

```mermaid
flowchart TD
    S([Start]) --> B1["pg_dump -Fc backup of the live database<br/>(PG 15.2 / TS 2.10.2)"]
    B1 --> C1["Restore the backup into a COPY<br/>with a PG 15 + intermediate TimescaleDB image"]
    C1 --> U1["ALTER EXTENSION timescaledb UPDATE<br/>→ version that exists for PG 15 and PG 17"]
    U1 --> D2["pg_dump of the upgraded copy"]
    D2 --> R2["Restore into the new CNPG Cluster (PG 17, same TS version)<br/>timescaledb_pre_restore / post_restore"]
    R2 --> U2["ALTER EXTENSION ... UPDATE<br/>final TimescaleDB, PostGIS, pgRouting"]
    U2 --> V{"Verification as in D43?<br/>counts and sums per day · free route<br/>tests · migrate.py with nothing pending"}
    V -- no --> F["Investigate; the old database stays in service"]
    F --> C1
    V -- yes --> K1["Cut-over: suspend the ETL CronJob"]
    K1 --> K2["Final delta from the old database"]
    K2 --> K3["PgBouncer / API → geotracker-db-rw"]
    K3 --> K4["Resume CronJob; check ejecuciones_etl"]
    K4 --> E([Old StatefulSet + PVC kept until the stage is closed])
```

- **Manifests:** `03b-database-cnpg.yaml` rewritten for the new image; `base` stops including `03` and switches to
  `03b`; the CNPG operator (pinned version) is installed with its manifest/Helm as a platform component.
  Instances: **1 locally/at home** (memory), **2 in the cloud** (primary + replica, enough to test failover
  with 2 nodes; `03b` said 3 — accepted and validated, for cost).
- **What does not change:** schema (migrations 001–015 stay the same), OSM network and IDs (D43), `grafana_ro` role,
  `ejecuciones_etl`, continuous aggregate (refreshed after restoring, as in D43).
- D39's memory parameters move to the `Cluster`'s `spec.postgresql.parameters`.

### 5.2 Stage B — Persistent base in Azure

**Terraform in two roots** (`deploy/terraform/`):
- `persistente/` (created once and costs cents per month):
  - resource group; storage account with containers `dumps` and
    `tfstate` (Terraform remote state, with Azure Blob's native locking);
  - **Azure Key Vault** with the secrets (database, TomTom, API tokens, Grafana, ntfy). Terraform creates the vault,
    not the values: they are loaded once by hand with `az keyvault secret set --file`, so they end up neither in the
    `tfstate` nor in the shell history (D52);
  - Azure budget with email alerts (e.g. 25/50/80 % of the annual credit).
  - **No persistent image registry** — accepted and validated: an ACR Basic (~$5/month) would eat ~60 % of the annual
    Azure for Students credit. The ACR lives in the ephemeral `aks/` root and images are pushed at the start of each
    session (slower; it pays to reduce image size, a risk already noted in `KUBERNETES.md`).
  - This root's `tfstate` starts locally and is migrated to the `tfstate` container after the first `apply`
    (chicken-and-egg problem; procedure documented).
- `aks/` (ephemeral, §5.3).

**Dumps:**
- Taken from the home database with `pg_dump -Fc` by the session script, with a `sha256` file beside them. A **fresh
  dump per session by default**; an existing dump file can be passed instead — accepted and validated.
- Uploaded to `dumps` with the user's own `az login` identity, so no storage key is kept at home — accepted and validated.
- **Only the last 2 are kept** in Azure, to bound the storage cost — accepted and validated.
- The ETL does not need to be suspended: `pg_dump` reads a consistent snapshot.
- A dump holds no roles or secrets: those come from the manifests and Key Vault.

**Stage verification:** `terraform apply` of `persistente/` from scratch; a dump uploaded, downloaded again and
matching its `sha256`.

### 5.3 Stage C — Ephemeral AKS cluster and `nube` overlay

**`deploy/terraform/aks/`** (reads `persistente/`'s data via `terraform_remote_state` or data sources):
- AKS free tier, 1 pool of **2 small nodes** (size chosen by the builder from the `KUBERNETES.md`
  baseline and the subscription's vCPU quota), managed identity.
- Session ACR Basic, with `AcrPull` for the cluster; destroyed with it.
- **Workload Identity**: the restore `Job` (read the dump from Blob) and External Secrets (read from Key Vault)
  without keys stored in the cluster.
- Public IP with an **Azure DNS label** (`<label>.<region>.cloudapp.azure.com`): gives a name for TLS without
  buying a domain — accepted and validated.
- Region: the closest to SLP among those **allowed by the student subscription's policy** and with AKS
  (candidates: `mexicocentral`, `southcentralus`); the builder confirms it as the first step of stage B.

**Platform in the cluster** (pinned versions, installed from repo scripts):
- CNPG operator.
- **External Secrets Operator** reading from Key Vault — accepted and validated, instead of Sealed Secrets: with a cluster that
  is destroyed and recreated, the Sealed Secrets key would be lost on every session; Key Vault persists outside the cluster.
- **Traefik** as Ingress (the same controller as k3d: parity with local) + **cert-manager** with Let's Encrypt
  (HTTP-01). **Access: token + TLS, hardened** (decided by the user, D49), no IP list: the phone on mobile data
  changes IP. A private network (e.g. Tailscale) is an optional later step. Hardening:
  - **Rate limit per client** with a Traefik `rateLimit` middleware on the API Ingress; over the limit → 429.
    It needs the real client IP: Traefik's Service uses `externalTrafficPolicy: Local` — accepted and validated; with the
    default (`Cluster`) clients can reach Traefik with a node's address and share one limit.
  - **Only `/api` is published.** The `nube` overlay removes `/docs` and `/openapi.json` from the Ingress (the
    local one keeps them, D32); in the cloud they are reached with `kubectl port-forward`.
- `kube-prometheus-stack` with the same values as locally + cloud adjustments; dashboards and alerts from
  `platform/` unchanged. **Alerts: Grafana Alerting with ntfy, same as locally** — accepted and validated; it contradicts
  D31 ("Alertmanager in the cloud"): duplicating the rules in two formats does not teach enough for its cost.
  A different ntfy topic from home's.

**`deploy/k8s/overlays/nube/` overlay:**
- CNPG `Cluster` with 2 instances, Azure managed `storageClass`, created empty (`bootstrap.initdb`).
- A **restore `Job`** that loads the dump (§5.4).
- API with 2 replicas (PDB and `topologySpreadConstraints` already exist in `base`), PgBouncer 2 replicas.
- **All database traffic goes to the primary**, as locally: API → PgBouncer → `geotracker-db-rw`. The replica exists
  for failover and `geotracker-db-ro` is not used (D52): the API has a single connection (`DB_HOST`), so splitting
  reads would need a second pooler or a code change.
- **ETL `CronJob` with `suspend: true`**, and it stays suspended (anti-goal: two ETLs).
- **No OSM network `Job`**: the network arrives with the restore.
- Migrations `Job` unchanged (idempotent: after restoring it must apply nothing).
- Secrets via `ExternalSecret` (same `Secret` names as locally: `geotracker-secret`, `grafana-secret`).
- Images from ACR with a fixed tag (not `latest`): the builder defines the tagging scheme; CI/CD will
  automate it later.

**Session scripts** (`deploy/scripts/` or similar): `nube-arriba.sh` (dump and upload → terraform apply `aks/` →
platform → database → restore → the rest of `overlays/nube` → wait until everything is healthy) and `nube-abajo.sh`
(destroy `aks/`, checking that no orphaned disks or IPs remain). `persistente/` is never destroyed from these scripts.

**Order inside the cluster:** the migrations `Job` and the API start only after the restore has finished; migrations
applied to the empty database would collide with it. The builder decides how the manifests are split to achieve it.

### 5.4 Stage D — Restore from a dump

**Session (repeatable, the central criterion of the phase):**
1. `nube-arriba.sh` with a dump from home.
2. **Restore `Job`:** downloads the dump and checks its `sha256`; fails if the TimescaleDB version differs from the
   dump's; with `grafana_ro` already created, runs `timescaledb_pre_restore()`, `pg_restore`,
   `timescaledb_post_restore()` and `ANALYZE`.
3. **Restore verifier** (generalizes D43's): compares home vs cloud per day and table (exact counts and sums
   in `numeric`, the sum weighted by `u`) over the time range the dump covers; same free-flow route;
   equal `schema_migrations` and extension versions.
4. Cloud tests: real route over HTTPS with token; no token → 401; HTTP without TLS → redirected; `/docs` and
   `/openapi.json` on the public address → 404; a burst over the rate limit → 429, while a second client (another
   public IP) still gets through; delete the database's primary pod → the replica takes over and the API keeps
   responding (failover); dashboards and alerts loaded.
5. Record times (how long the upload and the restore take) and the session's cost.
6. `nube-abajo.sh`.

With the ETL suspended, the traffic data in the cloud is only as fresh as the dump: once it is older than 30 min,
routes use free-flow speeds (`trafico.vigente = false`).

**Session (UML: sequence).**

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant SC as nube-arriba.sh / nube-abajo.sh
    participant CA as Home database
    participant BL as Blob (dumps)
    participant TF as Terraform aks/
    participant AZ as Azure
    participant K as AKS
    participant VR as Verifier

    U->>SC: nube-arriba.sh
    SC->>CA: pg_dump -Fc
    SC->>BL: upload dump + sha256
    SC->>TF: terraform apply
    TF->>AZ: AKS, ACR, public IP + DNS, identities
    SC->>AZ: push images to ACR
    SC->>K: platform (CNPG, ESO, Traefik, cert-manager, kps)
    SC->>K: database: empty CNPG Cluster + grafana_ro
    SC->>K: restore Job
    K->>BL: download the dump
    K->>K: check sha256 and version, restore
    SC->>K: rest of overlays/nube: migrations (nothing pending) · API · ETL suspended
    U->>VR: verify restore
    VR->>CA: counts and sums per day (over the dump's range)
    VR->>K: same queries in the cloud
    VR-->>U: identical / differences
    U->>K: tests: HTTPS + token, no token → 401, /docs → 404, rate limit → 429, primary failover
    U->>SC: nube-abajo.sh
    SC->>TF: terraform destroy (checks orphaned disks and IPs)
```

### 5.5 Documentation and decisions

- `docs/KUBERNETES.md`: phase 2 rewritten with this design; questions 8 (Terraform/`tfstate`) and 10 (channel) closed.
- `DECISIONES.md`: one entry per stage decision (image/versions, upgrade, Terraform in two roots, dump upload and
  restore, External Secrets, Traefik + DNS label, cloud alerts). Already recorded: API access (D49) and the cloud's
  data (D50), the acceptance of this design (D51) and Ansible, secrets loading and database traffic (D52). D45–D48
  are reserved by the stage A plan.
- `DATABASE.md`: new engine versions.
- Runbooks: upgrade, cloud session (including the restore).

## 6. Approaches considered

### Data in the cloud

| Approach | Pros | Cons |
|---|---|---|
| **1. Home history from a dump (chosen)** | Real data and restore practice; nothing runs between sessions | Only as fresh as the dump; upload and restore on every session |
| 2. Continuous (WAL) backups from home + weekly `pg_dump` | Minutes of loss; point-in-time recovery; teaches CNPG backups | More to build and operate; storage that grows while idle |
| 3. Empty database + OSM network | Simplest; nothing to move from home | Little traffic data to try |

**Chosen: 1**, by the user (2026-11-28, D50): the cloud is only for learning and is deployed and destroyed on demand.
It replaces the 2026-11-20 choice of approach 2.

### API access in the cloud

| Approach | Pros | Cons |
|---|---|---|
| **A. Token + TLS, hardened (chosen)** | Works from any network, including mobile data; exercises public HTTPS | The endpoint is visible to internet scanners |
| B. A + IP allow-list | A stolen token is useless from other addresses | The list must be updated whenever an address changes; needs the real client IP |
| C. Private network (Tailscale) | No public endpoint | A client on every device and an outside service; does not exercise public TLS |

**Chosen: A**, by the user (2026-11-27, D49): sessions last hours or days and the phone is one of the clients, so
an IP list adds friction for limited extra protection.

## 7. Decided by the user vs proposed calls

**Decided by the user:** learning only, deployed and destroyed on demand to save credit; home server as the real
system; the home history in the cloud from a dump; CI/CD later; access to the API in the cloud by token + TLS (no IP
list), with rate limiting at Traefik and without public `/docs` or `/openapi.json`; Azure for Students subscription;
Ansible out of the whole phase, preferring a simpler, more manual cloud deployment (D52).

**Proposed calls, accepted and validated by the user (2026-11-28):** CloudNativePG in every environment (proposed on 2026-11-20 together with continuous
backups; kept for failover practice and one database setup everywhere); PostgreSQL 17; upgrade path via an
intermediate TimescaleDB version; 2 database instances in the cloud and 1 at home; Terraform in two roots; ephemeral
per-session ACR (not persistent, because of the annual credit); a fresh dump per session by default, uploaded with
`az login`, last 2 kept; restore as a `Job` in the cluster; no takeover and the cloud ETL always suspended; External
Secrets + Key Vault instead of Sealed Secrets; Traefik + Azure DNS label instead of an own domain; rate limit per
client with `externalTrafficPolicy: Local`; Grafana Alerting in the cloud (reverts part of D31); no OSM `Job` in the
cloud; Ansible, if used at all, belongs to the home server project, where there are hosts to prepare.

**Added after the approval (2026-11-30, my calls, reviewable):** Key Vault values loaded by hand, outside Terraform; all
database traffic through PgBouncer to the primary.

## 8. Left to the builder

Exact versions (CNPG image, TimescaleDB, PostGIS, pgRouting, operator, charts, Terraform/azurerm provider); node
size and region within the student subscription's policy and quota; image tagging scheme; exact shape of the session
scripts and the verifier; the restore `Job`'s image and disk space for the dump; how the manifests are split so the
restore runs first; Azure resource names; rate limit values (average and burst); how to expose Grafana in the cloud
(port-forward or behind the same Ingress with authentication).
