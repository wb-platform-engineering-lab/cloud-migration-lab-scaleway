# Phase 2 — Lift and Shift

> **Scaleway services introduced:** Instances (DEV1-M), Managed Database for PostgreSQL, Managed Database for Redis, Load Balancer | **Cost:** ~€1.20/day

---

## Migration state

| Component | AWS (current) | Scaleway (target) | Method |
|---|---|---|---|
| App server | EC2 t3.small | Instance DEV1-M (3 vCPU, 4 GB) | New instance, same application code |
| Database | RDS PostgreSQL 15 | Managed DB PostgreSQL 15 (`db-dev-s`) | `pg_dump` + logical replication |
| Session store | ElastiCache Redis 7 | Managed DB Redis 7 (`db-dev-s`) | `redis-cli --pipe` dump/restore |
| Load balancer | ALB | Scaleway Load Balancer (LB-S) | Reconfigure with Scaleway backend |

## The problem

The fastest way to get off AWS is a lift and shift — move the application to equivalent infrastructure without changing the code. This phase gets OrderFlow running on Scaleway. Subsequent phases optimize it.

At the end of this phase, both AWS and Scaleway run OrderFlow simultaneously. Traffic still goes to AWS. You validate Scaleway works, then shift traffic in a later phase.

---

## Challenge 1 — Provision the Managed Database for PostgreSQL

**Goal:** Create a Scaleway managed PostgreSQL instance, the database, and the application user using Terraform. Understand how Scaleway exposes connection details compared to AWS RDS.

### Step 1: Create `database.tf`

```hcl
resource "scaleway_rdb_instance" "main" {
  name           = "orderflow-db"
  node_type      = "db-dev-s"
  engine         = "PostgreSQL-15"
  is_ha_cluster  = false
  disable_backup = true   # enable in production
  region         = var.region

  private_network {
    pn_id = var.private_network_id
  }

  tags = ["orderflow", "postgres"]
}

resource "scaleway_rdb_database" "orderflow" {
  instance_id = scaleway_rdb_instance.main.id
  name        = "orderflow"
  region      = var.region
}

resource "scaleway_rdb_user" "orderflow" {
  instance_id = scaleway_rdb_instance.main.id
  name        = "orderflow"
  password    = var.db_password
  is_admin    = false
  region      = var.region
}

resource "scaleway_rdb_privilege" "orderflow" {
  instance_id   = scaleway_rdb_instance.main.id
  database_name = scaleway_rdb_database.orderflow.name
  user_name     = scaleway_rdb_user.orderflow.name
  permission    = "all"
  region        = var.region
}

output "postgres_host" {
  value = scaleway_rdb_instance.main.load_balancer[0].ip
}

output "postgres_port" {
  value = scaleway_rdb_instance.main.load_balancer[0].port
}

output "postgres_connection_string" {
  value     = "postgresql://orderflow:${var.db_password}@${scaleway_rdb_instance.main.load_balancer[0].ip}:${scaleway_rdb_instance.main.load_balancer[0].port}/orderflow?sslmode=require"
  sensitive = true
}
```

### Step 2: Apply

```bash
cd phase-2-lift-and-shift/terraform

terraform apply \
  -var="scw_access_key=$SCW_ACCESS_KEY" \
  -var="scw_secret_key=$SCW_SECRET_KEY" \
  -var="scw_project_id=$SCW_DEFAULT_PROJECT_ID" \
  -var="private_network_id=$(cd ../phase-1-scaleway-foundations/terraform && terraform output -raw private_network_id)" \
  -var="db_password=$DB_PASSWORD" \
  -auto-approve
```

Expected output:

```
scaleway_rdb_instance.main: Creating...
scaleway_rdb_instance.main: Still creating... [30s elapsed]
scaleway_rdb_instance.main: Still creating... [1m0s elapsed]
scaleway_rdb_instance.main: Creation complete after 1m42s [id=fr-par/d4e5f6a7-...]

scaleway_rdb_database.orderflow: Creating...
scaleway_rdb_database.orderflow: Creation complete after 8s

scaleway_rdb_user.orderflow: Creating...
scaleway_rdb_user.orderflow: Creation complete after 5s

scaleway_rdb_privilege.orderflow: Creating...
scaleway_rdb_privilege.orderflow: Creation complete after 4s

Apply complete! Resources: 4 added, 0 changed, 0 destroyed.

Outputs:
postgres_host               = "195.154.xxx.xxx"
postgres_port               = 21568
postgres_connection_string  = <sensitive>
```

