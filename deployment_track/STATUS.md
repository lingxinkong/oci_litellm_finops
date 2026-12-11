# Deployment status

Start with the [OKE deployment runbook](README.md). Nothing in this checklist has been verified against a live environment yet. Check a box only after its verification passes. Record dates, owners, and redacted results in a private copy outside the checkout if the notes contain environment details. Keep credentials, connection strings, kubeconfigs, private endpoints, and resource IDs out of Git.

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
