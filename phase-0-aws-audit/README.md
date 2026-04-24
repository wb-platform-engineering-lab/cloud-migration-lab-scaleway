# Phase 0 — AWS Audit and Migration Plan

> **Scaleway services introduced:** None | **Cost:** €0

---

## The problem

You cannot migrate what you do not understand. Before touching Scaleway, you need a complete inventory of what is running on AWS, what depends on what, and what will be hardest to move. Skipping this step is the most common cause of failed cloud migrations.

## What you will do

Audit the live AWS environment, document every resource and dependency, classify each service by migration complexity, and produce a migration runbook that the rest of the lab follows.

---

## Challenge 1 — Inventory the running AWS stack

**Goal:** Use the AWS CLI to produce a complete resource inventory. Understand what OrderFlow is actually using vs what was provisioned but forgotten.

### Step 1: Export all EC2 instances

```bash
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].{
    Id:InstanceId,
    Type:InstanceType,
    State:State.Name,
    AZ:Placement.AvailabilityZone,
    Name:Tags[?Key==`Name`].Value|[0]
  }' \
  --output table
```

Expected output:

```
-------------------------------------------------------------------------------------
|                              DescribeInstances                                    |
+----------+------------------+---------+-----------+-----------------------------+
|    AZ    |        Id        |  Name   |   State   |           Type              |
+----------+------------------+---------+-----------+-----------------------------+
| us-east-1a | i-0a1b2c3d4e5f | orderflow-app | running | t3.small |
| us-east-1a | i-0f5e4d3c2b1a | orderflow-worker | running | t3.micro |
+----------+------------------+---------+-----------+-----------------------------+
```

### Step 2: Export RDS instances

```bash
aws rds describe-db-instances \
  --query 'DBInstances[*].{
    Id:DBInstanceIdentifier,
    Engine:Engine,
    Version:EngineVersion,
    Class:DBInstanceClass,
    MultiAZ:MultiAZ,
    Storage:AllocatedStorage,
    Endpoint:Endpoint.Address
  }' \
  --output table
```

Expected output:

```
--------------------------------------------------------------------------------------------------------
|                                       DescribeDBInstances                                            |
+--------+--------------------+-------------------+----------+---------+-------------------------------+
| Class  |      Engine        |        Id         | MultiAZ  | Storage |          Endpoint             |
+--------+--------------------+-------------------+----------+---------+-------------------------------+
| db.t3.micro | postgres      | orderflow-postgres| False    |   20    | orderflow-postgres.abc123.us-east-1.rds.amazonaws.com |
+--------+--------------------+-------------------+----------+---------+-------------------------------+
```

### Step 3: Export S3 buckets and their sizes

```bash
aws s3 ls

# For each bucket, get size
for bucket in $(aws s3 ls | awk '{print $3}'); do
  size=$(aws s3 ls "s3://${bucket}" --recursive --human-readable --summarize \
    2>/dev/null | grep "Total Size" | awk '{print $3, $4}')
  echo "$bucket: $size"
done
```

Expected output:

```
2024-01-15 09:23:11 orderflow-assets-prod
2024-01-15 09:23:14 orderflow-reports-prod
2024-03-02 14:05:32 orderflow-tfstate

orderflow-assets-prod: 1.2 GiB
orderflow-reports-prod: 340.5 MiB
orderflow-tfstate: 48.0 KiB
```

### Step 4: Export ECS services

```bash
for cluster in $(aws ecs list-clusters --query 'clusterArns[]' --output text); do
  echo "Cluster: $cluster"
  aws ecs list-services --cluster "$cluster" \
    --query 'serviceArns[]' --output table
done
```

### Step 5: Export Lambda functions

```bash
aws lambda list-functions \
  --query 'Functions[*].{Name:FunctionName,Runtime:Runtime,Memory:MemorySize,Timeout:Timeout}' \
  --output table
```

Expected output:

```
---------------------------------------------------------------------
|                         ListFunctions                             |
+---------------------------+---------+---------+-------------------+
|           Name            | Memory  | Runtime |      Timeout      |
+---------------------------+---------+---------+-------------------+
|  orderflow-report-gen     |   512   | nodejs18.x |    60          |
|  orderflow-invoice-pdf    |   256   | nodejs18.x |    30          |
+---------------------------+---------+---------+-------------------+
```

### Step 6: Export ElastiCache clusters

```bash
aws elasticache describe-cache-clusters \
  --query 'CacheClusters[*].{
    Id:CacheClusterId,
    Engine:Engine,
    Version:EngineVersion,
    NodeType:CacheNodeType,
    Status:CacheClusterStatus
  }' \
  --output table
```

### Step 7: Export SQS queues

```bash
aws sqs list-queues --output json | jq -r '.QueueUrls[]'

# For each queue, get attributes
for queue_url in $(aws sqs list-queues --output json | jq -r '.QueueUrls[]'); do
  queue_name=$(basename "$queue_url")
  msg_count=$(aws sqs get-queue-attributes \
    --queue-url "$queue_url" \
    --attribute-names ApproximateNumberOfMessages \
    --query 'Attributes.ApproximateNumberOfMessages' \
    --output text)
  echo "$queue_name: $msg_count messages"
done
```

