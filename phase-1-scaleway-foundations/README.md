# Phase 1 — Scaleway Foundations

> **Scaleway services introduced:** Project, Private Network, IAM (API keys), Terraform Scaleway provider | **Cost:** ~€0.14/day

---

## AWS → Scaleway concepts

| AWS (current) | Scaleway (target) | Notes |
|---|---|---|
| VPC | Private Network | Scaleway has no public/private subnet distinction — instances get a public IP by default plus a private IP via the Private Network |
| IAM roles + policies | Scaleway IAM Applications + API keys | One unified IAM system, managed policies instead of JSON documents |
| Terraform AWS provider | Terraform Scaleway provider (`scaleway/scaleway`) | Single provider, no OpenStack layer |
| AWS CLI | `scw` CLI | Single binary, same pattern — `scw <product> <resource> <action>` |

## The problem

Before you can migrate anything, you need a working Scaleway environment. Unlike AWS (which wraps everything behind a VPC), Scaleway gives instances a public IP by default. There are no NAT Gateways, no Internet Gateways to configure, and no public vs private subnet juggling. Getting this mental model right now prevents confusion in every subsequent phase — and explains immediately where the cost savings come from.

---

## Challenge 1 — Set up the Scaleway CLI

**Goal:** Install the `scw` CLI, authenticate, list available instance types in `fr-par`, and export the environment variables every subsequent tool will use.

### Step 1: Install the scw CLI

```bash
# macOS
brew install scaleway/tap/scaleway-cli

# Linux
curl -s https://raw.githubusercontent.com/scaleway/scaleway-cli/master/scripts/get.sh | sh

# Verify
scw version
```

Expected output:

```
Version    2.32.1
BuildDate  2026-03-14T10:22:05Z
GoVersion  go1.22.1
```

### Step 2: Initialize the CLI

```bash
scw init
```

The CLI runs an interactive wizard. Here is what to expect and how to answer:

```
Enter a valid secret-key or an email: <your-secret-key>
To improve this tool we rely on diagnostic and usage data.
Sending such data is optional and can be disabled at any time by running "scw config set send-telemetry=false".
Do you want to send usage statistics and diagnostics? (Y/n): n

To fully enjoy the Scaleway CLI we recommend you install autocomplete support in your shell.
Do you want to install autocomplete? (Y/n): Y

Do you want to use your current project as default? (Y/n): Y

Config saved to /Users/you/.config/scw/config.yaml
```

### Step 3: Verify authentication

```bash
scw account project list
```

Expected output:

```
ID                                    NAME          DESCRIPTION
a1b2c3d4-e5f6-7890-abcd-ef1234567890  default       My Scaleway project
```

Note the project ID — you will use it as `SCW_DEFAULT_PROJECT_ID`.

### Step 4: List available instance types in Paris

```bash
scw instance server-type list region=fr-par
```

Expected output (abbreviated):

```
NAME      HOURLY PRICE  MONTHLY PRICE  CPU  RAM    GPU  VOLUMES
DEV1-S    €0.06         €0.04          2    2 GB   0    Local NVMe
DEV1-M    €0.10         €0.07          3    4 GB   0    Local NVMe
DEV1-L    €0.18         €0.12          4    8 GB   0    Local NVMe
DEV1-XL   €0.35         €0.23          4    12 GB  0    Local NVMe
GP1-XS    €0.28         €0.19          4    16 GB  0    Local NVMe
GP1-S     €0.56         €0.37          8    32 GB  0    Local NVMe
GP1-M     €1.12         €0.75          16   64 GB  0    Local NVMe
```

For OrderFlow, you will use `DEV1-M` (3 vCPU, 4 GB) — enough headroom without overspending during the migration window.

### Step 5: Export environment variables

Add these to your shell profile (`~/.zshrc` or `~/.bashrc`):

```bash
export SCW_ACCESS_KEY=SCWXXXXXXXXXXXXXXXXX
export SCW_SECRET_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
export SCW_DEFAULT_PROJECT_ID=a1b2c3d4-e5f6-7890-abcd-ef1234567890
export SCW_DEFAULT_REGION=fr-par
export SCW_DEFAULT_ZONE=fr-par-1
```

Reload and verify:

```bash
source ~/.zshrc
scw config get
```

Expected output:

```
access-key        SCWXXXXXXXXXXXXXXXXX
secret-key        xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx (secret)
default-project-id a1b2c3d4-e5f6-7890-abcd-ef1234567890
default-region    fr-par
default-zone      fr-par-1
```

