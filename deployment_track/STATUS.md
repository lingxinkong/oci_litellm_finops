# Deployment status

Start with the [OKE deployment runbook](README.md). Check a box only after its verification passes. Keep credentials, connection strings, kubeconfigs, private endpoints, and resource IDs out of Git. Record environment-specific details outside the checkout.

## Tokyo verification, 2026-12-11

This is a test deployment for disposable data. PostgreSQL and OCI Cache each have one node. The chart remains set to one LiteLLM replica and one worker, with autoscaling off. PostgreSQL automatic backups and point-in-time recovery are disabled. No Cache backup was created for this setup. The OKE worker pool was left unchanged.

| Area | Completed and verified | Remaining |
| --- | --- | --- |
| OKE | Verified instance-principal access to the private Tokyo API and two Ready `amd64` workers. Created the `litellm` namespace, `litellm-postgres-ca` ConfigMap, and `litellm-master-key-secret`. | Keep targeting the verified context explicitly. |
| PostgreSQL | Created the `litellm` database and dedicated `litellm_app` login. Created `litellm-writer-secret`. The application login connected from OKE with `sslmode=verify-full`, and the Helm migration Job completed. | Rotate the admin credential found in local notes after selecting an approved secret store. No OCI Vault was visible in the target compartment. |
| OCI Cache | Attached the dedicated `litellm` user and disabled the `default` user. Created `litellm-redis-secret`. Authenticated `PING` passed with TLS hostname verification, unauthenticated `PING` was rejected, and the proxy logs confirmed Redis coordination. | Verify rate limits and spend tracking after adding a model. |
| Image | Built `linux/amd64` from fork commit `29c74e73a0b81a7affc59af394f1e5b4022bfeef`. Both OKE workers pulled the private OCIR image using `litellm-ocir`. The installed release pins `sha256:6c061f90ceb84170c8ab69c71cc38b95c220d1cbaa51faa5d3ee0956cb6f6bfa`. | Keep the image pinned for this test release. |

## First Helm install, 2026-12-11

Helm lint and the server-side dry run passed. OKE emitted warnings about Secret environment variables and pod security settings, but admitted the workloads. Install with the tested values file outside the repository. Set `KUBECONFIG`, `CONTEXT`, and `VALUES_FILE` as described in [the runbook](README.md#5-prepare-secrets-values-and-the-migration-hook).

```bash
helm install litellm litellm/deploy/helm/litellm --kubeconfig "$KUBECONFIG" \
  --kube-context "$CONTEXT" --namespace litellm --values "$VALUES_FILE" --wait --timeout 35m
kubectl --kubeconfig "$KUBECONFIG" --context "$CONTEXT" -n litellm \
  rollout status deployment/litellm-litellm --timeout=2m
```

Helm revision 1 is deployed. The `litellm-litellm-migrations` Job completed, and the `litellm-litellm` Deployment reached one Ready replica. The Service is `ClusterIP` on port `4000`, with no ingress. Through a temporary port-forward, `/health/liveliness`, `/health/readiness`, and `/ui` returned HTTP 200. An authenticated `/v1/models` request returned zero models as expected. Add a model through the private Admin UI before testing inference or spend.

## First private deployment

- [x] **OKE access.** The intended kubeconfig context reaches ready nodes, and the `litellm` namespace exists.
- [x] **PostgreSQL app access.** The application role connects to the direct writer from the pod network over hostname-verifying TLS and can create migration objects in the LiteLLM database.
- [ ] **PostgreSQL admin credential.** Select an approved secret store, rotate the admin password, and remove the old value from the local notes.
- [x] **OCI Cache.** The dedicated user can connect from the pod network over hostname-verifying TLS. Authenticated `PING` succeeds, and unauthenticated `PING` is blocked.
- [x] **Image and registry.** The fork commit and OCIR digest are recorded. Both OKE workers can pull the pinned image.
- [x] **Configuration and install.** The required Secrets and CA ConfigMap exist. The migration Job succeeded, the proxy rollout reached Ready, and the private Admin UI responded.
- [ ] **First model.** Add a model in the Admin UI and confirm its credentials and supported signing method.
- [ ] **Inference and spend.** A virtual-key request reaches the selected model. The corresponding spend appears under the expected team and survives a pod restart.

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