### Step 3: Inspect the instance with the CLI

```bash
scw rdb instance list region=fr-par
```

Expected output:

```
ID                                    NAME          ENGINE         NODE TYPE   STATUS
d4e5f6a7-a8b9-0123-def0-234567890123  orderflow-db  PostgreSQL-15  db-dev-s    ready
```

```bash
scw rdb instance get d4e5f6a7-a8b9-0123-def0-234567890123 region=fr-par
```

Expected output:

```
ID            d4e5f6a7-a8b9-0123-def0-234567890123
Name          orderflow-db
Engine        PostgreSQL-15
NodeType      db-dev-s
Status        ready
Region        fr-par
HACluster     false

Endpoints:
  LoadBalancer:
    IP      195.154.xxx.xxx
    Port    21568
    Name    orderflow-db.rdb.scaleway.com

PrivateNetwork:
  IP         10.0.0.4/24
  Port       5432
  ServiceIP  10.0.0.4
```

**Key difference from AWS RDS:** Scaleway exposes a direct IP address (`195.154.xxx.xxx`) for the public endpoint, not a DNS hostname with an opaque random suffix. The private network endpoint is accessible at `10.0.0.4:5432` from instances on the same Private Network — no special DNS resolution required.

---

## Challenge 2 — Migrate the PostgreSQL database from AWS RDS

**Goal:** Copy the production database from AWS RDS to Scaleway Managed Database using `pg_dump`. Verify row counts match, then configure logical replication to keep both databases in sync during the migration window.

### Step 1: Dump from AWS RDS

```bash
RDS_HOST=$(aws rds describe-db-instances \
  --db-instance-identifier orderflow-postgres \
  --query 'DBInstances[0].Endpoint.Address' \
  --output text)

DUMP_FILE="orderflow_$(date +%Y%m%d_%H%M%S).dump"

pg_dump \
  --host="$RDS_HOST" \
  --port=5432 \
  --username=orderflow \
  --dbname=orderflow \
  --format=custom \
  --verbose \
  --file="$DUMP_FILE"

ls -lh "$DUMP_FILE"
```

Expected output:

```
pg_dump: dumping contents of table "public.orders"
pg_dump: dumping contents of table "public.products"
pg_dump: dumping contents of table "public.users"
pg_dump: dumping contents of table "public.sessions"
-rw-r--r-- 1 user staff 42M Apr 22 10:45 orderflow_20260422_104512.dump
```

### Step 2: Restore into Scaleway Managed Database

```bash
SCW_PG_HOST=$(terraform output -raw postgres_host)
SCW_PG_PORT=$(terraform output -raw postgres_port)

pg_restore \
  --host="$SCW_PG_HOST" \
  --port="$SCW_PG_PORT" \
  --username=orderflow \
  --dbname=orderflow \
  --no-owner \
  --no-privileges \
  --verbose \
  "$DUMP_FILE"
```

Expected output:

```
pg_restore: processing data for table "public.orders"
pg_restore: processing data for table "public.products"
pg_restore: processing data for table "public.users"
pg_restore: processing data for table "public.sessions"
pg_restore: creating INDEX orders_user_id_idx
pg_restore: creating INDEX products_name_idx
```

### Step 3: Verify row counts match

```bash
# AWS row counts
echo "=== AWS RDS ==="
psql "host=$RDS_HOST dbname=orderflow user=orderflow" \
  -c "SELECT tablename, n_live_tup AS rows
      FROM pg_stat_user_tables
      ORDER BY tablename;"

# Scaleway row counts
echo "=== Scaleway Managed DB ==="
psql "host=$SCW_PG_HOST port=$SCW_PG_PORT dbname=orderflow user=orderflow sslmode=require" \
  -c "SELECT tablename, n_live_tup AS rows
      FROM pg_stat_user_tables
      ORDER BY tablename;"
```