Expected output:

```
https://sqs.us-east-1.amazonaws.com/123456789/orderflow-orders
https://sqs.us-east-1.amazonaws.com/123456789/orderflow-orders-dlq
https://sqs.us-east-1.amazonaws.com/123456789/orderflow-notifications

orderflow-orders: 0 messages
orderflow-orders-dlq: 3 messages
orderflow-notifications: 0 messages
```

### Step 8: Export Cognito user pools

```bash
aws cognito-idp list-user-pools --max-results 20 \
  --query 'UserPools[*].{Id:Id,Name:Name,CreationDate:CreationDate}' \
  --output table

# Count users in each pool
for pool_id in $(aws cognito-idp list-user-pools --max-results 20 \
  --query 'UserPools[*].Id' --output text); do
  count=$(aws cognito-idp list-users --user-pool-id "$pool_id" \
    --query 'length(Users)' --output text)
  echo "Pool $pool_id: $count users"
done
```

### Step 9: Produce a cost breakdown

```bash
START=$(date -u -v-30d +%Y-%m-%d 2>/dev/null || date -u -d '30 days ago' +%Y-%m-%d)
END=$(date -u +%Y-%m-%d)

aws ce get-cost-and-usage \
  --time-period Start="$START",End="$END" \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[-1].Groups | sort_by(@, &Metrics.UnblendedCost.Amount) | reverse(@) | [:10].{Service:Keys[0],Cost:Metrics.UnblendedCost.Amount}' \
  --output table
```

Expected output:

```
--------------------------------------------------------------------
|                        GetCostAndUsage                           |
+-----------------------------------+------------------------------+
|              Service              |             Cost             |
+-----------------------------------+------------------------------+
|  Amazon Relational Database       |  45.23                       |
|  Amazon EC2                       |  38.91                       |
|  AmazonVPC (NAT Gateway)          |  32.40                       |
|  Amazon ElastiCache               |  23.15                       |
|  AWS Lambda                       |  12.07                       |
|  Amazon S3                        |  8.34                        |
|  Amazon SQS                       |  2.18                        |
|  Amazon Cognito                   |  1.85                        |
+-----------------------------------+------------------------------+
```

Note the NAT Gateway line. At ~$32/month just for network egress plumbing, it is one of the first costs you eliminate on Scaleway.

---

## Challenge 2 — Classify services by migration complexity

**Goal:** For each AWS service in use, decide whether it is a **lift** (same technology, different cloud), **replatform** (equivalent managed service, minor config changes), or **rewrite** (no equivalent, must change the application).

Fill in this table based on your inventory:

| AWS Service | OrderFlow usage | Migration type | Scaleway target | Risk |
|---|---|---|---|---|
| EC2 | App server | Lift | Instance DEV1-M | Low |
| RDS PostgreSQL | Primary database | Lift | Managed DB PostgreSQL | Low |
| ElastiCache Redis | Session store | Lift | Managed DB Redis | Low |
| S3 | Static assets + reports | Lift | Object Storage | Low |
| CloudFront | CDN | Replatform | Scaleway CDN (Edge Services) | Low |
| ECS | Container orchestration | Replatform | Kapsule (Kubernetes) | Medium |
| SQS | Order queue | **Lift** | Scaleway Queues (SQS-compatible API) | Low |
| SNS | Email notifications | Replatform | Queues + custom consumer | Medium |
| Lambda | Report generation | Replatform | Serverless Containers | Medium |
| Cognito | User authentication | Rewrite | Keycloak | High |
| CodePipeline | CI/CD | Replatform | GitLab CI | Medium |
| Route 53 | DNS | Lift | Scaleway DNS | Low |
| ACM | TLS certificates | Replatform | cert-manager + Let's Encrypt | Low |
| Secrets Manager | Secrets | Replatform | Vault on Kapsule | Medium |
| CloudWatch | Logs + metrics | Replatform | Grafana + Loki + Prometheus | Medium |
| WAF | Web firewall | Replatform | Scaleway Web Application Firewall | Medium |
| GuardDuty | Threat detection | Replatform | Falco on Kubernetes | High |

**Key difference vs other clouds — SQS:** Scaleway Queues implements the AWS SQS API. This means your existing SQS producers and consumers work without code changes — just swap the endpoint URL. This is a true **Lift**, not a Replatform. No Kafka migration required.

**Migration order rule:** always migrate Low risk services first. Cognito (High) goes last.

---

## Challenge 3 — Document the dependency graph

**Goal:** Draw the dependency order so you know what must be migrated before what.

