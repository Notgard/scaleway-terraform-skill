---
name: scaleway-terraform-skill
description: Use when writing, reviewing, or debugging Terraform/OpenTofu configurations that target Scaleway resources - covers provider authentication, regions/zones, core resource patterns (Instance, Kapsule, VPC, RDB, Object Storage, IAM), remote state on Scaleway Object Storage, secrets handling, and Scaleway-specific pitfalls.
license: Apache-2.0
metadata:
  author: Mistral AI
  version: 1.0.0
---

# Scaleway Terraform Skill

Provider-specific guidance for the [Scaleway Terraform provider](https://registry.terraform.io/providers/scaleway/scaleway/latest/docs) (`scaleway/scaleway`). Use alongside general Terraform best practices.

## Response Contract

Every Scaleway Terraform response must include:

1. **Provider version & runtime** — `scaleway/scaleway` provider version (pin major, e.g. `~> 2.0`), Terraform/OpenTofu version floor.
2. **Region & zone** — every zonal resource needs a `zone` (e.g. `fr-par-1`); every regional resource needs a `region` (e.g. `fr-par`). State which one applies.
3. **Project scoping** — most Scaleway resources belong to a Project. Note whether `project_id` is set on the resource or inherited from the provider default.
4. **Credential path** — how auth is provided (env vars, shared config, or provider block). Never inline `secret_key` in committed code.
5. **Validation plan** — exact commands (`terraform fmt -check`, `terraform validate`, `terraform plan -out=tfplan`).
6. **Rollback notes** — for destructive changes, how to undo.

## When to Use This Skill

**Activate when:** creating or reviewing Terraform/OpenTofu configurations that manage Scaleway resources, setting up Scaleway remote state, configuring the Scaleway provider, debugging Scaleway-specific errors, or choosing between Scaleway resource types.

**Don't use for:** general HCL syntax, non-Scaleway providers, or Scaleway console/API questions unrelated to Terraform.

## Provider Configuration

### Required provider block

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    scaleway = {
      source  = "scaleway/scaleway"
      version = "~> 2.0"
    }
  }
}

provider "scaleway" {
  # Credentials resolved in this priority order:
  # 1. access_key / secret_key attributes (NOT recommended for VCS)
  # 2. SCW_ACCESS_KEY / SCW_SECRET_KEY environment variables
  # 3. Shared config file (~/.config/scw/config.yaml)
  zone            = "fr-par-1"        # default zone for zonal resources
  region          = "fr-par"          # default region for regional resources
  project_id      = "<PROJECT_ID>"    # default project (can be overridden per-resource)
}
```

### Authentication — three methods (priority order)

| Priority | Method | How |
|----------|--------|-----|
| 1 | Provider block attributes | `access_key` + `secret_key` inline — **avoid in committed code** |
| 2 | Environment variables | `SCW_ACCESS_KEY`, `SCW_SECRET_KEY`, `SCW_DEFAULT_PROJECT_ID`, `SCW_DEFAULT_REGION`, `SCW_DEFAULT_ZONE` |
| 3 | Shared config file | `~/.config/scw/config.yaml` (Linux/macOS) or `%USERPROFILE%\.config\scw\config.yaml` (Windows) |

**Recommended for CI/CD:** environment variables. **Recommended for local dev:** shared config file via `scw init`.

```bash
# Generate API keys in the Scaleway console: IAM > API Keys > Generate new API key
export SCW_ACCESS_KEY="SCWXXXXXXXXXXXXXXXXX"
export SCW_SECRET_KEY="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
export SCW_DEFAULT_PROJECT_ID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
export SCW_DEFAULT_REGION="fr-par"
export SCW_DEFAULT_ZONE="fr-par-1"
```

### Full provider argument reference

| Argument | Env var | Description |
|----------|---------|-------------|
| `access_key` | `SCW_ACCESS_KEY` | Scaleway access key |
| `secret_key` | `SCW_SECRET_KEY` | Scaleway secret key (sensitive) |
| `project_id` | `SCW_DEFAULT_PROJECT_ID` | Default project for resources |
| `organization_id` | `SCW_DEFAULT_ORGANIZATION_ID` | Default organization |
| `region` | `SCW_DEFAULT_REGION` | Default region (e.g. `fr-par`) |
| `zone` | `SCW_DEFAULT_ZONE` | Default zone (e.g. `fr-par-1`) |
| `profile` | `SCW_PROFILE` | Named profile in shared config file |
| `api_url` | `SCW_API_URL` | Custom API URL (default `https://api.scaleway.com`) |
| `insecure` | — | Skip TLS verification (testing only) |
| `user_agent` | — | Custom User-Agent suffix |

