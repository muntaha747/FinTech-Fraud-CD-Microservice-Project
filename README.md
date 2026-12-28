<div align="center">

# 🚀 FinTech Fraud Service — CD (GitOps)

### Helm + Argo CD ApplicationSet deploying the stateless Fraud Service to five environments with blue-green rollouts.

![Helm](https://img.shields.io/badge/Helm-chart-0F1689?style=for-the-badge&logo=helm) ![Argo CD](https://img.shields.io/badge/Argo%20CD-ApplicationSet-EF7B4D?style=for-the-badge&logo=argo) ![Rollouts](https://img.shields.io/badge/Rollouts-blue-green-7C3AED?style=for-the-badge) ![Stateless](https://img.shields.io/badge/Stateless-no%20DB-10B981?style=for-the-badge)

</div>

---

## 📖 Overview

GitOps deployment repo for the Fraud Service. The simplest chart in the platform — no database, no Vault secrets — just a stateless scoring service deployed to `fraud-<env>` namespaces with blue-green rollouts, HPA scaling and a protected manual-sync release environment.

## 🏗️ Architecture

![Architecture](docs/diagrams/fraud-gitops-deployment.svg)

## 🔄 How It Works

1. CI triggers `deploy.yml` with the new image tag.
2. Tag committed to `envs/<env>/values.yaml`; Argo CD syncs.
3. Rollouts brings up preview pods behind `fraud-preview-svc`.
4. Probes (`/healthz`, `/readyz`) gate the promotion.
5. Human promotes; active service switches with zero downtime.
6. Release requires manual sync — selfHeal stays off.

## 🧰 Tech Stack

| Component | Technology |
|---|---|
| Packaging | Helm chart (`mychart/`) |
| GitOps | Argo CD ApplicationSet |
| Delivery | Argo Rollouts blue-green |
| Database | None — stateless |
| Scaling | HPA 1–5 pods, memory 70% |
| Metrics | ServiceMonitor `/metrics` |

## 📁 Repository Structure

```text
mychart/                       Helm chart
envs/<env>/values.yaml         image tag + NodePort
fraud-microservice-applicationset.yaml
.github/workflows/deploy.yml
```

## ⚙️ Environments & Configuration

| Environment | Namespace | NodePort | Sync |
|---|---|---|---|
| `functional` | fraud-functional | 30025 | auto-sync + selfHeal |
| `integration` | fraud-integration | 30026 | auto-sync + selfHeal |
| `regression` | fraud-regression | 30027 | auto-sync + selfHeal |
| `uat` | fraud-uat | 30028 | auto-sync + selfHeal |
| `release` | fraud-release | 30029 | manual sync, selfHeal OFF |

## 🚀 CI/CD & GitOps Flow

![Flow](docs/diagrams/environment-promotion-path.svg)

Identical GitOps model to every FinTech service: auto-sync + selfHeal for non-release environments, manual release, `ignoreDifferences` for Rollouts/HPA, delete-cleanup finalizer so removing the ApplicationSet removes everything it created.

## 🔐 Security

Default-deny NetworkPolicy (DNS egress only), ResourceQuota, no secrets needed, non-root image, ECR pull secret.

## 📊 Observability

ServiceMonitor, health/readiness probes, Grafana dashboards.

## 🏁 Getting Started

```bash
kubectl apply -f fraud-microservice-applicationset.yaml
kubectl argo rollouts get rollout fraud -n fraud-functional --watch
```

## 🏆 Project Highlights

- ⭐ Stateless simplicity — fastest service to scale
- ⭐ Same GitOps standard as the whole platform
- ⭐ Protected release environment
- ⭐ Zero-downtime blue-green promotions

---

<div align="center">

**Part of the FinTech Enterprise Platform** — microservices, GitOps delivery, and a full Kubernetes platform, built end to end.

</div>