```mermaid
graph TD
  DNS["DNS (Route 53)"] --> TLS["TLS (ACM)"]
  TLS --> CDN["CDN (CloudFront)"]
  CDN --> S3["Static assets (S3)"]

  VPC["VPC + Networking"] --> RDS["RDS PostgreSQL"]
  RDS --> EC2["EC2 App Server"]
  EC2 --> Redis["ElastiCache Redis (sessions)"]
  EC2 --> S3bucket["S3 (report uploads)"]
  EC2 --> SQS["SQS → Lambda (async reports)"]

  Cognito["Cognito"] --> EC2

  CI["CodePipeline → ECR → ECS"]
```

**Dependency tree (text form):**

```
DNS (Route 53)
└── TLS (ACM)
    └── CDN (CloudFront)
        └── Static assets (S3)

VPC + Networking
└── RDS PostgreSQL
    └── EC2 App Server
        ├── ElastiCache Redis (sessions)
        ├── S3 (report uploads)
        └── SQS → Lambda (async reports)

Cognito
└── EC2 App Server (auth middleware)

CodePipeline → ECR → ECS
```

**Scaleway migration order derived from the graph:**

```
1. Network first  → Private Network (no VPC to recreate, simpler)
2. Database       → Managed DB PostgreSQL (longest data migration)
3. Session store  → Managed DB Redis (stateless, fast)
4. App server     → Instance DEV1-M (lift once DB is confirmed healthy)
5. Static assets  → Object Storage (sync, then reconfigure CDN origin)
6. Queues         → Scaleway Queues (endpoint swap, no code change)
7. Async workers  → Serverless Containers (replaces Lambda)
8. Auth           → Keycloak (requires user export + session cutover)
```

**Implication:** you must migrate networking and database before the application. Cognito/Keycloak migration happens last because it requires a user data export and a session cutover window.

---

## Challenge 4 — Write the migration runbook

**Goal:** Produce the phase-by-phase cutover plan. This becomes your reference for every subsequent phase.

```
Phase 1:  Scaleway Foundations
          Provision Scaleway project, configure scw CLI, set up Terraform provider,
          create Private Network. Verify IAM API keys work.

Phase 2:  Lift and Shift
          Provision Managed DB PostgreSQL + Redis. Replicate PostgreSQL from RDS.
          Deploy OrderFlow on DEV1-M instance. Provision Load Balancer.
          AWS still serves production traffic. Scaleway is validated standby.

Phase 3:  Containerize
          Deploy Kapsule (Kubernetes) cluster. Containerize OrderFlow.
          Deploy to Kapsule. Keep instance running as fallback.

Phase 4:  CI/CD
          Mirror pipeline in GitLab CI. Mirror builds to Scaleway Registry.
          Keep CodePipeline running until pipeline is validated.

Phase 5:  Static Assets
          Sync S3 → Scaleway Object Storage. Reconfigure CDN origin.
          Shift 10% of static traffic to Scaleway CDN.

Phase 6:  Async Queues
          Deploy Scaleway Queues. Update SQS endpoint URL in producers/consumers.
          No code change required — API is compatible.

Phase 7:  Serverless
          Deploy Serverless Containers. Migrate Lambda report-gen function.
          Test report generation end to end.

Phase 8:  Auth
          Deploy Keycloak on Kapsule. Export Cognito users (CSV).
          Import users into Keycloak. Test login. Keep Cognito active during transition.

Phase 9:  Platform
          Full Kapsule platform. Route 100% of traffic to Scaleway.
          Begin AWS teardown of EC2 + ECS.

Phase 10: Observability
          Migrate CloudWatch logs → Loki. Metrics → Prometheus + Grafana.
          Shut down CloudWatch log groups.

Phase 11: Security
          Migrate WAF rules. Deploy Falco. Shut down GuardDuty.

Phase 12: Governance
          Migrate IAM policies → Scaleway IAM. Audit logging via Cockpit.

Phase 13: Final Cutover
          DNS flip to Scaleway. 30-minute freeze window. Rollback drill.
          AWS teardown. Cost comparison report.
```

### Rollback triggers

Define the conditions under which you revert to AWS during each phase:

| Condition | Action |
|---|---|
| Error rate > 1% for 5 minutes | Revert DNS to AWS ALB |
| Database replication lag > 30s | Pause cutover, investigate |
| Any failed payment in 60s window | Immediate rollback |
| Keycloak login failure rate > 0.1% | Keep Cognito active |
| Queue consumer lag growing for > 2 minutes | Revert SQS endpoint URL |
| p99 latency > 2x baseline for 5 minutes | Rollback to previous phase |

---

## Outcome

| Deliverable | Status |
|---|---|
| Complete AWS resource inventory | Done |
| Service classification by migration risk | Done |
| Dependency graph with migration order | Done |
| Phase-by-phase runbook | Done |
| Rollback trigger definitions | Done |

You have a complete AWS inventory, a service classification by migration risk, a dependency graph, and a phase-by-phase runbook. Every subsequent phase executes one row of that runbook.

---

[Back to main README](../README.md) | [Next: Phase 1 — Scaleway Foundations](../phase-1-scaleway-foundations/README.md)
