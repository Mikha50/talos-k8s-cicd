# End-to-End CI/CD on Talos Linux Kubernetes (Jenkins · Terraform · Ansible · Cilium · Longhorn)

[![Kubernetes](https://img.shields.io/badge/Kubernetes-Talos%20Linux-326CE5?logo=kubernetes&logoColor=white)](https://www.talos.dev/)
[![Terraform](https://img.shields.io/badge/Terraform-1.9.8-623CE4?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Ansible-Automation-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Jenkins](https://img.shields.io/badge/Jenkins-Dynamic%20K8s%20Agents-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Cilium](https://img.shields.io/badge/CNI-Cilium%20L2%20LB-F8C517?logo=cilium&logoColor=black)](https://cilium.io/)
[![Longhorn](https://img.shields.io/badge/Storage-Longhorn%20CSI-5F259F)](https://longhorn.io/)

An automated Infrastructure-as-Code (IaC) and application delivery pipeline running on an immutable **Talos Linux** Kubernetes cluster. The pipeline is orchestrated by **Jenkins** using **ephemeral Kubernetes Pod agents**, combining **Terraform** (with an in-cluster Kubernetes state backend) and **Ansible** to provision persistent storage, L2 load balancing, PostgreSQL, and a Python/Flask web application with automated rollout verification and smoke testing.

---

## Architecture & Pipeline Workflow

```mermaid
flowchart LR
    Git["Git Repository"] --> Jenkins["Jenkins Pipeline<br/>(Dynamic K8s Pod Agent)"]

    subgraph PodAgent["Ephemeral Pod (devops-cicd-runner)"]
        TF["Stage 1: Terraform Container<br/>(hashicorp/terraform:1.9.8)"]
        ANS["Stage 2 & 3: DevOps Container<br/>(alpine/k8s:1.31.2 + ansible-core)"]
    end

    Jenkins --> TF
    TF -->|"K8s Backend State (jenkins ns)"| K8sState["Secret: prod-app-state"]
    TF -->|"Creates Namespace, 5Gi Longhorn PVC & Secret"| NS["Namespace: production-app"]

    TF --> ANS
    ANS -->|"Cilium L2 Pool (192.168.14.216/29)"| Cilium["Cilium LoadBalancer<br/>http://192.168.14.216"]
    ANS -->|"Deploys & Waits Rollout"| App["Flask WebApp (Python 3.11)"]
    ANS -->|"Deploys & Waits Rollout"| DB["PostgreSQL 16 (Longhorn PVC)"]
    App -->|"pg8000 :5432"| DB
    ANS -->|"HTTP /healthz Smoke Test"| Cilium
```

---

## Key Engineering Highlights

- **Dynamic Ephemeral Jenkins Agents:** Every pipeline run spins up a dedicated multi-container Kubernetes Pod (`hashicorp/terraform:1.9.8` + `alpine/k8s:1.31.2`) and tears it down automatically after execution.
- **In-Cluster Terraform State Management:** Uses Terraform's native `kubernetes` backend (`secret_suffix = "prod-app-state"` in the `jenkins` namespace with `in_cluster_config = true`) for durable, zero-external-dependency state locking and storage.
- **Cilium eBPF L2 Load Balancing:** Configures `CiliumLoadBalancerIPPool` (`192.168.14.216/29`) and `CiliumL2AnnouncementPolicy` on control-plane nodes to expose services on a floating LAN IP without MetalLB.
- **Distributed Replicated Storage:** Provisions a `5Gi` `ReadWriteOnce` PersistentVolumeClaim backed by the `longhorn` `StorageClass` for resilient PostgreSQL persistence across node failures.
- **Automated Verification & Smoke Testing:** Waits for both `postgres-deployment` and `webapp-deployment` rollouts, polls the `/healthz` endpoint via the floating LoadBalancer IP until `HTTP 200`, and outputs live cluster status (`pods,pvc,svc`).

---

## Repository Structure

```text
.
├── Jenkinsfile                           # Declarative pipeline with dynamic K8s Pod agent
├── terraform/
│   └── main.tf                           # Namespace, Longhorn PVC, DB Secret, K8s backend state
└── ansible/
    ├── inventory.ini                     # Local connection inventory for in-pod execution
    ├── deploy-app.yml                    # Playbook: PVC check, Cilium L2, DB/App deploy, smoke test
    └── templates/
        ├── cilium-l2.yaml                # CiliumLoadBalancerIPPool & CiliumL2AnnouncementPolicy
        ├── postgres.yaml                 # PostgreSQL 16 Deployment (Longhorn PVC) & ClusterIP Service
        └── webapp.yaml                   # Python 3.11 Flask ConfigMap, Deployment (/healthz), LB Service
```

---

## Pipeline Stages

1. **Stage 1 — Terraform Infrastructure (`terraform` container):**
   - Initializes Terraform with the in-cluster Kubernetes backend and applies `terraform/main.tf`.
   - Provisions the `production-app` namespace, `postgres-data-pvc` (`longhorn`), and `postgres-credentials` Secret.
2. **Stage 2 — Ansible Application Deployment (`devops` container):**
   - Installs `ansible-core` in the ephemeral `alpine/k8s` runner and executes `ansible/deploy-app.yml`.
   - Verifies the Longhorn PVC, applies Cilium L2 announcements, deploys PostgreSQL 16 and the Flask web app, waits for healthy rollouts, and runs a `/healthz` smoke test against `http://192.168.14.216`.
3. **Stage 3 — Cluster Verification & Health Check:**
   - Runs `kubectl get pods,pvc,svc -n production-app -o wide` to confirm Pod placement, PVC binding, and LoadBalancer IP assignment.

---

## Prerequisites

- **Talos Linux** Kubernetes cluster with **Cilium CNI** (L2 announcements enabled) and **Longhorn CSI** installed.
- **Jenkins** deployed in the cluster (`jenkins` namespace) with the Kubernetes plugin and RBAC permissions to spawn agent Pods and manage `production-app` resources.
- Update `KUBERNETES_SERVICE_HOST` in `Jenkinsfile` and the IP pool CIDR in `ansible/templates/cilium-l2.yaml` if running in a different network environment.
