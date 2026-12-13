# Nutanix Certified Professional - Cloud Native 7 (NCP-CN 7) 

![Nutanix Certified Professional - Cloud Native 7](https://img.shields.io/badge/Nutanix-NCP--CN%207-6B5CE7?style=for-the-badge&logo=nutanix&logoColor=white)
![Status](https://img.shields.io/badge/Status-Certified-success?style=for-the-badge)
![Valid Until](https://img.shields.io/badge/Valid-Dec%202026%20--%20Dec%202029-blue?style=for-the-badge)

> **A comprehensive study guide, architecture reference, and Day-2 operations handbook for passing the Nutanix Certified Professional - Cloud Native (NCP-CN 7) certification.**

---

## 🏆 Credential Verification

* **Candidate:** Shivang Bhardwaj
* **Certification:** Nutanix Certified Professional - Cloud Native 7 (NCP-CN 7)
* **Issuing Organization:** Nutanix
* **Issue Date:** December 10, 2026
* **Expiration Date:** December 09, 2029
* **Credly Verification:** [Verify Credential on Credly](https://www.credly.com/go/Zwa7YZS1)

---

## 📋 Table of Contents

1. [Exam Overview & Structure](#-exam-overview--structure)
2. [Recommended Prerequisites & Training](#-recommended-prerequisites--training)
3. [Detailed Study Guide by Exam Domain](#-detailed-study-guide-by-exam-domain)
   - [Section 1: Prepare the Environment for an NKP Deployment](#section-1-prepare-the-environment-for-an-nkp-deployment)
   - [Section 2: Manage Building an NKP Cluster](#section-2-manage-building-an-nkp-cluster)
   - [Section 3: Perform Day 2 NKP Operations](#section-3-perform-day-2-nkp-operations)
   - [Section 4: Conduct NKP Fleet Management](#section-4-conduct-nkp-fleet-management)
4. [Essential `nkp` & `kubectl` CLI Cheat Sheet](#-essential-nkp--kubectl-cli-cheat-sheet)
5. [Key Architecture & Ecosystem Components](#-key-architecture--ecosystem-components)
6. [Exam Strategy & Preparation Tips](#-exam-strategy--preparation-tips)

---

## 🎯 Exam Overview & Structure

The **NCP-CN 7** certification validates your ability to deploy, configure, optimize, troubleshoot, and perform administrative tasks on **Nutanix Kubernetes Platform (NKP)** across hybrid and multicloud environments.

| Attribute | Details |
| :--- | :--- |
| **Exam Name** | Nutanix Certified Professional - Cloud Native (NCP-CN 7) |
| **Number of Questions** | 75 Multiple-Choice & Multiple-Response Questions |
| **Duration** | 120 Minutes |
| **Passing Score** | 3000 (on a scaled range of 1000–6000) |
| **Primary Product Focus** | Nutanix Kubernetes Platform (NKP), Kommander, Cluster API (CAPI) |
| **Validity Period** | 3 Years |

---

## 📚 Recommended Prerequisites & Training

Before diving into NKP specifics, ensure you have a solid grasp of foundational technologies:
* **Official Training Course:** *Nutanix Kubernetes Platform Administration (NKPA)*
* **Core Kubernetes:** Pods, Deployments, StatefulSets, Services, Ingress, ConfigMaps, Secrets, RBAC, NetworkPolicies, and StorageClasses (CKA-level knowledge is highly beneficial).
* **Nutanix Infrastructure:** Basic familiarity with Nutanix Cloud Infrastructure (NCI), AHV virtualization, Prism Central, and Nutanix CSI (Volumes & Files).
* **GitOps & Cloud Native Tooling:** Basic understanding of Flux CD, Helm, Prometheus/Grafana, Velero, and Cluster API (CAPI).

---

## 📖 Detailed Study Guide by Exam Domain

The NCP-CN 7 exam blueprint is divided into **4 core sections** covering 20 distinct objectives.

---

### Section 1: Prepare the Environment for an NKP Deployment

Focuses on Day-0 readiness, infrastructure prerequisites, air-gapped preparation, and image building.

#### 1.1 Seed a Private Registry (Air-Gapped & Enterprise Deployments)
* Understand why private registries (e.g., Harbor, Quay, Artifactory) are required for air-gapped or restricted enterprise networks.
* Know how to download NKP air-gapped bundles (OS packages, container image bundles, Kommander charts).
* Use `nkp push bundle` to load NKP core images and Kommander application images into a private container registry.
* Configure TLS certificates (`--registry-ca`) and authentication credentials (`--registry-username`, `--registry-password`) for private registries.

#### 1.2 Create a Bootstrap Cluster
* Understand the role of the **Bootstrap Cluster** (built using **KinD** — Kubernetes in Docker) during initial provisioning.
* Know how Cluster API (CAPI) controllers run temporarily on the bootstrap cluster to provision the target Management Cluster before pivoting (`nkp move capi-resources`) CAPI ownership onto the newly created Management Cluster.
* Commands: `nkp create bootstrap` and `nkp delete bootstrap`.

#### 1.3 Determine License Tiers for Clusters
* Differentiate between NKP licensing editions:
  * **NKP Starter:** Basic Kubernetes cluster deployment and lifecycle management.
  * **NKP Pro:** Adds Kommander centralized multi-cluster management, observability, logging, GitOps, and enterprise platform services.
  * **NKP Ultimate:** Full fleet management across hybrid/multicloud (AWS, Azure, GCP, on-prem), advanced governance, FinOps/cost monitoring, and enterprise-wide multi-tenancy.
* Know how licenses are applied via secret/CRD or UI in Kommander.

#### 1.4 Prepare a Bastion Host
* Identify OS, CPU, RAM, disk space, and Docker/Podman runtime requirements for the bastion/jump host.
* Ensure required CLI binaries (`nkp`, `kubectl`, `helm`, `docker`) are installed and properly version-matched.
* Verify network firewall ports (API server `6443`, SSH `22`, registry `443`, CSI endpoints, NTP, DNS).

#### 1.5 Build Machine Images or Prepare Nodes
* Understand **NKP Image Builder** (`nkp create image`) powered by HashiCorp Packer and Goss for building CIS-hardened, Kubernetes-ready OS images (RHEL, Rocky Linux, Ubuntu, Flatcar).
* Know how to inject custom CA certificates, proxy settings, kernel modules (`overlay`, `br_netfilter`), and FIPS compliance flags during image creation.
* Understand pre-provisioned infrastructure requirements when using existing bare-metal or pre-built VMs (SSH keys, passwordless sudo, containerd setup).

#### 1.6 Gather Information for Building a Cluster on a Target Provider
* **Nutanix (AHV):** Prism Central endpoint, credentials, Nutanix Cluster UUID, Subnet name/UUID, Storage Container (for Nutanix CSI), and Control Plane Endpoint VIP (Kube-VIP).
* **AWS / Azure / GCP:** IAM roles/service principals, VPC/VNet IDs, subnet topologies (public vs. private), security groups, and load balancer configurations.

---

### Section 2: Manage Building an NKP Cluster

Focuses on deploying Management and Workload clusters, customizing CAPI manifests, and configuring Kommander.

#### 2.1 Customize and Deploy Clusters
* Understand the difference between:
  * **Management Cluster:** Hosts CAPI controllers and Kommander; manages the lifecycle of all attached/workload clusters.
  * **Workload Cluster:** Runs actual business/tenant applications; managed by the Management Cluster.
* Use `--dry-run -o yaml` with `nkp create cluster` to generate declarative Cluster API manifests for customization before applying.
* Customize node pools (Control Plane vs. Worker pools), instance types/vCPU/RAM, Kubernetes versions, Pod/Service CIDRs, and CNI plugins (Cilium / Calico).
* Configure Nutanix CSI driver defaults (ReadWriteOnce via Nutanix Volumes, ReadWriteMany via Nutanix Files).

#### 2.2 Customize and Deploy Kommander and Apply Appropriate Licenses
* Understand **Kommander** as the centralized management plane for NKP.
* Customize Kommander installation using a configuration file (`kommander.yaml`) to enable/disable platform applications (e.g., Grafana, Loki, Velero, Traefik, Cert-Manager) and adjust resource requests/limits for minimal vs. production footprints.
* Deploy Kommander via `nkp install kommander --installer-config kommander.yaml`.
* Access the Kommander dashboard (`nkp get dashboard`) and apply the NKP license key.

---

### Section 3: Perform Day 2 NKP Operations

Focuses on security, observability, data protection, scaling, and upgrades.

#### 3.1 Configure Authentication and Authorization
* Integrate external Identity Providers (IdPs) using **Dex** (OIDC, LDAP, SAML, GitHub).
* Map IdP groups to NKP **Roles** and **ClusterRoles** using `RoleBindings` and `ClusterRoleBindings`.
* Understand NKP's multi-layered RBAC model across Management Clusters, Workspaces, and Projects.
* Generate and manage kubeconfig files (`nkp get kubeconfig`) and short-lived OIDC tokens.

#### 3.2 Configure Logging
* Understand the NKP logging stack architecture: **Fluent Bit** (log collection) $\rightarrow$ **Grafana Loki** (log aggregation/storage) $\rightarrow$ **Grafana** (visualization/querying via LogQL).
* Enable, scale, and configure retention policies for Loki (object storage backends like Nutanix Objects / S3).
* Restrict logging collection to specific namespaces or exclude noisy system namespaces to optimize storage and CPU overhead.

#### 3.3 Configure Cluster Backup and Recovery
* Understand NKP backup and disaster recovery powered by **Velero**.
* Configure Backup Storage Locations (BSLs) using S3-compatible object storage (e.g., Nutanix Objects, AWS S3) and Volume Snapshot Locations (VSLs) using CSI snapshots.
* Create on-demand and scheduled backups (`velero backup create`, `velero schedule create`) filtered by namespaces or label selectors.
* Perform full cluster or namespace-level restores (`velero restore create`) and validate PV/PVC data recovery.

#### 3.4 Conduct Performance and Health Monitoring
* Understand the NKP monitoring stack: **Prometheus**, **Alertmanager**, **Node Exporter**, **kube-state-metrics**, and **Grafana**.
* Configure custom **Alertmanager** receivers (Slack, PagerDuty, Email, Webhooks) and Prometheus alert rules (`PrometheusRule` CRDs).
* Utilize **Kubecost / OpenCost** integration within Grafana for cluster resource allocation and FinOps cost visibility across namespaces and workspaces.
* Troubleshoot unhealthy nodes, control plane pods, and CAPI machine states (`kubectl get machines,kubeadmcontrolplane,clusters`).

#### 3.5 Configure Cluster Autoscaling
* Differentiate between workload scaling and infrastructure scaling:
  * **Horizontal Pod Autoscaler (HPA):** Scales pod replicas based on CPU/memory/custom metrics.
  * **Cluster Autoscaler:** Automatically scales worker node pools (`MachineDeployment` replicas) up or down based on pending pods and node utilization.
* Configure minimum and maximum node pool boundaries (`--worker-replicas`, min/max annotations on `MachineDeployment`).

#### 3.6 Conduct Lifecycle Management Functions
* Perform non-disruptive, rolling Kubernetes version upgrades on Control Plane and Worker node pools (`nkp upgrade cluster`).
* Upgrade Kommander and platform applications (`nkp upgrade kommander`).
* Understand node cordon, drain, and rolling replacement workflows triggered by CAPI during OS image or Kubernetes upgrades.
* Scale node pools manually (`nkp scale nodepool`) and rotate expiring cluster certificates.

---

### Section 4: Conduct NKP Fleet Management

Focuses on multi-cluster governance, multi-tenancy, and GitOps-driven application delivery.

#### 4.1 Configure Workspaces
* Understand **Workspaces** as the primary administrative and multi-tenancy boundary in Kommander.
* Know how a Workspace groups one or more Kubernetes clusters together to share RBAC policies, platform applications, and GitOps repositories.

#### 4.2 Deploy Workload Clusters to a Workspace
* Provision new NKP workload clusters directly into a target Workspace via the Kommander UI or `nkp create cluster` CLI targeting the workspace namespace.
* Ensure infrastructure provider credentials (`Secret` / `NutanixCluster` templates) are scoped to the workspace.

#### 4.3 Attach Clusters to a Workspace
* Understand how to **attach** existing external/conformant Kubernetes clusters (e.g., **Amazon EKS**, **Azure AKS**, **Google GKE**, OpenShift, or standalone clusters) to an NKP Workspace for unified visibility, RBAC, and GitOps management without migrating workloads.
* Know how the Kommander agent is deployed onto the attached cluster via `nkp attach cluster`.

#### 4.4 Detach or Delete Clusters from a Workspace
* Know the critical distinction between:
  * **Detaching a cluster:** Removes Kommander management agents and unregisters the cluster from NKP, leaving the underlying cluster and its workloads intact and running.
  * **Deleting a cluster:** Destroys the underlying CAPI-provisioned infrastructure (VMs, load balancers, volumes) completely.

#### 4.5 Configure Projects
* Understand **Projects** as sub-workspace boundaries that span across specific clusters within a Workspace.
* Configure **Resource Quotas** (CPU, memory, storage limits), **LimitRanges**, and **NetworkPolicies** at the Project level to enforce strict tenant isolation across multiple clusters simultaneously.

#### 4.6 Configure Platform Applications
* Understand how NKP uses **Flux CD** (GitOps) to deploy and manage **Platform Applications** (e.g., Cert-Manager, ExternalDNS, Harbor, Istio, Kube-Prometheus-Stack, Velero) across Workspaces and Projects.
* Customize application configurations via ConfigMaps (`overrides`) in Kommander so custom settings persist across upgrades.
* Add custom Helm repositories and Git repositories as Flux sources to deploy organizational workloads across the fleet.

---

## 💻 Essential `nkp` & `kubectl` CLI Cheat Sheet

```bash
# 1. Air-gapped Registry Seeding
nkp push bundle --bundle ./nkp-airgap-bundle.tar.gz \
  --to-registry=registry.example.com/nkp \
  --to-registry-username=admin \
  --to-registry-password=<password>

# 2. Build Nutanix AHV Machine Image
nkp create image nutanix rocky-9.4 \
  --endpoint https://prism-central.example.com:9440 \
  --cluster "Nutanix-Cluster-01" \
  --subnet "VLAN-100" \
  --source-image "Rocky-9-GenericCloud.x86_64.qcow2"

# 3. Create Bootstrap Cluster & Provision Nutanix Management Cluster
nkp create bootstrap
nkp create cluster nutanix \
  --cluster-name nkp-mgmt-01 \
  --endpoint https://prism-central.example.com:9440 \
  --control-plane-endpoint-ip 10.10.10.50 \
  --csi-storage-container "SelfServiceContainer" \
  --worker-replicas 3 \
  --self-managed

# 4. Install Kommander on Management Cluster
nkp install kommander --installer-config kommander.yaml --kubeconfig nkp-mgmt-01.conf

# 5. Retrieve Dashboard URL & Credentials
nkp get dashboard --kubeconfig nkp-mgmt-01.conf

# 6. Upgrade Workload Cluster Kubernetes Version
nkp upgrade cluster nutanix \
  --cluster-name nkp-workload-01 \
  --kubernetes-version v1.31.x \
  --vm-image nkp-rocky-9.4-v1.31.x

# 7. Attach External Cluster (e.g., EKS/AKS) to Workspace
nkp attach cluster \
  --attached-cluster-name eks-prod-01 \
  --attached-kubeconfig ~/.kube/eks-config \
  --workspace production-workspace

# 8. Inspect Cluster API (CAPI) Health & Provisioning Status
kubectl get clusters,machines,kubeadmcontrolplane,machinedeployments -A
```

---

## 🧩 Key Architecture & Ecosystem Components

| Component | Purpose in NKP |
| :--- | :--- |
| **Cluster API (CAPI)** | Declarative lifecycle management of Kubernetes clusters using Kubernetes-style APIs. |
| **Kommander** | Multi-cluster management plane providing UI, RBAC, Fleet Management, and Platform Apps. |
| **Flux CD** | Continuous GitOps engine reconciling platform applications and tenant deployments across clusters. |
| **Dex** | Federated OpenID Connect (OIDC) identity provider bridging enterprise LDAP/AD/SAML to Kubernetes RBAC. |
| **Cilium / Calico** | Container Network Interface (CNI) providing pod networking, eBPF routing, and NetworkPolicy enforcement. |
| **Kube-VIP** | Provides virtual IP (VIP) and load-balancing services for on-premises control planes and services. |
| **Nutanix CSI** | Connects Kubernetes PersistentVolumes to Nutanix Volumes (Block - RWO) and Nutanix Files (File - RWX). |
| **Velero** | Handles cluster backup, disaster recovery, scheduled snapshots, and workload migration. |
| **Prometheus & Grafana** | Metrics scraping, alerting (Alertmanager), cost visibility, and visual dashboards. |
| **Fluent Bit & Loki** | Lightweight log shipping and scalable multi-tenant log aggregation. |

---

## 💡 Exam Strategy & Preparation Tips

1. **Master the CAPI Workflow:** Know the exact sequence of provisioning: *Bastion Host $\rightarrow$ Bootstrap Cluster (KinD) $\rightarrow$ Target Management Cluster $\rightarrow$ Pivot CAPI Resources (`--self-managed`) $\rightarrow$ Delete Bootstrap Cluster*.
2. **Understand Kommander Hierarchy:** Be crystal clear on the hierarchy and relationship between **Management Cluster $\rightarrow$ Workspaces $\rightarrow$ Attached/Workload Clusters $\rightarrow$ Projects $\rightarrow$ Namespaces**.
3. **Know Detach vs. Delete:** Expect scenario questions asking how to remove an EKS/AKS or workload cluster from NKP governance *without* causing application downtime (Answer: **Detach**, never Delete).
4. **Storage & CSI Distinctions:** Remember when to use **Nutanix Volumes** (`ReadWriteOnce` block storage for databases/stateful sets) vs. **Nutanix Files** (`ReadWriteMany` shared storage across multiple pods) vs. **Nutanix Objects** (S3-compatible object storage for Velero backups and Loki log retention).
5. **CLI Flag Awareness:** Familiarize yourself with `nkp` subcommands (`create`, `upgrade`, `scale`, `attach`, `detach`, `push`, `install`, `get`) and the `--dry-run -o yaml` pattern for customizing deployments.
6. **Read Scenario Stems Carefully:** Many NCP-CN questions present real-world troubleshooting or architectural constraints (e.g., air-gapped environments, multi-team isolation, GPU/custom node pools). Eliminate options that violate the constraint first.

---

*Feel free to fork or star this repository if you are preparing for the **Nutanix Certified Professional - Cloud Native (NCP-CN 7)** exam!*