Expected output (both databases must match):

```
=== AWS RDS ===
 tablename  | rows
------------+-------
 orders     | 48213
 products   |   142
 sessions   |   891
 users      |  3204

=== Scaleway Managed DB ===
 tablename  | rows
------------+-------
 orders     | 48213
 products   |   142
 sessions   |   891
 users      |  3204
```

### Step 4: Configure logical replication for live sync

During the migration window, new orders written to AWS RDS must be replicated to Scaleway automatically. Enable logical replication on AWS RDS (requires the `rds.logical_replication` parameter group set to `1`):

```sql
-- On AWS RDS (run via psql or RDS Query Editor)
CREATE PUBLICATION orderflow_pub FOR ALL TABLES;
```

On Scaleway Managed Database:

```sql
-- On Scaleway PostgreSQL
CREATE SUBSCRIPTION orderflow_sub
  CONNECTION 'host=<rds-host> port=5432 dbname=orderflow user=orderflow password=<password> sslmode=require'
  PUBLICATION orderflow_pub;

-- Verify replication is active
SELECT subname, pid, received_lsn, latest_end_lsn, last_msg_receipt_time
FROM pg_stat_subscription;
```

Expected output:

```
   subname     |  pid  | received_lsn | latest_end_lsn |   last_msg_receipt_time
---------------+-------+--------------+----------------+----------------------------
 orderflow_sub | 14823 | 0/3A1B2C4D   | 0/3A1B2C4D     | 2026-04-22 11:00:04.123+00
```

The `received_lsn` and `latest_end_lsn` matching confirms replication is caught up. Any new row inserted on AWS RDS will appear in Scaleway within milliseconds.

---

## Challenge 3 — Provision Managed Database for Redis

**Goal:** Create a Scaleway Managed Redis instance and verify the connection. Redis will store OrderFlow sessions.

### Step 1: Add Redis to `database.tf`

```hcl
resource "scaleway_rdb_instance" "redis" {
  name      = "orderflow-redis"
  node_type = "db-dev-s"
  engine    = "Redis-7"
  region    = var.region
  tags      = ["orderflow", "redis"]

  private_network {
    pn_id = var.private_network_id
  }
}

output "redis_host" {
  value = scaleway_rdb_instance.redis.load_balancer[0].ip
}

output "redis_port" {
  value = scaleway_rdb_instance.redis.load_balancer[0].port
}
```

### Step 2: Apply

```bash
terraform apply \
  -var="scw_access_key=$SCW_ACCESS_KEY" \
  -var="scw_secret_key=$SCW_SECRET_KEY" \
  -var="scw_project_id=$SCW_DEFAULT_PROJECT_ID" \
  -var="private_network_id=fr-par/b2c3d4e5-..." \
  -var="db_password=$DB_PASSWORD" \
  -auto-approve
```

Expected output:

```
scaleway_rdb_instance.redis: Creating...
scaleway_rdb_instance.redis: Still creating... [45s elapsed]
scaleway_rdb_instance.redis: Creation complete after 1m12s [id=fr-par/e5f6a7b8-...]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:
redis_host = "163.172.xxx.xxx"
redis_port = 18956
```

### Step 3: Verify connectivity

```bash
SCW_REDIS_HOST=$(terraform output -raw redis_host)
SCW_REDIS_PORT=$(terraform output -raw redis_port)

redis-cli -h "$SCW_REDIS_HOST" -p "$SCW_REDIS_PORT" --tls ping
```

Expected output:

```
PONG
```

```bash
# Verify it can store and retrieve data
redis-cli -h "$SCW_REDIS_HOST" -p "$SCW_REDIS_PORT" --tls \
  SET test:migration "scaleway-ready"

redis-cli -h "$SCW_REDIS_HOST" -p "$SCW_REDIS_PORT" --tls \
  GET test:migration

redis-cli -h "$SCW_REDIS_HOST" -p "$SCW_REDIS_PORT" --tls \
  DEL test:migration
```

Expected output:

```
OK
"scaleway-ready"
(integer) 1
```

---

## Challenge 4 — Deploy OrderFlow on a Scaleway instance