---

## Challenge 2 — Configure Terraform with the Scaleway provider

**Goal:** Write a Terraform configuration that authenticates with Scaleway, uses Scaleway Object Storage as a remote backend, and validates with `terraform init && terraform plan`.

### Step 1: Create the Terraform directory structure

```bash
mkdir -p phase-1-scaleway-foundations/terraform
cd phase-1-scaleway-foundations/terraform
```

### Step 2: Create the backend bucket

Before Terraform can store state remotely, the bucket must exist. Scaleway Object Storage is S3-compatible:

```bash
scw object bucket create name=orderflow-tfstate region=fr-par
```

Expected output:

```
Name              orderflow-tfstate
Region            fr-par
CreationDate      2026-04-22 10:15:32
```

### Step 3: Create `main.tf`

```hcl
terraform {
  required_version = ">= 1.6"

  required_providers {
    scaleway = {
      source  = "scaleway/scaleway"
      version = "~> 2.40"
    }
  }

  backend "s3" {
    # Scaleway Object Storage — fully S3-compatible
    bucket                      = "orderflow-tfstate"
    key                         = "phase-1/terraform.tfstate"
    region                      = "fr-par"
    endpoint                    = "https://s3.fr-par.scw.cloud"
    access_key                  = ""   # set via SCW_ACCESS_KEY env var
    secret_key                  = ""   # set via SCW_SECRET_KEY env var
    skip_credentials_validation = true
    skip_region_validation      = true
    skip_metadata_api_check     = true
    skip_requesting_account_id  = true
    force_path_style            = true
  }
}

provider "scaleway" {
  access_key = var.scw_access_key
  secret_key = var.scw_secret_key
  project_id = var.scw_project_id
  region     = var.region
  zone       = "${var.region}-1"
}
```

### Step 4: Create `variables.tf`

```hcl
variable "scw_access_key" {
  description = "Scaleway Access Key (SCWXXXXXXXXX)"
  type        = string
  sensitive   = true
}

variable "scw_secret_key" {
  description = "Scaleway Secret Key (UUID)"
  type        = string
  sensitive   = true
}

variable "scw_project_id" {
  description = "Scaleway Project ID (UUID)"
  type        = string
}

variable "region" {
  description = "Scaleway region"
  type        = string
  default     = "fr-par"
}
```

### Step 5: Initialize and plan

```bash
terraform init
```

Expected output:

```
Initializing the backend...

Successfully configured the backend "s3"!

Initializing provider plugins...
- Finding scaleway/scaleway versions matching "~> 2.40"...
- Installing scaleway/scaleway v2.41.0...
- Installed scaleway/scaleway v2.41.0 (signed by a HashiCorp partner, key ID...)

Terraform has been successfully initialized!
```

```bash
terraform plan -var="scw_access_key=$SCW_ACCESS_KEY" \
               -var="scw_secret_key=$SCW_SECRET_KEY" \
               -var="scw_project_id=$SCW_DEFAULT_PROJECT_ID"
```

Expected output:

```
No changes. Your infrastructure matches the configuration.
```

---

## Challenge 3 — Create the Private Network

**Goal:** Provision a Scaleway Private Network — the equivalent of an AWS VPC. Understand what is fundamentally different about Scaleway's network model before migrating production traffic.

### The key difference from AWS

```mermaid
graph TD
  subgraph AWS["AWS VPC"]
    IGW["Internet Gateway"] --> PublicSubnet["Public Subnet\n(10.0.1.0/24)"]
    PublicSubnet --> NATGW["NAT Gateway\n(~$45/month)"]
    NATGW --> PrivateSubnet["Private Subnet\n(10.0.2.0/24)"]
    PrivateSubnet --> RDS["RDS"]
    PrivateSubnet --> Cache["ElastiCache"]
    PublicSubnet --> ALB["ALB"]
    ALB --> EC2["EC2 (private IP only)"]
  end

  subgraph SCW["Scaleway"]
    Internet["Internet"] --> Instance["Instance\n(public IP direct)"]
    Instance --> PN["Private Network\n(10.0.0.0/24)"]
    PN --> MDB["Managed DB\n(PostgreSQL)"]
    PN --> MRD["Managed DB\n(Redis)"]
    Instance --> LB["Load Balancer\n(optional)"]
  end
```

On AWS, instances in private subnets have no public IP. Outbound internet traffic routes through a NAT Gateway — a managed service that costs ~$45/month before data transfer charges. Every instance in a private subnet pays this tax.

