# Task 3 — MySQL Read Replicas, RBAC, NetworkPolicy & Helm

In this task, I extended the Task 2 FastAPI + MySQL stack on a **three-node Minikube cluster** with Calico CNI and NGINX Ingress:

- Split MySQL into **`mysql-write`** (`1` replica, `MYSQL_ROLE=source`) and **`mysql-read`** (`2` replicas, `MYSQL_ROLE=replica`, GTID replication).
- Updated both services to **`task3`** images (`webapp-api:task3` and `webapp-mysql:task3`) and separated read/write addresses in `webapp-config`.
- Created cluster user **`dev-user`** (group `webapp-devs`) via a Kubernetes `CertificateSigningRequest` and scoped RBAC (`Role` + `RoleBinding` in `webapp-stack`, `ClusterRole` + `ClusterRoleBinding` for `PersistentVolume`s).
- Added a Calico-enforced **`NetworkPolicy`** (`mysql-allow-app`) allowing TCP `3306` to MySQL pods only from `webapp-api` and `mysql` pods.
- Packaged the entire stack into the **`webapp-stack`** Helm chart and deployed release **`webapp`** as `dev-user`.

---

## 1. Project Structure

```text
Task-3/
├── README.md                  # Step-by-step documentation and verification results
├── dev-user-csr.yaml          # CertificateSigningRequest for dev-user
├── dev-user.csr / .crt / .key # Client certificate artifacts for dev-user
├── rbac.yaml                  # Role, RoleBinding, ClusterRole, ClusterRoleBinding
├── mysql/                     # Custom MySQL 8.4 source/replica image (task3)
├── webapp/                    # FastAPI guestbook API (task3)
├── k8s/                       # Raw Kubernetes manifests (dry-run validated)
├── webapp-stack/              # Helm chart (Chart.yaml, values.yaml, templates/)
└── images/                    # Screenshots captured during the steps
```

---

## 2. Cluster Preparation & `task3` Images (Steps 1–2)

1. Verified the Minikube cluster (`minikube`, `minikube-m02`, `minikube-m03`) and confirmed Calico (`calico-node`) was running (`3/3`):

   ```bash
   minikube start
   kubectl get pods -n kube-system -l k8s-app=calico-node
   ```

   ![Calico node pods running](images/01-calico-pods-running.png)

2. Cleaned up the Task 2 objects in `webapp-stack`, removed `mysql-pv`, and cleared `/data/webapp-mysql` on `minikube-m02`:

   ```bash
   kubectl config use-context minikube
   kubectl delete -n webapp-stack ingress/webapp-ingress \
     deploy/webapp-api deploy/mysql svc/webapp-api svc/mysql \
     configmap/webapp-config secret/mysql-secret pvc/mysql-pvc
   kubectl delete pv mysql-pv
   minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql
   ```

3. Built and loaded the `task3` images alongside `task2`:

   ```bash
   docker build -t webapp-api:task3 ./webapp
   docker build -t webapp-mysql:task3 ./mysql
   minikube image load webapp-api:task3
   minikube image load webapp-mysql:task3
   minikube image ls
   ```

   ![Task 2 and Task 3 images loaded in Minikube](images/02-minikube-task2-task3-images.png)

---

## 3. User Certificate, RBAC & Kubeconfig (Steps 3–5)

1. Generated `dev-user.key` and `dev-user.csr` (`CN=dev-user`, `O=webapp-devs`), submitted `dev-user-csr.yaml`, approved the CSR as admin, and saved `.status.certificate` to `dev-user.crt`:

   ```bash
   kubectl get csr
   ```

   ![dev-user CSR Approved and Issued](images/03-dev-user-csr-approved.png)

2. Applied `rbac.yaml` (`Role/webapp-developer` + `RoleBinding/webapp-developer-binding` in `webapp-stack`, `ClusterRole/pv-manager` + `ClusterRoleBinding/pv-manager-binding` for `persistentvolumes`) and checked permissions:

   ```bash
   kubectl auth can-i create deployments -n webapp-stack --as dev-user   # yes
   kubectl auth can-i create persistentvolumes --as dev-user              # yes
   kubectl auth can-i get nodes --as dev-user                             # no
   ```

   ![RBAC permission checks for dev-user](images/04-dev-user-rbac-can-i.png)