**Goal:** Provision a DEV1-M instance using Terraform with a `user_data` cloud-init script that installs Node.js, clones the repository, and starts OrderFlow pointed at the Scaleway databases.

### Step 1: Create `compute.tf`

```hcl
resource "scaleway_instance_security_group" "app" {
  name                    = "orderflow-app-sg"
  inbound_default_policy  = "drop"
  outbound_default_policy = "accept"
  zone                    = "${var.region}-1"

  inbound_rule {
    action = "accept"
    port   = 22
    ip     = "0.0.0.0/0"
  }

  inbound_rule {
    action = "accept"
    port   = 3000
    ip     = "0.0.0.0/0"
  }

  inbound_rule {
    action = "accept"
    port   = 80
    ip     = "0.0.0.0/0"
  }
}

resource "scaleway_instance_ip" "app" {
  zone = "${var.region}-1"
}

resource "scaleway_instance_server" "app" {
  name              = "orderflow-app"
  type              = "DEV1-M"
  image             = "ubuntu_jammy"
  zone              = "${var.region}-1"
  security_group_id = scaleway_instance_security_group.app.id
  ip_id             = scaleway_instance_ip.app.id

  private_network {
    pn_id = var.private_network_id
  }

  user_data = {
    cloud-init = <<-EOF
      #cloud-config
      package_update: true
      packages:
        - curl
        - git
        - postgresql-client

      runcmd:
        # Install Node.js 20 LTS
        - curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
        - apt-get install -y nodejs
        - node --version

        # Clone the OrderFlow application
        - git clone https://github.com/your-org/orderflow.git /opt/orderflow
        - cd /opt/orderflow && npm ci --production

        # Write environment configuration
        - |
          cat > /opt/orderflow/.env <<ENVFILE
          NODE_ENV=production
          PORT=3000
          DATABASE_URL=${var.database_url}
          REDIS_URL=${var.redis_url}
          SESSION_SECRET=${var.session_secret}
          ENVFILE

        # Create systemd service
        - |
          cat > /etc/systemd/system/orderflow.service <<UNIT
          [Unit]
          Description=OrderFlow Application
          After=network.target

          [Service]
          Type=simple
          User=nobody
          WorkingDirectory=/opt/orderflow
          EnvironmentFile=/opt/orderflow/.env
          ExecStart=/usr/bin/node server.js
          Restart=always
          RestartSec=5

          [Install]
          WantedBy=multi-user.target
          UNIT

        - systemctl daemon-reload
        - systemctl enable orderflow
        - systemctl start orderflow
    EOF
  }

  tags = ["orderflow", "app"]
}

output "instance_public_ip" {
  value = scaleway_instance_ip.app.address
}

output "instance_private_ip" {
  value = scaleway_instance_server.app.private_ip
}
```

### Step 2: Apply

```bash
terraform apply \
  -var="scw_access_key=$SCW_ACCESS_KEY" \
  -var="scw_secret_key=$SCW_SECRET_KEY" \
  -var="scw_project_id=$SCW_DEFAULT_PROJECT_ID" \
  -var="private_network_id=fr-par/b2c3d4e5-..." \
  -var="db_password=$DB_PASSWORD" \
  -var="database_url=postgresql://orderflow:${DB_PASSWORD}@$(terraform output -raw postgres_host):$(terraform output -raw postgres_port)/orderflow?sslmode=require" \
  -var="redis_url=rediss://:@$(terraform output -raw redis_host):$(terraform output -raw redis_port)" \
  -var="session_secret=$SESSION_SECRET" \
  -auto-approve
```

Expected output:

```
scaleway_instance_security_group.app: Creating...
scaleway_instance_security_group.app: Creation complete after 4s

scaleway_instance_ip.app: Creating...
scaleway_instance_ip.app: Creation complete after 2s [id=fr-par-1/f6a7b8c9-...]

scaleway_instance_server.app: Creating...
scaleway_instance_server.app: Still creating... [30s elapsed]
scaleway_instance_server.app: Creation complete after 52s [id=fr-par-1/a7b8c9d0-...]

Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:
instance_public_ip  = "51.158.xxx.xxx"
instance_private_ip = "10.0.0.8"
```