On Scaleway, every instance gets a public IPv4 by default (or IPv6 for free). The Private Network is an additional L2 network for low-latency private communication between your resources. There is no NAT Gateway concept — and no NAT Gateway bill.

### Step 1: Create `network.tf`

```hcl
resource "scaleway_vpc" "main" {
  name   = "orderflow-vpc"
  region = var.region
  tags   = ["orderflow", "production"]
}

resource "scaleway_vpc_private_network" "main" {
  name   = "orderflow-private"
  vpc_id = scaleway_vpc.main.id
  region = var.region
  tags   = ["orderflow", "production"]

  ipv4_subnet {
    subnet = "10.0.0.0/24"
  }
}

output "private_network_id" {
  value = scaleway_vpc_private_network.main.id
}
```

### Step 2: Apply

```bash
terraform apply -var="scw_access_key=$SCW_ACCESS_KEY" \
                -var="scw_secret_key=$SCW_SECRET_KEY" \
                -var="scw_project_id=$SCW_DEFAULT_PROJECT_ID" \
                -auto-approve
```

Expected output:

```
Terraform will perform the following actions:

  # scaleway_vpc.main will be created
  + resource "scaleway_vpc" "main" {
      + id     = (known after apply)
      + name   = "orderflow-vpc"
      + region = "fr-par"
    }

  # scaleway_vpc_private_network.main will be created
  + resource "scaleway_vpc_private_network" "main" {
      + id     = (known after apply)
      + name   = "orderflow-private"
      + vpc_id = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

scaleway_vpc.main: Creating...
scaleway_vpc.main: Creation complete after 2s [id=fr-par/a1b2c3d4-...]
scaleway_vpc_private_network.main: Creating...
scaleway_vpc_private_network.main: Creation complete after 3s [id=fr-par/b2c3d4e5-...]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:
private_network_id = "fr-par/b2c3d4e5-e6f7-8901-bcde-f12345678901"
```

### Step 3: Verify with the CLI

```bash
scw vpc private-network list region=fr-par
```

Expected output:

```
ID                                    NAME              REGION   VPC ID
b2c3d4e5-e6f7-8901-bcde-f12345678901  orderflow-private  fr-par  a1b2c3d4-...
```

---

## Challenge 4 — Configure Scaleway IAM for automation

**Goal:** Create a Scaleway IAM Application (the equivalent of an AWS IAM role for machine identities) with scoped permissions for Terraform and CI/CD pipelines.

### AWS IAM vs Scaleway IAM

| AWS concept | Scaleway equivalent | Key difference |
|---|---|---|
| IAM User | IAM User | Same concept |
| IAM Role | IAM Application | Applications are for machines/tokens, not humans |
| IAM Policy (JSON) | IAM Policy (managed) | Scaleway uses managed permission sets — no JSON documents to write |
| `sts:AssumeRole` | API key attached to Application | Simpler: generate a key, attach it to an Application |
| Cross-account roles | Organization IAM | Different model entirely |

### Step 1: Create an IAM Application in the console

In the Scaleway console:

1. Navigate to **IAM** → **Applications** → **Create application**
2. Name: `orderflow-terraform`
3. Description: `Terraform and CI/CD automation for OrderFlow migration`
4. Click **Create application**

### Step 2: Create an IAM Policy

1. Navigate to **IAM** → **Policies** → **Create policy**
2. Name: `orderflow-terraform-policy`
3. Select **Principal**: the `orderflow-terraform` application
4. Under **Rules**, add:
   - `InstancesFullAccess` — create/destroy compute instances
   - `RelationalDatabasesFullAccess` — manage Managed DB instances
   - `ObjectStorageFullAccess` — manage Object Storage buckets and objects
   - `LoadBalancersFullAccess` — manage Load Balancers
   - `VPCFullAccess` — manage VPCs and Private Networks

```
Rule 1: Project scope → InstancesFullAccess
Rule 2: Project scope → RelationalDatabasesFullAccess
Rule 3: Project scope → ObjectStorageFullAccess
Rule 4: Project scope → LoadBalancersFullAccess
Rule 5: Project scope → VPCFullAccess
```

5. Click **Create policy**

### Step 3: Generate an API key for the Application

1. Navigate to **IAM** → **Applications** → `orderflow-terraform`
2. Click **API keys** → **Generate API key**
3. Description: `terraform-ci`
4. Preferred project: `default`

