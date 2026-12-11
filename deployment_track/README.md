# LiteLLM on OCI OKE

Use this runbook to deploy the fork to Oracle Kubernetes Engine (OKE) with OCI Database with PostgreSQL and OCI Cache. Check off each phase in [STATUS.md](STATUS.md) after verifying it. The [example Helm values](values.oke.example.yaml) start with a single LiteLLM proxy pod, a private `ClusterIP` Service, and no ingress. PostgreSQL holds keys, budgets, and spend logs. OCI Cache provides Redis-compatible coordination for live counters. Model response caching stays off.

For the Tokyo test environment, keep one LiteLLM replica and one worker, one PostgreSQL node, and one non-sharded Cache node. Leave autoscaling, database backups, and point-in-time recovery off. Use disposable data only. Review availability and recovery requirements before using this setup for real spend data. See [the verified status](STATUS.md#tokyo-verification-2026-12-11) before repeating any setup steps.

## 1. Prepare the OCI environment and OKE access

Choose the environment, region, compartment, and resource owners. Reuse an existing OKE cluster and VCN if they meet the requirements. Confirm that managed PostgreSQL, OCI Cache, and the intended Generative AI model are available in the selected regions. Check quotas, expected monthly cost, tagging, and backup requirements before provisioning. An OKE managed Linux node pool is a straightforward starting point. Leave room for the migration Job and rolling upgrades in addition to the proxy, which requests 1 CPU and 4 GiB by default.

Keep the OKE API, worker nodes, PostgreSQL, and OCI Cache on private paths. Allow the deployment operator to reach the Kubernetes API through the approved private network path. From the proxy and migration pod placement, allow DNS and the required connections to the PostgreSQL writer and cache on their actual listener ports. Allow registry pulls and HTTPS to the model endpoint from their respective callers. Use the actual node or pod source network for NSG rules, and check VCN routes and Kubernetes NetworkPolicies as well. Do not expose PostgreSQL or Redis to the internet.

Install OCI CLI, `kubectl` compatible with the cluster, Helm 3.8 or later, and Docker Buildx on the appropriate operator or build host. The chart requires Kubernetes 1.25 or later. Run the examples in a Bash shell with access to the private API. Use a separate kubeconfig outside the checkout and substitute your real profile, region, and cluster ID before running this:

```bash
export KUBECONFIG="$HOME/.kube/oke-litellm"
oci ce cluster create-kubeconfig --profile "$OCI_PROFILE" --region "$OCI_REGION" \
  --cluster-id "$OKE_CLUSTER_ID" --file "$KUBECONFIG" \
  --token-version 2.0.0 --kube-endpoint PRIVATE_ENDPOINT --with-auth-context
CONTEXT="$(kubectl config current-context)"
kubectl --context "$CONTEXT" get nodes -L kubernetes.io/arch
kubectl --context "$CONTEXT" create namespace litellm
```

Reuse the namespace if it already exists and is intended for this release. Confirm the selected context and ready node architecture before making changes.

## 2. Prepare managed PostgreSQL

Create or reuse an OCI Database with PostgreSQL system with a private **writer** endpoint. Record the writer FQDN, port, PostgreSQL version, backup schedule, and restore owner in the private deployment record. Download the CA certificate from the system's connection details. Use the FQDN and certificate for TLS hostname verification.

From an authorized private client, use the PostgreSQL administrator only to create a dedicated application login and database. For a fresh database, the following `psql` session makes the application login the owner so the chart's migration Job can create tables and indexes. Choose the password through your secret-management process when prompted. On PostgreSQL 17, if the administrator cannot `SET ROLE` to the new login, grant it the `SET` option temporarily before `CREATE DATABASE`, then revoke the `SET` option after creation.

```sql
CREATE ROLE litellm_app LOGIN;
\password litellm_app
CREATE DATABASE litellm OWNER litellm_app;
```

From the pod network, connect as `litellm_app` with `sslmode=verify-full` and the downloaded CA. Verify `SELECT current_database(), current_user;` returns the intended database and role. Confirm this path works for the migration Job as well as the proxy. Use the direct writer rather than a transaction pooler for migrations. Enable backups before loading real spend data.

## 3. Prepare OCI Cache

Create or reuse a private OCI Cache instance with a supported Redis-compatible engine such as Valkey. The example uses a **non-sharded** endpoint and a cache user with password authentication. Confirm that those options are supported by the selected engine and region. Associate a dedicated cache user with the cluster and grant the command and key permissions LiteLLM needs for coordination and rate limiting. Review the system-defined `default` user and verify that unauthenticated clients cannot use the cache. Use the client endpoint and TLS port from OCI. IAM permissions to manage the OCI resource do not provide data-plane login.

Test TLS and authenticated `PING` from the pod network using the intended user. Store the complete connection URL in the `redis-url` Secret key. Use the `rediss` scheme, percent-encode the username and password if needed, and set `ssl_cert_reqs=required` and `ssl_check_hostname=true` in the URL query. If the certificate chain needs a CA not in the image trust store, mount the CA and set `ssl_ca_certs` in the URL to the in-container path. Do not set `redis.host` or `redis.ssl*` when using this Secret URL option. For a sharded cache or IAM-based cache authentication, validate the chart and client settings for that configuration separately before deploying.

## 4. Publish the fork image and prepare the model

Create or reuse a private OCI Container Registry (OCIR) repository. Build with the [fork's Dockerfile](../litellm/deploy/docker/Dockerfile) from a clean checkout of the exact source commit to be deployed, with no local credentials or private deployment files in its build context. Log in to the regional registry using your approved OCI registry credentials before building. Set `IMAGE_REPOSITORY` to the regional registry, tenancy namespace, and repository path. In the example below, change `PLATFORM` to `linux/arm64` if the intended nodes are Arm. From the repository root:

```bash
IMAGE_TAG="$(git rev-parse HEAD)"
PLATFORM=linux/amd64
docker buildx build --platform "$PLATFORM" \
  --file litellm/deploy/docker/Dockerfile \
  --tag "$IMAGE_REPOSITORY:$IMAGE_TAG" --push .
docker buildx imagetools inspect "$IMAGE_REPOSITORY:$IMAGE_TAG"
```

Record the registry digest and source commit. Make sure OKE can pull that digest, including in the migration Job. The builder's registry login is separate from the namespace's image pull credentials.

Choose one supported OCI Generative AI chat model in the intended compartment and region. For the sample on-demand setup, set the provider model under `gateway.config.proxy_config.model_list` to `oci/` followed by the supported model ID. Confirm the model is available to the intended identity, that the identity has scoped permission to call inference, and that HTTPS is reachable from the proxy. The [OCI adapter](../litellm/llms/oci/common_utils.py) can use API signing credentials from environment variables or an explicitly configured signer. Binding an OKE ServiceAccount alone does not configure this adapter to sign requests.

## 5. Prepare Secrets, values, and the migration hook

Create or sync these objects in namespace `litellm` **before** the Helm install. Use OCI Vault or your approved secret-management process for secret material. Keep the environment-specific values file, resource IDs, and connection details outside the checkout. Never put passwords, keys, or full connection URLs in Helm values, Git, or tracking notes.

| Kind and name | Required fields |
| --- | --- |
| Secret `litellm-master-key-secret` | `master-key`, a generated LiteLLM admin key. Keep it stable across redeployments. |
| Secret `litellm-writer-secret` | `username` and `password` for `litellm_app`. |
| Secret `litellm-redis-secret` | `redis-url`, the complete TLS connection URL from step 3. |
| Secret `litellm-oci-provider` | Only for an OCI model configured in the Helm values. For API-key signing, use `OCI_REGION`, `OCI_COMPARTMENT_ID`, `OCI_TENANCY`, `OCI_USER`, `OCI_FINGERPRINT`, and the PEM in `OCI_KEY`. |
| Secret `litellm-ocir` | `.dockerconfigjson` with private registry pull credentials. Use type `kubernetes.io/dockerconfigjson`. |
| ConfigMap `litellm-postgres-ca` | `ca.crt` containing the PostgreSQL CA certificate. This is mounted in both the proxy and the migration Job. |

Copy [the example values](values.oke.example.yaml) to a private location and update the OCIR repository, tag, digest, PostgreSQL writer FQDN and port, and model ID. Check the [chart values](../litellm/deploy/helm/litellm/values.yaml) if you change Secret names, placement, or resource requests. Ensure that any policies, ConfigMaps, credentials, or ServiceAccount used by the migration Job already exist. The Helm pre-install hook runs before the release's ordinary resources are created.

To install before choosing a model, remove the `litellm-oci-provider` entry under `gateway.envSecrets`. Set `gateway.config.proxy_config.model_list` to `[]` and set `gateway.config.proxy_config.general_settings.store_model_in_db` to `true`. Keep the PostgreSQL, Redis, registry, and master-key Secret references. Use the private Admin UI to add a model later. The proxy cannot serve inference until you add one.

For example, set `POSTGRES_CA_FILE` to the local path of the downloaded CA and create the ConfigMap:

```bash
kubectl --context "$CONTEXT" -n litellm create configmap litellm-postgres-ca \
  --from-file=ca.crt="$POSTGRES_CA_FILE"
```

Set `VALUES_FILE` to the path of your completed values file. Set `KUBECONFIG` and `CONTEXT` to the intended cluster configuration and context. On the Windows operator host, use `$HOME/.kube/config` rather than the machine-wide `KUBECONFIG`, which can point to another cluster. Stop if lint or render fails. Inspect the output for the pinned image on both workloads, expected Secret references, CA mounts, one proxy replica, and no public Service or Ingress.

```bash
CHART=litellm/deploy/helm/litellm
helm lint "$CHART" --values "$VALUES_FILE"
helm template litellm "$CHART" --namespace litellm --values "$VALUES_FILE"
```

```bash
helm upgrade --install litellm "$CHART" --kube-context "$CONTEXT" \
  --namespace litellm --values "$VALUES_FILE" --wait --timeout 35m
kubectl --context "$CONTEXT" -n litellm rollout status deployment/litellm-litellm --timeout=5m
helm status litellm --kube-context "$CONTEXT" --namespace litellm
```

During the Helm operation, check the Job from a second terminal with the same kubeconfig and context. The chart removes completed Jobs after a short TTL, so capture the redacted result before it disappears. For a blocked install, start with these commands:

```bash
kubectl --context "$CONTEXT" -n litellm get pods,job,svc
kubectl --context "$CONTEXT" -n litellm logs job/litellm-litellm-migrations
kubectl --context "$CONTEXT" -n litellm logs deployment/litellm-litellm
kubectl --context "$CONTEXT" -n litellm get events --sort-by=.lastTimestamp
```

## 6. Verify inference and FinOps before opening access

```bash
kubectl --context "$CONTEXT" -n litellm port-forward svc/litellm-litellm 4000:4000
```

From a second terminal, check that `curl --fail http://127.0.0.1:4000/health/readiness` succeeds. Sign in at `http://127.0.0.1:4000/ui` with the admin key. If you installed with an empty model list, add your first model in the UI before testing inference. Create a disposable team and virtual key scoped to the configured model, with a small test budget and an RPM limit. The request below uses the example model alias `oci-chat`. Load the virtual key into `LITELLM_TEST_KEY` without printing it or putting it in shell history. With shell tracing off, make one real model request:

```bash
printf 'Authorization: Bearer %s\n' "${LITELLM_TEST_KEY:?Load the disposable virtual key first}" |
  curl --fail-with-body --silent --show-error --header @- \
    --header 'Content-Type: application/json' \
    --data '{"model":"oci-chat","messages":[{"role":"user","content":"Say hello in one sentence."}]}' \
    http://127.0.0.1:4000/v1/chat/completions
```

Confirm a response and token usage. After the spend writer flushes, compare the recorded key, team, model, tokens, and cost with the known request and the intended pricing. A successful response does not prove that the configured OCI model has the right pricing. Confirm the spend record survives a pod restart.

Check the proxy logs for successful Redis coordination. This chart's Redis environment fallback can leave counters in memory if the cache cannot be reached, even when the pod becomes ready. Before scaling for real traffic, temporarily run two replicas in the test environment and send a small controlled batch with the same test key directly to both pods. Verify that the combined requests hit the shared rate limit and that both replicas enforce the same budget. Revoke the test key when finished.

## 7. Prepare ongoing access and upgrades

Keep access private until the checks pass. If other clients need access, choose an OKE-compatible private load balancer or ingress controller, and configure client DNS, TLS, and the intended network access. The chart defaults its `ingress.controller` to an AWS ALB routing mode. Verify compatibility with the chosen controller and keep admin access restricted. Test from the intended client network.

Monitor pod readiness and restarts, inference failures and latency, spend logging, database connections and backups, and cache connections, memory, and evictions. Set alerts and assign owners. Before each upgrade, record the current Helm revision, chart commit, image digest, and a tested PostgreSQL recovery point. Check schema compatibility before rolling back. Helm can restore earlier application manifests and images, but it does not undo a database migration. Retain the prior image, preserve PostgreSQL during workload cleanup, and review retained infrastructure charges.

OCI references: [OKE cluster and node choices](https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengclustersnodes.htm), [PostgreSQL connection and TLS](https://docs.oracle.com/en-us/iaas/Content/postgresql/connect-to-db.htm), [OCI Cache](https://docs.oracle.com/en-us/iaas/Content/ocicache/home.htm), [cache users](https://docs.oracle.com/en-us/iaas/Content/ocicache/cache-users.htm), and [Container Registry](https://docs.oracle.com/en-us/iaas/Content/Registry/Concepts/registryoverview.htm).
