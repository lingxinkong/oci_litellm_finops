# Deployment status

Start with the [OKE deployment runbook](README.md). Check a box only after its verification passes. Keep credentials, connection strings, kubeconfigs, private endpoints, and resource IDs out of Git. Record environment-specific details outside the checkout.

## Tokyo verification, 2026-12-11

These checks used the host's OCI instance principal in `ap-tokyo-1`. No application or data-plane credentials were used.

| Area | Verified | Remaining before install |
| --- | --- | --- |
| OKE | The cluster is active. The Tokyo context in the operator host's `~/.kube/config` uses instance principal authentication. `kubectl` reached the private API and both `amd64` nodes were Ready. | Create the `litellm` namespace. |
| PostgreSQL | PostgreSQL 17.6 is active. The private writer endpoint and CA are available through OCI. Automatic backups and point-in-time recovery are disabled. | Rotate the admin password found in local notes and move it to the approved secret store. Create the `litellm` database and `litellm_app` login with the privileges needed by the migration Job. Enable backups before storing real spend data. |
| OCI Cache | Valkey 8.1 is active and non-sharded. No custom users are attached. | Attach a dedicated cache user, verify unauthenticated access is blocked, and store the authenticated TLS URL in a Secret. |
| Pod connectivity | OKE and the data services use private subnets in the same VCN. The inspected subnet security lists allow traffic between them. | From the pod network, verify DNS and an authenticated PostgreSQL query and Cache `PING`, both over TLS with hostname verification. |
| Image and model | No dedicated LiteLLM OCIR repository was visible in the target compartment. | Select an approved private repository, publish an `amd64` image from the fork, and pin its digest. Confirm the first model and the proxy's supported inference signing method. |

Create the Secrets and PostgreSQL CA ConfigMap listed in [the runbook](README.md#5-prepare-secrets-values-and-the-migration-hook) before running Helm. The migration Job needs its database credentials and CA before the main release starts. No Helm install, pod-to-data-service connection, or model inference has been verified yet.

## First private deployment

- [ ] **OCI scope and OKE access.** Region, resource owners, budget, and private network paths agreed. The intended kubeconfig context reaches ready nodes, and the `litellm` namespace exists.
- [ ] **PostgreSQL.** Backups are enabled. The application role connects to the direct writer from the pod network using hostname-verifying TLS and can access the LiteLLM database.
- [ ] **OCI Cache.** The intended cache user connects using TLS from the pod network. Authenticated `PING` succeeds with the endpoint and topology used by LiteLLM.
- [ ] **Image and model.** The fork commit and OCIR digest are recorded. OKE can pull the image for the selected node architecture. The intended model and region are confirmed, with a supported signing method.
- [ ] **Configuration and install.** Namespace Secrets and the CA ConfigMap exist. Helm renders the pinned image and private Service. The migration Job succeeds, and the proxy rollout reaches Ready.
- [ ] **Inference and spend.** A virtual-key request reaches OCI Generative AI. The corresponding spend appears under the expected team and survives a pod restart. Proxy logs confirm that coordination uses Redis.

## Before wider use

- [ ] **Client access, if needed.** The intended network reaches the service over HTTPS, and admin access is restricted.
- [ ] **Scale-out, if needed.** Two replicas enforce shared limits and budgets during a bounded test. PostgreSQL connections and cache capacity have headroom.
- [ ] **Operations.** Monitoring, alert owners, secret rotation, backup restore, and rollback have been verified or rehearsed for this environment.

## Run record template

| Field | Record for each rollout |
| --- | --- |
| Date and operator | UTC date, owner, and change reference |
| Environment | Region, kubeconfig context, namespace, and Helm release |
| Artifact | Fork commit, chart revision, OCIR digest, and Helm revision |
| Data protection | Backup or recovery point reference and compatibility decision |
| Result | Migration, readiness, inference, spend, and cache verification |
| Next action | Open issue, owner, and next verification |