### Step 3: Wait for cloud-init and test

```bash
SCW_IP=$(terraform output -raw instance_public_ip)

# Wait for the application to start (cloud-init takes ~2 minutes)
sleep 120

# Test the health endpoint
curl -s "http://${SCW_IP}:3000/health" | jq
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected",
  "redis": "connected",
  "uptime": 47
}
```

### Step 4: Place a test order

```bash
# Login
curl -s -X POST "http://${SCW_IP}:3000/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"password123"}' \
  -c /tmp/scw-cookies.txt | jq

# Create an order
curl -s -X POST "http://${SCW_IP}:3000/orders" \
  -H "Content-Type: application/json" \
  -b /tmp/scw-cookies.txt \
  -d '{"productId":1,"quantity":2}' | jq
```

Expected output:

```json
{
  "id": 48214,
  "userId": 1,
  "productId": 1,
  "quantity": 2,
  "status": "pending",
  "createdAt": "2026-04-22T11:15:43.000Z"
}
```

Verify this order replicated back to AWS (confirming logical replication is bidirectional if needed):

```sql
-- On AWS RDS
SELECT id, status, created_at FROM orders WHERE id = 48214;
```

### Step 5: Compare instance costs

```
EC2 t3.small:    2 vCPU, 2 GB  → $0.021/h (~$15/month)
+ NAT Gateway:                    $0.045/h (~$33/month) ← required for private subnet
Total EC2 stack:                  $0.066/h (~$48/month)

DEV1-M:          3 vCPU, 4 GB  → €0.10/h  (~€72/month)  ← more RAM, faster CPU
No NAT Gateway:                   €0.00/h
Total Scaleway:                   €0.10/h  (~€72/month)

DEV1-S:          2 vCPU, 2 GB  → €0.06/h  (~€43/month)  ← comparable to t3.small
No NAT Gateway:                   €0.00/h
Total Scaleway:                   €0.06/h  (~€43/month)  ← cheaper than EC2+NAT
```

OrderFlow runs comfortably on DEV1-M during the migration window. Once containerized in Phase 3, you can rightsize to DEV1-S.

---

## Challenge 5 — Provision the Load Balancer

**Goal:** Put a Scaleway Load Balancer in front of the instance. This gives you a stable endpoint to point DNS at, and prepares for multi-instance horizontal scaling.

### Step 1: Create `loadbalancer.tf`

```hcl
resource "scaleway_lb" "main" {
  name   = "orderflow-lb"
  type   = "LB-S"
  zone   = "${var.region}-1"
  tags   = ["orderflow"]
}

resource "scaleway_lb_backend" "app" {
  lb_id            = scaleway_lb.main.id
  name             = "orderflow-backend"
  forward_protocol = "tcp"
  forward_port     = 3000

  server_ips = [scaleway_instance_server.app.private_ip]

  health_check_tcp {}

  proxy_protocol = "none"
}

resource "scaleway_lb_frontend" "http" {
  lb_id        = scaleway_lb.main.id
  backend_id   = scaleway_lb_backend.app.id
  name         = "http"
  inbound_port = 80
}

output "lb_ip" {
  value = scaleway_lb.main.ip_address
}
```

### Step 2: Apply

```bash
terraform apply \
  -var="scw_access_key=$SCW_ACCESS_KEY" \
  -var="scw_secret_key=$SCW_SECRET_KEY" \
  -var="scw_project_id=$SCW_DEFAULT_PROJECT_ID" \
  -var="private_network_id=fr-par/b2c3d4e5-..." \
  -var="db_password=$DB_PASSWORD" \
  -var="database_url=..." \
  -var="redis_url=..." \
  -var="session_secret=$SESSION_SECRET" \
  -auto-approve
```

Expected output:

```
scaleway_lb.main: Creating...
scaleway_lb.main: Still creating... [15s elapsed]
scaleway_lb.main: Creation complete after 28s [id=fr-par-1/b8c9d0e1-...]

scaleway_lb_backend.app: Creating...
scaleway_lb_backend.app: Creation complete after 6s

scaleway_lb_frontend.http: Creating...
scaleway_lb_frontend.http: Creation complete after 4s

Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:
lb_ip = "163.172.yyy.yyy"
```

