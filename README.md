# CartForge GitOps

Kubernetes configuration for [CartForge](https://github.com/RedaQal/cartforge-app): a Helm chart, per-environment values and a script that bootstraps a local Minikube cluster.

The application code and CI pipeline live in `cartforge-app`. This repo describes **what runs in the cluster**, and the deployed version of each service is a value stored here in Git.

## Architecture

```
Minikube cluster "shop"
 ├─ namespace shop-dev
 ├─ namespace shop-staging
 └─ namespace shop-prod
      each one runs the same chart with different values:
      ├─ frontend   (Deployment + Service)  ◄── Ingress (<env>.shop.local)
      ├─ catalog    (Deployment + Service, internal only)
      └─ postgres   (StatefulSet + PersistentVolumeClaim)
```

Images come from the local registry started by the CI stack in `cartforge-app` (`ci/docker-compose.yml`). Inside the cluster it is reachable as `registry:5000`; Jenkins builds and deploys with a Docker-in-Docker sidecar and a namespace-scoped Kubernetes ServiceAccount.

## Repository layout

```
cartforge-gitops/
├── charts/cartforge/
│   ├── Chart.yaml
│   ├── values.yaml          # defaults
│   ├── values-dev.yaml      # dev overrides (image tags, host)
│   ├── values-staging.yaml  # staging overrides
│   ├── values-prod.yaml     # production overrides
│   └── templates/           # postgres, catalog, frontend, ingress
├── scripts/
│   ├── minikube-up.sh       # creates the cluster, addons and namespaces
│   ├── bootstrap-cicd.sh    # namespaces, DB secrets, Jenkins RBAC + kubeconfig
│   ├── deploy.sh            # helm upgrade + smoke tests + git commit (used by Jenkins)
│   └── helm.sh              # runs Helm in a container (see "Helm on locked-down Windows")
└── README.md
```

## Prerequisites

- Docker Desktop, running
- `kubectl` and `minikube`
- Helm 3, or the Docker-based wrapper described below
- The `cartforge-app` repository cloned next to this one, with `ci/.env` configured (Jenkins admin password, GitHub user and tokens)

The order matters: Minikube creates the Docker network `shop`, and the CI Compose stack attaches Jenkins and the registry to that external network. Start Minikube first, then the CI stack.

Check the available image tags:

```bash
curl localhost:5000/v2/catalog-service/tags/list
curl localhost:5000/v2/frontend/tags/list
```

## 1. Create the cluster

```bash
bash scripts/minikube-up.sh
```

This creates a Minikube profile named `shop`, enables the `ingress` and `metrics-server` addons, declares `registry:5000` as an insecure (plain HTTP) registry, and creates the three namespaces. It also has an idempotent fallback connect of the registry container to the `shop` network; normally `ci/docker-compose.yml` owns that attachment.

Smaller machine? Reduce the resources:

```bash
CPUS=2 MEMORY=4g bash scripts/minikube-up.sh
```

Verify the cluster can pull from the registry:

```bash
minikube ssh -p shop -- docker pull registry:5000/catalog-service:<TAG>
```

## 2. Start the CI stack and bootstrap Jenkins access

From `cartforge-app`, start the CI stack (Jenkins with its DinD sidecar + registry). Compose attaches Jenkins and the registry to the `shop` network:

```bash
cd ~/projects/cartforge-app/ci
cp .env.example .env        # first time only: fill in passwords and tokens
docker compose up -d --build
```

Then from the root of `cartforge-gitops`, create the namespaces, database secrets, Jenkins ServiceAccount/RBAC and the kubeconfig file used by Jenkins:

```bash
bash scripts/bootstrap-cicd.sh
```

The script ends with `kubectl -n shop-dev get pods` executed from inside the Jenkins container, which verifies both the kubeconfig and the network. It is idempotent and treats `ci/secrets/kubeconfig` as a secret (never commit it).

## 3. Create the database secret (manual deploy only)

If you used `scripts/bootstrap-cicd.sh` above, the `cartforge-db` Secret already exists in all three namespaces — skip this step. For a manual setup, the password is never stored in Git:

```bash
kubectl -n shop-dev create secret generic cartforge-db \
  --from-literal=POSTGRES_USER=catalog \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 16)"
```

## 4. Choose the version to deploy (manual deploy only)

When Jenkins is running, `scripts/deploy.sh` updates the image tags itself. For a manual deploy, edit `charts/cartforge/values-dev.yaml` and set the image tags to a SHA that exists in the registry:

```yaml
catalog:
  image:
    tag: "<GIT_SHA>"
frontend:
  image:
    tag: "<GIT_SHA>"
```

## 5. Deploy manually

```bash
helm lint charts/cartforge -f charts/cartforge/values-dev.yaml

helm upgrade --install cartforge charts/cartforge \
  -n shop-dev -f charts/cartforge/values-dev.yaml --wait --timeout 5m

kubectl -n shop-dev get pods
```

Expected: `cartforge-postgres-0`, `cartforge-catalog-*` and `cartforge-frontend-*` all `Running` and `1/1`.

## 6. Access the application

Quick check with a port-forward:

```bash
kubectl -n shop-dev port-forward svc/cartforge-frontend 3001:3000
# open http://localhost:3001
```

Through the Ingress:

1. Add the hostnames to the Windows hosts file (Administrator PowerShell):
   ```powershell
   Add-Content -Path "$env:SystemRoot\System32\drivers\etc\hosts" -Value "127.0.0.1 dev.shop.local`n127.0.0.1 staging.shop.local`n127.0.0.1 shop.local"
   ```
2. Keep a tunnel open in a separate terminal (the Docker driver needs it):
   ```bash
   minikube tunnel -p shop
   ```
3. Open http://dev.shop.local, http://staging.shop.local or http://shop.local

## Automated delivery with Jenkins (Phase 5)

Once the CI stack and `bootstrap-cicd.sh` are in place, deployments are normally triggered by git, not by hand:

| Event | Result |
|---|---|
| Pull request / feature branch | Build and test only; nothing is pushed or deployed |
| Merge to `main` | Jenkins builds and pushes both images tagged with the 7-character commit SHA, deploys `shop-dev`, smoke-tests it, then commits `deploy(dev): <sha>` to `cartforge-gitops` |
| Tag `vX.Y.Z` on a commit already built on `main` | Jenkins verifies the SHA's images exist in the registry (no rebuild), deploys `shop-staging`, waits for manual approval in Jenkins (up to 30 minutes), then deploys `shop-prod` and commits `deploy(staging): <sha>` / `deploy(prod): <sha>` |

How `scripts/deploy.sh <env> <namespace> <sha>` works: it rewrites the `tag:` lines in `charts/cartforge/values-<env>.yaml`, runs `helm upgrade --install --wait --timeout 5m`, smoke-tests the frontend (`/api/health`) and catalog (`/actuator/health`) endpoints from inside the frontend pod, and only if everything succeeds commits and pushes the values change with a `deploy(<env>): <sha>` message. Jenkins authenticates to the cluster with the `cicd/jenkins` ServiceAccount, which can only manage objects in `shop-dev`, `shop-staging` and `shop-prod`.

Create a release from `cartforge-app`:

```bash
git switch main && git pull
git tag -a v0.1.0 -m "CartForge v0.1.0"
git push origin v0.1.0
```

The multibranch job scans every 5 minutes (or trigger **Scan Multibranch Pipeline Now** in Jenkins). It creates a `v0.1.0` job, deploys staging, pauses at **Approve production**, and deploys prod after approval. The deployed versions are always visible in Git:

```bash
git pull
git log --oneline -5
```

## Everyday commands

```bash
# What is deployed
helm list -A
helm history cartforge -n shop-dev

# Roll out another version
helm upgrade cartforge charts/cartforge -n shop-dev \
  -f charts/cartforge/values-dev.yaml --set catalog.image.tag=<OTHER_SHA> --wait

# Roll back
helm rollback cartforge 1 -n shop-dev

# Scale
helm upgrade cartforge charts/cartforge -n shop-dev \
  -f charts/cartforge/values-dev.yaml --set catalog.replicas=2 --wait

# Debug
kubectl -n shop-dev describe pod <pod>
kubectl -n shop-dev logs deploy/cartforge-catalog

# Show the YAML Helm generates
helm template cartforge charts/cartforge -f charts/cartforge/values-dev.yaml
```

Stop the cluster to free memory, and start it again later:

```bash
minikube stop -p shop
minikube start -p shop
```

## Design notes

- **Only the frontend is exposed.** The catalog API is reachable inside the cluster only.
- **No secrets in Git.** The chart references a Kubernetes Secret by name.
- **Probes reuse the application's health endpoints:** `/actuator/health/liveness` and `/readiness` for the backend, `/api/health` for the frontend. A startup probe gives Spring time to boot.
- **Hardened pods:** non-root with numeric UIDs, no privilege escalation, all Linux capabilities dropped.
- **Resource requests and limits** are set on every container. There is deliberately no CPU limit, to avoid throttling JVM startup.
- **PostgreSQL runs as a StatefulSet** with a PersistentVolumeClaim, so data survives pod restarts.
- **Image tags are git SHAs**, never `latest`, so every deployment traces back to a commit.
- **Git records the last successful deployment.** `deploy.sh` commits only after Helm and the smoke tests succeed; a failed deployment leaves the old tag in Git.
- **CI runs in Docker-in-Docker.** Jenkins talks to a private `docker:dind` sidecar, not the host Docker daemon (see ADR 0005 in `cartforge-app`).

## Helm on locked-down Windows

On some Windows machines, an Application Control policy (for example Smart App Control) blocks unsigned executables such as `helm.exe`. In that case, `scripts/helm.sh` runs Helm in a Linux container (`alpine/helm`) connected to the cluster's Docker network.

Set up a shortcut once:

```bash
echo ".kubeconfig.tmp" >> .gitignore
echo "alias helm='bash ~/projects/cartforge-gitops/scripts/helm.sh'" >> ~/.bashrc
source ~/.bashrc
```

Then use `helm` as normal, always from the root of this repository, since the current folder is mounted into the container. `helm lint` and `helm template` work without a running cluster. Deploying requires the cluster to be up.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `ImagePullBackOff` | The node cannot reach the registry. Re-run the `docker pull` check above. Compose attaches the registry to the `shop` network; if the registry container was recreated by hand, run `docker compose up -d` in `cartforge-app/ci` or fallback: `docker network connect --alias registry shop cartforge-ci-registry-1`. |
| `CrashLoopBackOff` on catalog | Read `kubectl logs`. Usually a wrong Secret or the database not ready yet (catalog may restart once while Postgres initializes). |
| Password authentication failed | The Secret was recreated but the existing PersistentVolumeClaim keeps the old password. Delete it: `kubectl -n shop-dev delete pvc data-cartforge-postgres-0` and the Postgres pod. |
| Pod `Pending` | Not enough CPU or memory in the cluster. `kubectl describe pod` shows why. Recreate the cluster with more resources. |
| `*.shop.local` does not load | Tunnel not running, hosts entry missing, or ingress not ready: `kubectl get pods -n ingress-nginx`. |
| `catalog.image.tag is required` | The tag is empty in the values file. |
| Jenkins build fails at `Check image exists` | The tag points to a commit that was never built and pushed on `main`. Tag a commit whose `main` build is green and whose SHA is in the registry. |
| `helm.exe` is blocked or `Permission denied` | See "Helm on locked-down Windows". |

## Roadmap

- [x] Helm chart and Minikube bootstrap
- [x] Environment promotion: dev, staging, prod
- [x] Jenkins updates image tags and deploys
- [ ] Monitoring with Prometheus and Grafana
- [ ] Autoscaling (HPA) and NetworkPolicies