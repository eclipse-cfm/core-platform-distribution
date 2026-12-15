# Core Platform Distribution

A Helm chart that deploys all required components to run a multi-tenant dataspace based on EDC
connector components, the CFM agents and managers, and the security/gateway layer — together
with the infrastructure (PostgreSQL, Vault, NATS) and an in-chart observability stack. 

It is a one-click installation: one `helm install` brings up a complete, self-contained dataspace
platform suitable for local/dev clusters (KinD, Minikube, Docker Desktop) out of the box.

## What's in the box

| Layer                           | Components                                                                                                               |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| **EDC runtimes**                | control plane, data plane, identity hub, issuer service, siglet                                                          |
| **CFM applications**            | agents (jwtlet, edcv, ih, registration, onboarding), key-management (lifecycle) agent, provision manager, tenant manager |
| **Security / gateway**          | jwtlet, clearglass, Traefik Gateway + GatewayClass, forward-auth middlewares                                             |
| **Infrastructure** (in-chart)   | PostgreSQL, Vault (dev mode), NATS                                                                                       |
| **Observability** (in-chart)    | Jaeger, Prometheus, Loki, Grafana, wired via OTLP                                                                        |
| **Bootstrap**                   | Postgres DB/user init, NATS stream, Vault seed, and app seed jobs (Helm hooks)                                           |
| **Database migrations**         | One Flyway Job each for control plane, identity hub and issuer service (Helm hook on upgrade)                            |

All infrastructure and the observability stack are deployed as in-chart templates (under
`templates/infra-glue/` and `templates/telemetry/`) rather than community sub-charts, so the
chart has no external dependencies and the Service names match the OTLP endpoints in the
telemetry config.

## Prerequisites

- Kubernetes cluster with the **Gateway API** CRDs installed and a **Traefik** Gateway
  controller (the chart ships a `GatewayClass` keyed to `traefik`; disable it if your cluster
  already provides one — `security.gatewayClass.enabled=false`).
- Helm 3.8+ (OCI support).
- The chart pulls application images from `ghcr.io` by default (`imageRegistry`). Ensure the
  cluster can reach the registries or point the values at images you can pull.
  The CFM Provision Manager comes from `ghcr.io/eclipse-cfm/cfm/pmanager`; the Tenant Manager and
  the CFM agents come from `ghcr.io/eclipse-cfm/cfm-dataspace/<name>` (since CFM 0.1.0). If you
  override `cfm.*.image.repo`, point the Tenant Manager and agent images at `eclipse-cfm/cfm-dataspace`.

## Installation

The chart is published as an OCI artifact to GitHub Container Registry:

```bash
helm upgrade --install core-platform \
  oci://ghcr.io/eclipse-cfm/charts/core-platform-distribution \
  # optional: --version <version> \
  --namespace edc-v --create-namespace \
  --wait --timeout 15m
```

Note: The published package is public, so no registry login is required to pull. If you hit a
`403 denied`, it is almost always a **stale `ghcr.io` credential** being sent instead of an
anonymous request — clear it with `helm registry logout ghcr.io` (and `docker logout ghcr.io`).

### From a local checkout

```bash
helm upgrade --install core-platform . \
  --namespace edc-v --create-namespace --wait --timeout 15m
```

> The chart has no community sub-chart dependencies — all infrastructure ships as in-chart
> manifests — so there is no `helm dependency build` step.

## Configuration

All configuration lives in [`values.yaml`](values.yaml), which is heavily commented. The most
useful knobs:

| Key                                                            | Purpose                                                                             |
|----------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `imageRegistry`                                                | Default registry prefixed to first-party images without a host (default `ghcr.io`). |
| `prefixWorkloadNames`                                          | Prefix the app Deployments and bootstrap/seed Jobs with the release name (`<release>-controlplane`, ...), like the in-chart infra. Names of Services, ServiceAccounts, ConfigMaps and Secrets — i.e. DNS and identities — never change. Default `false`. |
| `global.namespace`                                             | Target namespace / DNS segment (default `edc-v`).                                   |
| `global.host`, `global.gatewayName`, `global.gatewayClassName` | Gateway/HTTPRoute exposure.                                                         |
| `global.external.*`                                            | Externally reachable Gateway address; see [External exposure](#external-exposure-dsp--dcp). |
| `global.imagePullPolicy`                                       | Default pull policy; each component can override via its own `imagePullPolicy`.     |
| `global.debug.enabled`                                         | Emit a JDWP agent (port 1044) for the JVM-based EDC apps. **Dev only.**             |
| `postgresql` / `vault` / `nats`                                | Enable/disable and configure the in-chart infra services.                           |
| `telemetry.*`                                                  | Toggle and configure the observability backends and OTLP endpoints.                 |
| `security.*`                                                   | Gateway, jwtlet, clearglass, and forward-auth middlewares.                          |
| `edc.*` / `cfm.*`                                              | Per-component image, replicas, pull policy, and resources.                          |
| `edc.<component>.migrations.*`                                 | Migration image of control plane, identity hub and issuer service; see [Database migrations](#database-migrations). |
| `seedJobs.*`                                                   | Bootstrap/seed hook jobs and their images.                                          |

Each `edc.*` / `cfm.*` / `security.*` component exposes `enabled`, `image.{repo,tag}`,
`replicas`, `imagePullPolicy` (empty = inherit `global`), and `resources`.

The EDC runtimes (`edc.controlplane`, `edc.identityhub`, `edc.issuerservice`) and `edc.siglet` also take
`extraEnv` and `extraEnvFrom`, rendered verbatim after the chart's own `env` / `envFrom`, to pass settings
the chart has no dedicated value for. An `env` entry wins over the component's ConfigMap, so an EDC setting
can be overridden under its config key:

```yaml
edc:
  controlplane:
    extraEnv:
      - name: edc.http.client.max.requests
        value: "128"
      - name: JAVA_TOOL_OPTIONS   # replaces the JDWP agent of global.debug.enabled
        value: "-XX:MaxRAMPercentage=75"
```

> **Defaults are dev-oriented.** Vault runs in dev mode with a `root` token, Postgres
> persistence is disabled, credentials are placeholders, and debug agents are on. Review and
> harden every one of these before any non-local use.

## Database migrations

The EDC runtimes do not create their database tables themselves. For the control plane, the
identity hub and the issuer service the chart therefore runs one Job each with the component's
migration image that EDC publishes next to the runtime image (Flyway plus the SQL scripts of one EDC
version, see the [Connector](https://github.com/eclipse-edc/Connector/blob/main/launcher/README.md)
and the [IdentityHub](https://github.com/eclipse-edc/IdentityHub/blob/main/launcher/README.md)).
The Job applies the scripts that are missing and does nothing when the schema is up to date.

| Component      | Job                                    | Database        | Image (`edc.<component>.migrations.image`) |
|----------------|----------------------------------------|-----------------|--------------------------------------------|
| control plane  | `controlplane-migrations-r<revision>`  | `controlplane`  | `ghcr.io/eclipse-edc/controlplane-migrations`  |
| identity hub   | `identityhub-migrations-r<revision>`   | `identityhub`   | `ghcr.io/eclipse-edc/identityhub-migrations`   |
| issuer service | `issuerservice-migrations-r<revision>` | `issuerservice` | `ghcr.io/eclipse-edc/issuerservice-migrations` |

When the Job runs depends on whether the database exists before the release is applied:

- **`helm upgrade`**: the Jobs are `pre-upgrade` hooks. Helm runs them to completion before it
  touches the runtimes; if one fails, the upgrade stops and the old runtimes keep running.
- **External Postgres** (`postgresql.enabled: false`): `pre-install` and `pre-upgrade` hooks.
- **First install with the in-chart Postgres**: plain Jobs that run next to the workloads, like
  `postgres-init`. A `pre-install` hook would run before this chart's Postgres exists, and under
  `helm install --wait` a `post-install` hook would wait for runtimes that cannot become ready
  without their tables.

In every case the runtime waits in its `wait-for-migrations` init container until its database
is at the version of the migration image, so it never starts on a schema that is missing or
behind. The init container only checks (`flyway validate`); it changes nothing.

- **Keep the tags in step.** A migration image belongs to one EDC version; use the same tag as
  the runtime image of the same component.
- **Existing databases.** Flyway refuses a database that already has tables but no migration
  history, which is what a runtime with the former `edc.sql.schema.autocreate` left behind.
  Recreate such a database, or let Flyway adopt it once by adding `FLYWAY_BASELINE_ON_MIGRATE=true`
  and `FLYWAY_BASELINE_VERSION=0` to `edc.<component>.migrations.env`.
- **Migrating elsewhere.** Set `edc.<component>.migrations.enabled: false` when the schema is
  migrated outside of this chart, e.g. by a pipeline. Job and init container are then left out.

## External exposure (DSP / DCP)

Most APIs in this chart are operator-facing and sit behind the clearglass forward-auth
middleware (`jwt-auth`), which requires a jwtlet-issued token. The DSP and DCP endpoints are
different: they are talked to by *counterparties*, who hold no jwtlet token and are instead
authenticated in-app — DSP validates DCP credentials, the credential service validates the
caller's self-issued token, and DID documents are public. They are therefore routed
**without** the `jwt-auth` middleware, and their paths are forwarded **unrewritten**:

| External URL                                                                  | Backend                | `web.http.*` context |
|-------------------------------------------------------------------------------|------------------------|----------------------|
| `<host>/api/dsp/<participantContextId>/<dataspace profile>`                    | `controlplane:8082`    | `protocol`           |
| `<host>/api/credentials/v1/participants/<participantContextId>`               | `identityhub:7082`     | `credentials`        |
| `<host>/api/issuance/v1/participants/issuer`                              | `issuerservice:10012`  | `issuance`           |
| `<host>/statuslist/<statusListCredentialId>`                                  | `issuerservice:9999`   | `statuslist`         |
| `identity.<host>/<participantContextId>/did.json`                             | `identityhub:7083`     | `did`                |
| `issuer.<host>/issuer/did.json`                                               | `issuerservice:10016`  | `did`                |

Each is toggleable (`edc.<component>.<endpoint>.exposed`). The four path-based ones are
configurable via `.path`, which must stay in sync with the matching `web.http.<context>.path`
because there is no `URLRewrite` in between.

The status list is counterparty-facing even though no counterparty calls it as an API: every
credential the issuer signs names its status list by URL, and whoever verifies the credential —
the holder's IdentityHub before presenting it, the counterparty's control plane after receiving
it — downloads the list from there to check revocation.

The DSP endpoint's trailing segment is the **name of a dataspace profile**: the control plane
serves one protocol context per registered profile. A participant's DID document advertises it
under `edc.controlplane.dataspaceProfiles.advertisedProfile` (default
`http-dsp-profile-2025-1`, the built-in profile); a deployment that registers its own profile
through the Management API must set that value to the profile's `name`, or its participants
publish a `ProtocolEndpoint` that 404s.

The two DID endpoints get their **own hostname** (`edc.<component>.did.host`, defaulting to
`identity.`/`issuer.` + the external host) and their own HTTPRoute matching `/` — see below.

### Advertised URLs

Routing traffic *in* is only half the job: the URLs the platform publishes about itself must
also be externally resolvable. `global.external` drives all of them — the DSP callback address
(`edc.dsp.callback.address`), the status list URL written into every issued credential
(`edc.statuslist.callback.address`), the `ProtocolEndpoint`, `CredentialService` and
`IssuerService` endpoints written into DID documents, and the `did:web` identifiers themselves.

Note the two DSP addresses are produced differently. `edc.dsp.callback.address` carries no
profile segment: the control plane appends the one of the profile context handling the request,
so callbacks always match the profile actually in use. The `ProtocolEndpoint` in a participant's
DID document is instead written once at provisioning time, from a static template
(`controlplane.protocol.url` in the cfm-agents config) — which is why the profile it names is
configuration rather than something derived.

The issuer DID is derived from its route hostname, so the DID and the HTTPRoute serving it
cannot disagree — `IssuerService` reconstructs the DID from the incoming request and looks it up
by exact match, so a mismatch returns an empty document rather than an error. Set
`edc.issuerservice.did.id` to pin the DID instead when it is not yours to choose (assigned by a
registry, or one that must survive an infrastructure move); the route hostname is then parsed
back out of the DID, and setting both `id` and `host` is rejected.

### `did:web` and the DNS requirement

`did:web` identifiers encode the URL their document is served from, and EDC reconstructs the
DID from the *incoming request* (authority + path) to look it up. Two consequences:

1. **The DID routes cannot be rewritten**, and the DID's authority is whatever `Host` the
   backend sees. Each DID endpoint therefore gets a dedicated hostname, which leaves the path
   segments free for the participant context id alone:
   `did:web:identity.cpd.localhost:alice` ⇄ `GET http://identity.cpd.localhost/alice/did.json`.
   Participant DIDs are minted outside this chart (ih-agent / participant profiles) —
   `helm status` prints the exact prefix to build them from.
2. **DIDs are resolved from inside the cluster too** (e.g. the control plane resolving the issuer
   DID), so the DID hostnames must resolve to the Gateway from *both* sides. On a plain
   KinD/Minikube cluster a `*.localhost` name resolves to the pod's own loopback and resolution
   fails. Verify from a pod:

```bash
kubectl -n edc-v run didcheck --rm -it --restart=Never --image=debian:stable-slim -- getent hosts issuer.cpd.localhost
```

It must return the Traefik Service's ClusterIP. **Use a glibc image, and not `curl`** — musl
(Alpine, hence `curlimages/curl`) and `curl` itself each resolve `*.localhost` to loopback
internally without querying DNS, so either fails here whether or not the setup is correct. The
JVM runtimes that actually resolve these DIDs do neither.

If it fails, point the names at the Traefik gateway Service in CoreDNS — add `rewrite` lines
inside the `.:53` block of the `coredns` ConfigMap in `kube-system`:

```
rewrite name identity.cpd.localhost traefik.traefik.svc.cluster.local
rewrite name issuer.cpd.localhost   traefik.traefik.svc.cluster.local
```

Both halves of the target are deployment-specific and getting either wrong fails **silently**,
with the rewritten name simply falling through to the upstream resolver:

- the Service name and namespace — read them off your controller:
  ```bash
  kubectl -n kube-system get svc -A -l app.kubernetes.io/name=traefik
  ```
- the trailing DNS domain, which must be the cluster's own — i.e. `global.clusterDomain` minus
  its `svc.` prefix, **not** `cluster.local` unless that is what the cluster actually uses. A
  cluster built with a custom `dnsDomain` (kubeadm `networking.dnsDomain`) serves only that zone,
  so `…svc.cluster.local` NXDOMAINs there. Confirm with:
  ```bash
  kubectl -n kube-system get cm coredns -o jsonpath='{.data.Corefile}' | grep kubernetes
  ```

The same applies to `global.host` itself if counterparty connectors run in this cluster and
call each other's DSP endpoints.

## Publishing

`.github/workflows/publish-chart.yaml` lints and templates the chart, then packages and pushes
it to `oci://ghcr.io/<owner>/charts` on version tags (`v1.2.3` / `1.2.3`) and creates a matching
GitHub release. The chart `version`/`appVersion` are taken from the tag (a leading `v` is
stripped); manual `workflow_dispatch` runs package the version already in `Chart.yaml`.

To cut a release:

```bash
git tag x.y.x
git push origin x.y.z
```

## Layout

```
Chart.yaml            chart metadata (no sub-chart dependencies)
values.yaml           all configuration (commented)
templates/
  edc/                EDC connector apps + their configs
  cfm/                CFM agents and managers + their configs
  security/           jwtlet, clearglass, middlewares, RBAC, service accounts
  telemetry/          Jaeger, Prometheus, Loki, Grafana
  infra-glue/         Postgres, Vault, NATS, namespace, Gateway/GatewayClass, telemetry config
  hooks/              Postgres/NATS/Vault bootstrap + app seed jobs
  NOTES.txt           post-install notes
```