### Debugging

```bash
SCW_DEBUG=1 TF_LOG=DEBUG TF_LOG_PROVIDER=DEBUG terraform apply
```

## Regions & Zones

Scaleway resources are either **zonal** (tied to an Availability Zone like `fr-par-1`) or **regional** (tied to a Region like `fr-par`). Always know which applies to the resource you are creating.

| Region | Zones | Location |
|--------|-------|----------|
| `fr-par` | `fr-par-1`, `fr-par-2`, `fr-par-3` | Paris, France |
| `nl-ams` | `nl-ams-1`, `nl-ams-2`, `nl-ams-3` | Amsterdam, Netherlands |
| `pl-waw` | `pl-waw-1`, `pl-waw-2`, `pl-waw-3` | Warsaw, Poland |

Check [product availability by region](https://www.scaleway.com/en/docs/account/reference-content/products-availability/) before choosing a region — not all products are available everywhere.

**Rule:** set defaults on the provider (`region`, `zone`) and override per-resource only when needed. Most resources also accept `zone` or `region` as a resource-level argument.

## Core Resource Categories

### Compute — Instances

```hcl
resource "scaleway_instance_ip" "ip" {}

resource "scaleway_instance_server" "web" {
  name        = "web-server"
  type        = "DEV1-S"           # commercial type
  image       = "ubuntu_jammy"     # image label or UUID
  ip_id       = scaleway_instance_ip.ip.id
  tags        = ["env=prod", "app=web"]
  zone        = "fr-par-1"
  project_id  = var.project_id

  # Optional: cloud-init
  # user_data = {
  #   "cloud-init" = file("${path.module}/cloud-init.yml")
  # }

  # Optional: private network attachment
  # private_network {
  #   pn_id = scaleway_vpc_private_network.pn.id
  # }

  # Optional: additional block volumes
  # additional_volume_ids = [scaleway_block_volume.data.id]
}
```

Key arguments: `type` (commercial type like `DEV1-S`, `GP1-XS`), `image` (label like `ubuntu_jammy` or image UUID), `boot_type` (`local`/`bootscript`/`rescue`), `ip_id`, `security_group_id`, `private_network`, `user_data` (cloud-init), `tags`, `zone`, `project_id`.

Data source: `scaleway_instance_image` (find images by label/family), `scaleway_instance_server_type` (list commercial types), `scaleway_instance_server` (lookup existing server).

### Kubernetes — Kapsule

```hcl
resource "scaleway_k8s_cluster" "main" {
  name    = "production"
  version = "1.31.1"              # Kubernetes version
  cni     = "cilium"              # or "kuberouter"
  zone    = "fr-par-1"            # or region for regional clusters
  project_id = var.project_id

  autoscaling = true
  autohealing = true

  tags = ["env=prod"]
}

resource "scaleway_k8s_pool" "default" {
  cluster_id    = scaleway_k8s_cluster.main.id
  name          = "default-pool"
  node_type     = "DEV1-M"
  min_size      = 1
  max_size      = 5
  autoscaling   = true
  autohealing   = true
  zone          = "fr-par-1"
  project_id    = var.project_id
}
```

Key resources: `scaleway_k8s_cluster`, `scaleway_k8s_pool`, `scaleway_k8s_acl`. Data sources: `scaleway_k8s_version` (list available versions).

### Networking — VPC

```hcl
resource "scaleway_vpc" "main" {
  name       = "production-vpc"
  project_id = var.project_id
  tags       = ["env=prod"]
}

resource "scaleway_vpc_private_network" "pn" {
  name       = "private-net"
  vpc_id     = scaleway_vpc.main.id
  project_id = var.project_id
  # Optional: subnet
  # subnet {
  #   cidr_block = "172.16.0.0/22"
  # }
}

resource "scaleway_vpc_public_gateway" "gw" {
  name       = "nat-gateway"
  type       = "IPV4"             # or "IPV6"
  zone       = "fr-par-1"
  project_id = var.project_id
}

resource "scaleway_vpc_private_network" "pn" {
  # ... attach gateway to private network
}

resource "scaleway_vpc_public_gateway_pat_rule" "ssh" {
  gateway_id     = scaleway_vpc_public_gateway.gw.id
  private_network_id = scaleway_vpc_private_network.pn.id
  protocol       = "tcp"
  public_port    = 22
  private_ip     = scaleway_instance_server.web.private_ip
  private_port   = 22
  zone           = "fr-par-1"
  project_id     = var.project_id
}
```

Key resources: `scaleway_vpc`, `scaleway_vpc_private_network`, `scaleway_vpc_public_gateway`, `scaleway_vpc_public_gateway_pat_rule`, `scaleway_vpc_private_network` (for DHCP/routing). Data source: `scaleway_vpc`.

### Security Groups

```hcl
resource "scaleway_security_group" "web" {
  name                    = "web-sg"
  project_id              = var.project_id
  inbound_default_policy  = "drop"
  outbound_default_policy = "accept"
  stateful                = true
}

resource "scaleway_security_group_rule" "http_in" {
  security_group_id = scaleway_security_group.web.id
  action            = "accept"
  direction         = "inbound"
  ip_range          = "0.0.0.0/0"
  protocol          = "TCP"
  port              = 80
  zone              = "fr-par-1"
  project_id        = var.project_id
}
```

### Managed Databases — RDB

```hcl
resource "scaleway_rdb_instance" "main" {
  name           = "postgres-prod"
  node_type      = "db-dev-s"       # or db-gp-xs, etc.
  engine         = "PostgreSQL-15"
  is_ha_cluster  = true
  volume_size_in_gb = 10
  volume_type    = "bssd"          # block SSD
  zone           = "fr-par-1"
  project_id     = var.project_id
  tags           = ["env=prod"]
}

resource "scaleway_rdb_database" "app" {
  instance_id = scaleway_rdb_instance.main.id
  name        = "app_db"
  project_id  = var.project_id
}

resource "scaleway_rdb_acl" "allow_app" {
  instance_id = scaleway_rdb_instance.main.id
  acl_rules {
    ip          = scaleway_instance_server.web.private_ip
    description = "app server"
  }
  project_id = var.project_id
}
```

### Object Storage (S3-compatible)

```hcl
resource "scaleway_object_bucket" "data" {
  name     = "my-app-data-${var.environment}"
  region   = "fr-par"
  project_id = var.project_id
  # acl is deprecated — use scaleway_object_bucket_acl instead
  versioning {
    enabled = true
  }
}

resource "scaleway_object_bucket_acl" "data" {
  bucket = scaleway_object_bucket.data.id
  region = "fr-par"
  acl    = "private"   # or "public-read"
  project_id = var.project_id
}
```

Storage classes: `STANDARD`, `GLACIER` (not in all regions). S3 endpoints: `https://s3.fr-par.scw.cloud`, `https://s3.nl-ams.scw.cloud`, `https://s3.pl-waw.scw.cloud`.

### IAM

```hcl
resource "scaleway_iam_application" "ci" {
  name = "ci-deployer"
}

resource "scaleway_iam_api_key" "ci" {
  application_id = scaleway_iam_application.ci.id
  description    = "CI pipeline key"
  # secret_key is sensitive and stored in state — use ephemeral or secret manager
}

resource "scaleway_iam_policy" "ci_deploy" {
  name           = "ci-deploy"
  application_id = scaleway_iam_application.ci.id
  rules {
    project_id = var.project_id
    permission_set_names = ["InstancesFullAccess", "ObjectStorageFullAccess"]
  }
}
```

**Warning:** `scaleway_iam_api_key.secret_key` is stored in Terraform state. Prefer ephemeral resources (Terraform 1.10+) or Scaleway Secret Manager (`scaleway_secret`, `scaleway_secret_version`) to keep secrets out of state.

### Secret Manager

```hcl
resource "scaleway_secret" "db_password" {
  name        = "db-password"
  project_id  = var.project_id
  description = "Production DB password"
  protected   = true   # prevent accidental deletion
}

resource "scaleway_secret_version" "db_password_v1" {
  secret_id   = scaleway_secret.db_password.id
  data        = var.db_password   # sensitive variable
  project_id  = var.project_id
}
```

## Remote State on Scaleway Object Storage

Scaleway Object Storage is S3-compatible and works as a Terraform remote backend:

```hcl
terraform {
  backend "s3" {
    bucket                      = "my-terraform-state"
    key                         = "prod/terraform.tfstate"
    region                      = "fr-par"
    endpoint                    = "https://s3.fr-par.scw.cloud"
    skip_credentials_validation = true
    skip_metadata_api_check     = true
    skip_region_validation      = true
    skip_requesting_account_id  = true
    # For state locking, use a DynamoDB-compatible service or S3 native locking (Terraform 1.10+)
    use_lockfile                = true
  }
}
```

**Important:** Scaleway Object Storage does not provide a native DynamoDB-style locking mechanism. For Terraform >= 1.10, use `use_lockfile = true` (S3 native locking). For older versions, consider using Terraform Cloud/Enterprise or another locking mechanism. Without locking, concurrent applies risk state corruption.

Backend credentials via env vars:

```bash
export AWS_ACCESS_KEY_ID="SCWXXXXXXXXXXXXXXXXX"
export AWS_SECRET_ACCESS_KEY="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

## Secrets & Sensitive Data

- **Never commit** `secret_key`, `access_key`, or API keys to VCS.
- Use `sensitive = true` on variables holding secrets — this masks CLI output but the value still lands in state.
- For Terraform 1.11+, use `write_only` arguments where the provider supports them.
- Prefer Scaleway Secret Manager (`scaleway_secret` / `scaleway_secret_version`) for runtime secrets; reference via `data "scaleway_secret_version"` only when needed at plan time.
- Use `.gitignore` for `*.tfvars`, `*.tfstate`, `*.tfstate.backup`, `.terraform/`, `crash.log`.

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Forgetting `zone` on zonal resources → provider default or error | Set `zone` on provider or every zonal resource explicitly |
| `project_id` missing → resource created in wrong project | Set `project_id` on provider default + override per-resource |
| Object Storage bucket in wrong region → 404 on read | Match bucket `region` with provider/backend region |
| `scaleway_object_bucket.acl` deprecated | Use `scaleway_object_bucket_acl` resource instead |
| IAM API key secret in state | Use ephemeral resources or Secret Manager |
| State locking not configured on S3 backend | Use `use_lockfile = true` (TF 1.10+) or external lock |
| Image label changes between zones | Use image UUID or `data "scaleway_instance_image"` to resolve |
| Kapsule version not available in zone | Check `data "scaleway_k8s_version"` for valid versions per region |

## Validation Commands

```bash
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
# Apply only the reviewed artifact:
terraform apply tfplan
```

## Reference Links

- [Scaleway Provider Docs (Registry)](https://registry.terraform.io/providers/scaleway/scaleway/latest/docs)
- [Scaleway Provider Source (GitHub)](https://github.com/scaleway/terraform-provider-scaleway)
- [Regions & Zones Guide](https://registry.terraform.io/providers/scaleway/scaleway/latest/docs/guides/regions_and_zones)
- [Scaleway Terraform Quickstart](https://www.scaleway.com/en/docs/terraform/quickstart/)
- [Scaleway Object Storage Docs](https://www.scaleway.com/en/docs/object-storage/)
- [Product Availability by Region](https://www.scaleway.com/en/docs/account/reference-content/products-availability/)

## License

Apache License 2.0.