3. Configured cluster `k8s-lab`, credentials `dev-user` (with `--embed-certs=true`), and context `dev-user@k8s-lab` (default namespace `webapp-stack`), then switched to it:

   ```bash
   kubectl auth whoami
   kubectl config get-contexts
   ```

   ![kubectl auth whoami output](images/05-dev-user-auth-whoami.png)

   ![kubectl contexts showing dev-user@k8s-lab](images/06-kubectl-contexts-dev-user.png)

---

## 4. Kubernetes Manifests (Steps 6–11)

Updated and created the manifests in [`k8s/`](k8s/) without applying them directly (so Helm owns the release):

- [`k8s/mysql-secret.yaml`](k8s/mysql-secret.yaml): Added `replication-password: repl123`.
- [`k8s/configmap.yaml`](k8s/configmap.yaml): Replaced `MYSQL_HOST` with `MYSQL_WRITE_HOST: "mysql-write"` and `MYSQL_READ_HOST: "mysql-read"`.
- [`k8s/mysql-pv.yaml`](k8s/mysql-pv.yaml) & [`k8s/mysql-pvc.yaml`](k8s/mysql-pvc.yaml): `2Gi` `hostPath` (`/data/webapp-mysql`) pinned to `minikube-m02`.
- [`k8s/mysql-write-deployment.yaml`](k8s/mysql-write-deployment.yaml) & [`k8s/mysql-write-service.yaml`](k8s/mysql-write-service.yaml): `1` replica (`strategy: Recreate`), labels `app: mysql, role: write`, `MYSQL_ROLE=source`, `subPath: write`.
- [`k8s/mysql-read-deployment.yaml`](k8s/mysql-read-deployment.yaml) & [`k8s/mysql-read-service.yaml`](k8s/mysql-read-service.yaml): `2` replicas, labels `app: mysql, role: read`, `MYSQL_ROLE=replica`, `MYSQL_SOURCE_HOST=mysql-write`, Downward API `POD_NAME` and `POD_IP`, `subPathExpr: read/$(POD_NAME)`.
- [`k8s/webapp-deployment.yaml`](k8s/webapp-deployment.yaml), [`k8s/webapp-service.yaml`](k8s/webapp-service.yaml), [`k8s/webapp-ingress.yaml`](k8s/webapp-ingress.yaml): Updated image to `webapp-api:task3`.
- [`k8s/mysql-networkpolicy.yaml`](k8s/mysql-networkpolicy.yaml): `NetworkPolicy/mysql-allow-app` selecting `app: mysql`, allowing TCP `3306` ingress only from `app: webapp-api` and `app: mysql` pods.

Validated all 12 manifests as `dev-user`:

```bash
for f in mysql-secret.yaml configmap.yaml mysql-pv.yaml mysql-pvc.yaml \
  mysql-write-deployment.yaml mysql-write-service.yaml \
  mysql-read-deployment.yaml mysql-read-service.yaml \
  webapp-deployment.yaml webapp-service.yaml webapp-ingress.yaml \
  mysql-networkpolicy.yaml; do
  kubectl apply --dry-run=server -f "k8s/$f"
done
```

![Server dry-run validation of all 12 Kubernetes manifests](images/07-manifests-dry-run-validation.png)

---

## 5. Helm Chart Packaging & Deployment (Steps 12–13)

1. Created the [`webapp-stack/`](webapp-stack/) Helm chart, parameterized [`webapp-stack/values.yaml`](webapp-stack/values.yaml) (replica counts, image repositories/tags, auth/config values, PV/PVC sizes, ingress class), and populated [`webapp-stack/templates/`](webapp-stack/templates/) without a `Namespace` template.
2. Linted and rendered the chart:

   ```bash
   helm lint webapp-stack
   helm template webapp webapp-stack -n webapp-stack
   ```

3. Installed the chart as `dev-user` (`dev-user@k8s-lab`):

   ```bash
   helm install webapp ./webapp-stack -n webapp-stack
   kubectl rollout status deploy/mysql-write -n webapp-stack --timeout=180s
   kubectl rollout status deploy/mysql-read -n webapp-stack --timeout=240s
   kubectl rollout status deploy/webapp-api -n webapp-stack --timeout=180s
   helm list -n webapp-stack
   helm status webapp -n webapp-stack
   ```

   ![Helm lint, chart installation, and running pods](images/08-helm-lint-and-install.png)

