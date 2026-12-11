# Deployment status

Start with the [OKE deployment runbook](README.md). Check a box only after its verification passes. Keep credentials, connection strings, kubeconfigs, private endpoints, and resource IDs out of Git. Record environment-specific details outside the checkout.

## Tokyo verification, 2026-12-11

This is a test deployment for disposable data. PostgreSQL and OCI Cache each have one node. The chart remains set to one LiteLLM replica and one worker, with autoscaling off. PostgreSQL automatic backups and point-in-time recovery are disabled. No Cache backup was created for this setup. The OKE worker pool was left unchanged.

| Area | Completed and verified | Remaining |
| --- | --- | --- |
| OKE | Verified instance-principal access to the private Tokyo API and two Ready `amd64` workers. Created the `litellm` namespace, `litellm-postgres-ca` ConfigMap, and `litellm-master-key-secret`. | Keep targeting the verified context explicitly. Review cluster admission policy before applying the Helm render. |
| PostgreSQL | Created the `litellm` database and dedicated `litellm_app` login. Created `litellm-writer-secret`. The application login connected from OKE with `sslmode=verify-full` and created a table and index in a transaction that was rolled back. | Rotate the admin credential found in local notes after selecting an approved secret store. No OCI Vault was visible in the target compartment. |
| OCI Cache | Attached the dedicated `litellm` user and disabled the `default` user. Created `litellm-redis-secret`. From OKE, authenticated `PING` and a read-only `EVAL` passed with TLS hostname verification, and unauthenticated `PING` was rejected. | Confirm LiteLLM uses Redis coordination after startup. |
| Image and model | Built the `linux/amd64` image from fork commit `29c74e73a0b81a7affc59af394f1e5b4022bfeef`. The Dockerfile import check passed, and the local proxy returned HTTP 200 on `/health/liveliness`. Tokyo OCIR reports the image as available at `sha256:6c061f90ceb84170c8ab69c71cc38b95c220d1cbaa51faa5d3ee0956cb6f6bfa`. The `litellm-ocir` image-pull Secret exists. | Pin the verified digest in the private values file and verify that OKE can pull it. Create `litellm-oci-provider` if using the OCI model example. Confirm the model and inference signing method. |

The temporary diagnostic pods were removed. The cluster warned about public registries, default ServiceAccounts, and Secret environment variables during preflight. Use the approved OCIR image and review the chart render against the target cluster's policy. No Helm install or model inference has been run.

## First private deployment

- [x] **OKE access.** The intended kubeconfig context reaches ready nodes, and the `litellm` namespace exists.
- [x] **PostgreSQL app access.** The application role connects to the direct writer from the pod network over hostname-verifying TLS and can create migration objects in the LiteLLM database.
- [ ] **PostgreSQL admin credential.** Select an approved secret store, rotate the admin password, and remove the old value from the local notes.
- [x] **OCI Cache.** The dedicated user can connect from the pod network over hostname-verifying TLS. Authenticated `PING` succeeds, and unauthenticated `PING` is blocked.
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