### Step 3: Test through the Load Balancer

```bash
LB_IP=$(terraform output -raw lb_ip)

curl -s "http://${LB_IP}/health" | jq
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected",
  "redis": "connected",
  "uptime": 843
}
```

### Step 4: Compare Load Balancer costs

```
AWS ALB:
  Fixed:       $0.008/h  (~$5.76/month)
  LCU charges: $0.008/LCU/h (based on new connections, bandwidth, rules, requests)
  Typical:     ~$18-25/month for a moderate workload

Scaleway LB-S:
  Fixed:       €0.008/h  (~€5.76/month)
  No LCU:      €0.00 (bandwidth included)
  Typical:     ~€5.76/month flat
```

Scaleway's Load Balancer pricing is fixed — no surprise LCU charges as traffic grows.

---

## Cost comparison: AWS vs Scaleway

This is what you are paying now on AWS vs what Phase 2 costs on Scaleway, for an equivalent OrderFlow deployment:

| Component | AWS (monthly) | Scaleway (monthly) | Notes |
|---|---|---|---|
| App server | ~$15 (EC2 t3.small) | ~€43 (DEV1-S) | Scaleway has more RAM at this tier |
| NAT Gateway | ~$33 | €0 | Eliminated entirely |
| Database | ~$25 (RDS db.t3.micro) | ~€22 (db-dev-s) | Comparable |
| Cache | ~$23 (ElastiCache t3.micro) | ~€22 (db-dev-s Redis) | Comparable |
| Load balancer | ~$18 (ALB, no LCU) | ~€6 (LB-S flat) | Scaleway 3x cheaper |
| Data egress | ~$9 (first 100GB) | ~€1 (after 75GB free) | Scaleway much cheaper |
| **Total** | **~$123/month** | **~€94/month** | **~24% cheaper** |

The single biggest line item eliminated is the NAT Gateway (~$33/month). Once you move to Kubernetes in Phase 3 with multiple pods and nodes, NAT Gateway costs on AWS compound — every node in a private subnet pays the NAT tax. On Scaleway, this line item stays at €0.

---

## Outcome

| Deliverable | Detail |
|---|---|
| Managed PostgreSQL running | `orderflow-db` on `db-dev-s`, database and user created |
| Database migrated | All tables and rows copied from AWS RDS, row counts verified |
| Logical replication active | New rows on AWS RDS replicate to Scaleway in real time |
| Managed Redis running | `orderflow-redis` on `db-dev-s`, connection verified |
| OrderFlow instance running | `DEV1-M` in `fr-par-1`, health check passing |
| Load Balancer provisioned | `LB-S` forwarding port 80 → instance port 3000 |
| AWS stack still live | Production traffic unchanged — Scaleway is validated standby |

**At this point:** OrderFlow runs on both AWS and Scaleway. AWS is still serving production traffic. Scaleway is your validated standby with live database replication. Traffic shift happens when you are ready.

### Teardown (if pausing the lab)

To avoid costs while not actively working:

```bash
# Destroy compute and load balancer (keep databases — data is valuable)
terraform destroy \
  -target=scaleway_lb_frontend.http \
  -target=scaleway_lb_backend.app \
  -target=scaleway_lb.main \
  -target=scaleway_instance_server.app \
  -target=scaleway_instance_ip.app \
  -var="scw_access_key=$SCW_ACCESS_KEY" \
  -var="scw_secret_key=$SCW_SECRET_KEY" \
  -var="scw_project_id=$SCW_DEFAULT_PROJECT_ID" \
  -var="private_network_id=fr-par/b2c3d4e5-..." \
  -var="db_password=$DB_PASSWORD" \
  -var="database_url=..." \
  -var="redis_url=..." \
  -var="session_secret=$SESSION_SECRET" \
  -auto-approve
```

Saved cost: ~€0.18/h (instance €0.10 + LB €0.008 + IPs). Databases at €0.03/h each continue to hold your data.

---

[Back to main README](../README.md) | [Previous: Phase 1 — Scaleway Foundations](../phase-1-scaleway-foundations/README.md)