4. Exposed the Ingress via port-forwarding (using the admin `minikube` context):

   ```bash
   kubectl --context minikube port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
   ```

---

## 6. Verification Results

All 15 checks passed:

| # | Check | Command / Action | Observed Result |
| --- | --- | --- | --- |
| 1 | Identity | `kubectl auth whoami` | `Username: dev-user`, `Groups: [webapp-devs system:authenticated]` |
| 2 | Rights inside | `kubectl auth can-i create ingresses -n webapp-stack` & `create persistentvolumes` | `yes`, `yes` |
| 3 | No rights outside | `kubectl get nodes` | `Error from server (Forbidden): nodes is forbidden...` |
| 4 | Helm release | `helm list -n webapp-stack` | `webapp` (`webapp-stack-0.1.0`, `task3`) — `deployed` |
| 5 | Objects | `kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy -n webapp-stack` | 3 Deployments, 3 Services, `mysql-pvc` (`Bound`), `mysql-secret`, `webapp-config`, `webapp-ingress`, `mysql-allow-app` |
| 6 | Replicas & images | `kubectl get deploy -n webapp-stack -o wide` | `webapp-api 2/2` (`webapp-api:task3`), `mysql-write 1/1` (`webapp-mysql:task3`), `mysql-read 2/2` (`webapp-mysql:task3`) |
| 7 | Data folders (admin) | `minikube ssh -n minikube-m02 -- ls -la /data/webapp-mysql /data/webapp-mysql/read` | `write` and `read` folders; two per-Pod folders under `read/` (`mysql-read-587bc6947b-h7k7c`, `mysql-read-587bc6947b-zz6vr`) |
| 8 | Replication | `SHOW REPLICA STATUS\G` on `deploy/mysql-read` | `Source_Host: mysql-write`, `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes` |
| 9 | Read-only replica | `CREATE DATABASE test` on `deploy/mysql-read` | `ERROR 1290 (HY000): The MySQL server is running with the --super-read-only option` |
| 10 | App config | `kubectl exec -n webapp-stack deploy/webapp-api -- env` | `MYSQL_WRITE_HOST=mysql-write`, `MYSQL_READ_HOST=mysql-read`, `APP_VERSION=task3`, no `MYSQL_HOST` |
| 11 | App info | `curl http://localhost:8080/api/info` | `"version":"task3"`, `write_db` (`read_only: 0`), `read_db` (`read_only: 1`) |
| 12 | Write & read | `POST /api/messages` then `GET /api/messages` | `written_to: "mysql-write-dbdbd9f8-phfc2"`, retrieved `author: "student", content: "hello"` with `served_by: "mysql-read-587bc6947b-h7k7c"` |
| 13 | App reaches MySQL | `python -c "import socket; socket.create_connection(('mysql-write', 3306), 3); print('connected')"` | `connected` |
| 14 | Others blocked | `kubectl run nettest ... --image=busybox:1.36 -- nc -zv -w 3 mysql-write 3306` | `nc: mysql-write (10.108.155.34:3306): Connection timed out` |
| 15 | Helm upgrade & rollback | `helm upgrade ... --set app.replicaCount=3` then `helm rollback webapp 1 -n webapp-stack` | `webapp-api` scaled to `3/3`, rolled back to `2/2`, status `deployed` |

### Verification Screenshots

- **RBAC, Helm Release & Deployed Objects (Checks 2–6):**

  ![RBAC checks, Helm release, and Kubernetes objects](images/09-verify-rbac-and-cluster-objects.png)

- **Storage Folders, GTID Replication & Read-Only Enforcement (Checks 7–9):**

  ![HostPath folders, MySQL replica status, and super_read_only check](images/10-verify-storage-and-replication.png)

- **App Config & Read/Write API Routing (Checks 10–12):**

  ![WebApp environment config, /api/info, POST and GET /api/messages](images/11-verify-app-config-and-api.png)

- **NetworkPolicy Enforcement (Checks 13–14):**

  ![NetworkPolicy allowing webapp-api and blocking unauthorized pods](images/12-verify-networkpolicy.png)

- **Helm Upgrade & Rollback (Check 15):**

  ![Helm upgrade to 3 replicas and rollback to revision 1](images/13-verify-helm-upgrade-and-rollback.png)