Copy both the **Access Key** (`SCWXXXXXXXXX`) and the **Secret Key** (shown only once).

### Step 4: Store credentials for CI/CD

```bash
# For local use (add to .envrc or CI/CD secrets)
export TF_VAR_scw_access_key=SCWXXXXXXXXXXXXXXXXX
export TF_VAR_scw_secret_key=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
export TF_VAR_scw_project_id=a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Compare with AWS complexity:** An equivalent AWS setup requires writing a JSON trust policy, a JSON permission policy, configuring `sts:AssumeRole`, and managing session duration. Scaleway's managed permission sets get you to the same place in a UI with no JSON.

---

## Challenge 5 — Launch your first Scaleway instance

**Goal:** Boot a DEV1-S instance with the `scw` CLI, SSH in, observe the direct public IP model, then terminate it cleanly. This validates your credentials and gives you a feel for the CLI before Terraform takes over.

### Step 1: Create the instance

```bash
scw instance server create \
  type=DEV1-S \
  image=ubuntu_jammy \
  name=orderflow-test \
  zone=fr-par-1 \
  ip=new
```

Expected output:

```
ID             c3d4e5f6-f7a8-9012-cdef-123456789012
Name           orderflow-test
State          starting
PublicIP       51.15.xxx.xxx
PrivateIP      (assigned once attached to a Private Network)
Zone           fr-par-1
Type           DEV1-S
Image          Ubuntu 22.04 LTS (Jammy Jellyfish)
CreationDate   2026-04-22 10:32:17 +0000 UTC
```

### Step 2: Wait for the instance to be ready

```bash
scw instance server wait c3d4e5f6-f7a8-9012-cdef-123456789012
```

Expected output:

```
ID             c3d4e5f6-f7a8-9012-cdef-123456789012
Name           orderflow-test
State          running
PublicIP       51.15.xxx.xxx
Zone           fr-par-1
Type           DEV1-S
```

### Step 3: SSH into the instance

```bash
ssh root@51.15.xxx.xxx
```

Notice: you SSH directly to the public IP. There is no bastion host, no NAT Gateway, no VPC endpoint to traverse. The instance is directly reachable — which is why Security Groups matter.

```bash
# On the instance
ip addr show
```

Expected output:

```
1: lo: <LOOPBACK,UP,LOWER_UP> ...
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 10.xxx.xxx.xxx/24  # internal Scaleway network
    inet6 ...
3: ens4: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    # This interface appears when you attach a Private Network
```

The public IP routes directly. Contrast with AWS EC2 in a private subnet: the instance only has a private IP and depends on a NAT Gateway for all outbound traffic.

### Step 4: Observe the cost model

```bash
# The NAT Gateway you are NOT paying for:
echo "AWS NAT Gateway:         ~€0.045/hour = ~€1.08/day"
echo "AWS data processing fee: €0.045/GB"
echo ""
echo "Scaleway equivalent:     €0.00"
echo "Scaleway data egress:    €0.01/GB (after 75GB free/month)"
echo ""
echo "For a typical OrderFlow deployment (5GB/month outbound):"
echo "AWS NAT Gateway:  ~€33/month"
echo "Scaleway:         €0.00/month"
```

### Step 5: Terminate the instance cleanly

```bash
scw instance server terminate c3d4e5f6-f7a8-9012-cdef-123456789012 \
  with-ip=true \
  with-block=true
```

Expected output:

```
ID     c3d4e5f6-f7a8-9012-cdef-123456789012
State  stopping

# Wait a moment, then verify it is gone
scw instance server list zone=fr-par-1
```

Expected output:

```
No server found.
```

---

## Outcome

| Deliverable | Detail |
|---|---|
| Scaleway CLI authenticated | `scw` configured with API keys, region `fr-par`, zone `fr-par-1` |
| Terraform provider working | State stored in Scaleway Object Storage, plan/apply functional |
| Private Network provisioned | `orderflow-private` at `10.0.0.0/24` in `fr-par` |
| IAM Application created | `orderflow-terraform` with scoped permissions, no JSON required |
| Network model understood | Instances have direct public IPs — no NAT Gateway cost |
| First instance lifecycle | Created, SSH'd, and terminated cleanly |

Every subsequent phase deploys into the `orderflow-private` Private Network created here.

---

[Back to main README](../README.md) | [Previous: Phase 0 — AWS Audit](../phase-0-aws-audit/README.md) | [Next: Phase 2 — Lift and Shift](../phase-2-lift-and-shift/README.md)
