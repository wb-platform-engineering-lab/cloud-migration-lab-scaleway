# Cloud Migration Lab — AWS to Scaleway

![Phases](https://img.shields.io/badge/Phases-13-blue)
![Cost](https://img.shields.io/badge/Cost-~€1--6%2Fday-green)
![Provider](https://img.shields.io/badge/Cloud-Scaleway-purple)
![GDPR](https://img.shields.io/badge/GDPR-EU%20Sovereign-blue)

---

## The scenario

OrderFlow has been running on AWS for two years. The platform works — but the CFO and DPO have raised three concerns:

1. **Cost** — AWS bills grew 38% last year. The finance team ran a Scaleway quote and found equivalent compute at 60% lower cost.
2. **Data sovereignty** — A new enterprise customer is a French public-sector entity. Their procurement contract requires all data to be hosted with a French-headquartered cloud provider. Scaleway — a subsidiary of Iliad, headquartered in Paris — qualifies. AWS does not.
3. **Vendor lock-in** — The CTO reviewed the architecture and found four services with no portable equivalent: Cognito, SQS, Lambda, and CloudFront. Migrating away from AWS in two years will be a partial rewrite regardless. Better to do it now while the team still understands the code.

The board approved the migration. You are the engineer responsible for executing it.

**This is not a greenfield deployment.** AWS is live and taking orders. Every phase keeps the system running. The capstone is a live DNS cutover with a tested rollback plan.

---

## What makes this lab different

Most cloud labs teach you to build from scratch. This lab teaches you to **migrate a running system** — the hardest kind of infrastructure work.

Each phase has three states:

- **AWS (current)** — what is running today
- **Scaleway (target)** — what you are building
- **Dual-stack window** — both running simultaneously, traffic splitting or shadow mode

You will practice live data replication, DNS cutover, feature-flag-based traffic shifting, and rollback drills. By the end, you will understand not just Scaleway — but what it actually costs (in time, risk, and money) to move a production system between cloud providers.

---

## AWS → Scaleway service mapping

| AWS Service | Scaleway Equivalent | Migration type | Portable? |
|---|---|---|---|
| EC2 | Instances (DEV1 / GP1) | Lift | Yes — same SSH model |
| RDS PostgreSQL | Managed Database for PostgreSQL | Lift | Yes — logical replication |
| ElastiCache Redis | Managed Database for Redis | Lift | Yes — Redis replication |
| ECS / EKS | Kubernetes Kapsule | Replatform | Yes — same Helm charts |
| S3 | Object Storage (S3-compatible) | Lift | Yes — rclone sync |
| CloudFront | Edge Services (CDN) | Replatform | Yes — reconfigure origin |
| SQS / SNS | Scaleway Queues (SQS-compatible) | Lift | Yes — same API |
| Lambda | Serverless Containers / Functions | Replatform | Partial — rewrite handler |
| Cognito | Scaleway IAM + external IdP | Rewrite | No — user export required |
| Route 53 | Scaleway Domains & DNS | Lift | Yes — export zone file |
| ACM | Let's Encrypt via cert-manager | Lift | Yes — free, automatic |
| Secrets Manager | Scaleway Secret Manager | Lift | Yes — migrate values |
| CloudWatch | Cockpit (Grafana + Loki + Prometheus) | Lift | Yes — re-instrument |
| WAF | Edge Services WAF | Replatform | Yes — rewrite rules |
| GuardDuty | Falco on Kapsule | Replatform | Partial — different rules |
| CodePipeline | GitLab CI or GitHub Actions | Replatform | Yes |

> **Scaleway SQS advantage:** unlike OVHcloud's Kafka, Scaleway Queues exposes a native SQS-compatible API. Your existing `aws-sdk` producers and consumers work without code changes — only the endpoint URL changes.

---

## Phases at a glance

| Phase | Title | AWS (current) | Scaleway (target) |
|---|---|---|---|
| 0 | AWS Audit | Full running stack | Inventory + migration plan |
| 1 | Scaleway Foundations | — | Project, VPC, Terraform, CLI |
| 2 | Lift and Shift | EC2 + RDS | Instance + Managed DB |
| 3 | Containerize | ECS | Kubernetes Kapsule |
| 4 | CI/CD | CodePipeline + ECR | GitLab CI + Scaleway Registry |
| 5 | Static Assets | S3 + CloudFront | Object Storage + Edge Services CDN |
| 6 | Async Messaging | SQS + SNS | Scaleway Queues (drop-in SQS) |
| 7 | Serverless | Lambda | Serverless Containers |
| 8 | Auth | Cognito | Scaleway IAM + Keycloak |
| 9 | Platform | EKS | Kapsule + Traefik + cert-manager |
| 10 | Observability | CloudWatch | Cockpit (Grafana + Loki + Prometheus) |
| 11 | Security | WAF + GuardDuty + Secrets Manager | Edge WAF + Falco + Scaleway Secret Manager |
| 12 | Governance | Organizations + SCPs | Scaleway Organizations + IAM policies |
| 13 | Capstone | AWS live | DNS cutover + rollback drill + AWS teardown |

---

## Prerequisites

### Tools

```bash
# Scaleway CLI
brew install scw

# Terraform
brew install terraform

# kubectl and Helm
brew install kubectl helm

# rclone (for S3 → Object Storage migration)
brew install rclone

# Standard tools
brew install jq curl git
```

### Accounts

- A Scaleway account with a project created (`orderflow`)
- The existing AWS stack running (or the recorded state from the AWS lab)
- API keys generated in the Scaleway console

### Credentials

```bash
# Initialize Scaleway CLI (interactive — generates ~/.config/scw/config.yaml)
scw init

# Verify
scw account project list

# AWS credentials (read-only on existing stack)
export AWS_PROFILE=orderflow-readonly
```

---

## Cost breakdown

Scaleway is priced in euros per hour with no egress fees within the EU. All phases are designed to run on the smallest available instance sizes.

| Phase | Scaleway resources | €/day |
|---|---|---|
| 0 | None | €0 |
| 1 | 1× DEV1-S instance | ~€0.14 |
| 2 | 1× DEV1-M + Managed DB (dev-s) | ~€1.20 |
| 3 | Kapsule cluster (3× DEV1-M nodes) | ~€2.00 |
| 4–12 | Cumulative additions | ~€3–6 |
| 13 | Full dual-stack (AWS + Scaleway simultaneously) | ~€6–10 |

> Destroy Scaleway resources after each phase. Full lab cost run sequentially: ~€25–40 total.
>
> **No egress fees** between Scaleway services in the same region. Egress from Scaleway to the internet is free up to 75 GB/month.

---

## The OrderFlow application

The application is identical to the AWS and OVHcloud labs — a Node.js monolith backed by PostgreSQL and Redis. The code does not change between clouds. Only the infrastructure changes.

```bash
cd orderflow
docker compose up
docker compose exec app node src/migrate.js
docker compose exec app node src/seed.js
```

---

## Phase instructions

| Phase | Folder |
|---|---|
| 0 — AWS Audit | [phase-0-aws-audit/](phase-0-aws-audit/README.md) |
| 1 — Scaleway Foundations | [phase-1-scaleway-foundations/](phase-1-scaleway-foundations/README.md) |
| 2 — Lift and Shift | [phase-2-lift-and-shift/](phase-2-lift-and-shift/README.md) |
| 3 — Containerize | [phase-3-containers/](phase-3-containers/README.md) |
| 4 — CI/CD Pipeline | [phase-4-cicd/](phase-4-cicd/README.md) |
| 5 — Static Assets | [phase-5-static-assets/](phase-5-static-assets/README.md) |
| 6 — Async Messaging | [phase-6-async/](phase-6-async/README.md) |
| 7 — Serverless | [phase-7-serverless/](phase-7-serverless/README.md) |
| 8 — Auth Migration | [phase-8-auth/](phase-8-auth/README.md) |
| 9 — Platform | [phase-9-platform/](phase-9-platform/README.md) |
| 10 — Observability | [phase-10-observability/](phase-10-observability/README.md) |
| 11 — Security | [phase-11-security/](phase-11-security/README.md) |
| 12 — Governance | [phase-12-governance/](phase-12-governance/README.md) |
| 13 — Capstone: Live Cutover | [phase-13-capstone/](phase-13-capstone/README.md) |

---

## How this lab compares to the others

| | AWS to Scaleway | AWS to OVHcloud | AWS (greenfield) |
|---|---|---|---|
| **Migration type** | Cloud-to-cloud | Cloud-to-cloud | Lift from VPS |
| **SQS compatibility** | Drop-in (Scaleway Queues) | Rewrite (Kafka) | N/A |
| **Observability target** | Scaleway Cockpit (managed) | Self-managed Grafana on MKS | CloudWatch |
| **Key differentiator** | SQS-compatible API, Cockpit, no egress fees | vRack bare metal option | AWS breadth |
| **Cost** | ~€25–40 total | ~€30–50 total | $60–100 total |
| **GDPR jurisdiction** | French (Iliad/Paris) | French (OVH/Roubaix) | US (AWS/Seattle) |
