# Intentra — Agentic Infrastructure Orchestration Platform

> Agentic AI building reliable LLM infrastructure systems.

Intentra is a conceptual enterprise infrastructure automation platform that simplifies **Azure Landing Zone** provisioning. It explores how specialized AI agents can assist with infrastructure planning, Infrastructure as Code (IaC) generation, dependency analysis, security validation, and deployment orchestration, while humans keep ultimate control through governed approval gates.

| Infrastructure | Pipeline Stages | Terraform Modules | Governance |
|---|---|---|---|
| Hub & Spoke | 33 | 16 | Policy-Driven |

**Links:** [GitHub Repository](https://github.com/tripathicle/Intentra) · [LinkedIn](https://www.linkedin.com/in/tstripathi/)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Platform Capabilities](#2-platform-capabilities)
3. [Azure Architecture](#3-azure-architecture)
4. [End-to-End Request Flow](#4-end-to-end-request-flow)
5. [Database & Private Access Flow](#5-database--private-access-flow)
6. [Terraform Provisioning Flow](#6-terraform-provisioning-flow)
7. [33-Stage Governed CI/CD Pipeline](#7-33-stage-governed-cicd-pipeline)
8. [One-Click Deployment Vision](#8-one-click-deployment-vision)
9. [Implementation Status & Roadmap](#9-implementation-status--roadmap)
10. [Author & License](#10-author--license)

---

## 1. Overview

Intentra is not just a Terraform repository. It is a platform where **AI agents collaborate with platform engineers** to plan, validate, and deploy infrastructure, with humans in control through governed approval gates.

### Core Design Pillars

| Pillar | What It Means |
|---|---|
| **Polyrepo Architecture** | Independent module lifecycle management across multiple repositories |
| **Agentic AI Workflows** | Specialized AI agents assist with planning, generation, validation, and orchestration |
| **Multi-Environment Support** | Dev, stage, and prod deployed via parameterized pipelines |
| **Secure Remote State** | Terraform state stored in Azure Storage with locking and encryption |
| **Approval-Controlled Deployment** | Human-in-the-loop gates at critical stages |
| **Infrastructure Governance** | Policy-as-code, tagging standards, and naming conventions enforced automatically |

---

## 2. Platform Capabilities

```mermaid
flowchart TB
    Intentra(("Intentra<br/>Platform"))

    subgraph Infra["Infrastructure"]
        HS["Hub-Spoke Architecture"]
        PE["Private Endpoints"]
        WAF["WAF-protected Ingress"]
        BAST["Bastion Admin"]
    end

    subgraph IaC["Infrastructure as Code"]
        MOD["16 Terraform Modules"]
        POLY["Polyrepo Architecture"]
        STATE["Remote State Management"]
    end

    subgraph CICD["CI/CD Automation"]
        AZDO["Azure DevOps Pipelines"]
        SCAN["Security Scanning"]
        POLICY["Policy Validation"]
        APPROVE["Approval Gates"]
    end

    subgraph AI["Agentic AI"]
        PLAN["AI-assisted Planning"]
        GEN["IaC Generation"]
        DEP["Dependency Analysis"]
        SEC["Security Validation"]
    end

    Intentra ==> Infra
    Intentra ==> IaC
    Intentra ==> CICD
    Intentra ==> AI
```

| Capability | Description |
|---|---|
| **Enterprise Azure Hub-and-Spoke** | Production-grade network isolation with shared services in the Hub and workloads in the Spoke |
| **Modular Versioned Terraform** | 16 reusable modules, each independently versioned and consumable |
| **Polyrepo Architecture** | Modules live in separate repositories for independent lifecycle management |
| **Multi-Environment Deployment** | Dev, stage, and prod deployed from the same modules with different configuration |
| **Azure DevOps CI/CD** | 33-stage pipeline with parallel jobs, approval gates, and artifact reuse |
| **Security Scanning** | Checkov, tfsec, Trivy, Gitleaks, and TruffleHog integrated into the pipeline |
| **Policy Validation** | OPA, Conftest, and Azure Policy enforce governance at pipeline stages |
| **AI-Assisted Planning** | Agents assist with architecture decisions and configuration generation |
| **Approval-Controlled Workflows** | Human-in-the-loop approval gates at PR review and risk acceptance |
| **Secure Remote State** | Terraform state in Azure Storage with locking, encryption, and RBAC |

---

## 3. Azure Architecture

### High-Level Topology

```mermaid
flowchart TB
    Internet(("INTERNET<br/>HTTP :80"))

    subgraph SPOKE["SPOKE VNet · 10.20.0.0/16"]
        direction TB

        subgraph AGW_SUB["appgw-subnet · 10.20.0.0/24"]
            AGW["Application Gateway WAF_v2<br/>OWASP 3.2 · Prevention Mode<br/>Listener :80 (HTTP, dev only)<br/>Path routing: / and /api/*"]
        end

        subgraph FE_SUB["frontend-subnet · 10.20.1.0/24 · NSG"]
            direction LR
            FE1["vm-fe-01<br/>10.20.1.4<br/>Nginx :80"]
            FE2["vm-fe-02<br/>10.20.1.5<br/>Nginx :80"]
        end

        ILB["Internal Load Balancer<br/>10.20.2.10<br/>TCP :8080 · /health probe"]

        subgraph BE_SUB["backend-subnet · 10.20.2.0/24 · NSG"]
            direction LR
            BE1["vm-be-01<br/>10.20.2.4<br/>:8080"]
            BE2["vm-be-02<br/>10.20.2.5<br/>:8080"]
        end

        subgraph PE_SUB["private-endpoint-subnet · 10.20.3.0/24 · NSG"]
            direction LR
            PE_SQL["pe-sql :1433"]
            PE_PG["pe-postgresql :5432"]
            PE_KV["pe-kv :443"]
            PE_BLOB["pe-blob :443"]
        end
    end

    SQL[("Azure SQL Server<br/>intentra-sqldb-monolith<br/>Public Access: DISABLED")]
    PG[("PostgreSQL Flexible<br/>intentra-appdb<br/>Public Access: DISABLED")]
    KV[("Key Vault<br/>intentra-kv<br/>Public Access: DISABLED")]
    SA[("Storage Account<br/>intentrastorage<br/>Public Access: DISABLED")]

    subgraph HUB["HUB VNet · 10.10.0.0/16"]
        direction TB
        subgraph BASTION_SUB["AzureBastionSubnet · 10.10.0.0/24"]
            BASTION["Azure Bastion<br/>bas-intentra-dev<br/>Private admin access"]
        end
        subgraph ADMIN_SUB["admin-subnet · 10.10.2.0/24"]
            ADMIN["Reserved for future"]
        end
    end

    Internet ==>|"HTTP :80"| AGW
    AGW ==>|"/ :80"| FE1
    AGW ==>|"/ :80"| FE2
    AGW ==>|"/api/* :8080"| ILB
    ILB ==> BE1
    ILB ==> BE2
    BE1 ==> PE_SQL
    BE2 ==> PE_SQL
    BE1 ==> PE_PG
    BE2 ==> PE_PG
    BE1 ==> PE_KV
    BE2 ==> PE_KV
    PE_SQL ==>|"Private Link"| SQL
    PE_PG ==>|"Private Link"| PG
    PE_KV ==>|"Private Link"| KV
    PE_BLOB ==>|"Private Link"| SA
    BASTION -.->|"Admin Access"| FE1
    BASTION -.->|"Admin Access"| BE1
    HUB <==>|"VNet Peering"| SPOKE
```

> **Independent database connections:** Backend-01 and Backend-02 each access the SQL, PostgreSQL, and Key Vault Private Endpoints independently. Private Endpoints are shared connectivity targets, not network hops between the backend VMs.

### Network Addressing

| Network / Subnet | CIDR | Contents |
|---|---|---|
| **Hub VNet** | `10.10.0.0/16` | Shared services |
| `AzureBastionSubnet` | `10.10.0.0/24` | Azure Bastion (`bas-intentra-dev`) |
| `admin-subnet` | `10.10.2.0/24` | Reserved for future use |
| **Spoke VNet** | `10.20.0.0/16` | Workloads |
| `appgw-subnet` | `10.20.0.0/24` | Application Gateway WAF_v2 |
| `frontend-subnet` | `10.20.1.0/24` | `vm-fe-01` (10.20.1.4), `vm-fe-02` (10.20.1.5), NSG |
| `backend-subnet` | `10.20.2.0/24` | `vm-be-01` (10.20.2.4), `vm-be-02` (10.20.2.5), Internal LB (10.20.2.10), NSG |
| `private-endpoint-subnet` | `10.20.3.0/24` | PEs for SQL, PostgreSQL, Key Vault, Blob; NSG |

### Three-Tier Application Model

| Tier | Components | Subnet | Port | Purpose |
|---|---|---|---|---|
| **Presentation** | App Gateway WAF_v2 + FE VMs (Nginx) | appgw-subnet, frontend-subnet | 80 | Serves UI, WAF protection |
| **Application** | Internal LB + BE VMs | backend-subnet | 8080 | Business logic / API |
| **Data** | SQL + PostgreSQL + Key Vault + Storage via Private Endpoints | private-endpoint-subnet | 1433 / 5432 / 443 | Persistent data, secrets, blobs |

---

## 4. End-to-End Request Flow

```mermaid
flowchart TB
    User(("INTERNET USER"))
    AGW["Application Gateway WAF_v2<br/>HTTP :80 · OWASP 3.2 · Prevention"]

    subgraph Routing["Path-based routing"]
        direction LR
        Route1["/<br/>Default route"]
        Route2["/api/*<br/>API path rule"]
    end

    FE_POOL["Frontend Pool<br/>10.20.1.4 / .5<br/>Nginx :80"]
    ILB["Internal Load Balancer<br/>10.20.2.10 · TCP :8080"]
    BE_POOL["Backend Pool<br/>10.20.2.4 / .5 · :8080"]

    PE_SQL["SQL PE :1433"]
    PE_PG["PostgreSQL PE :5432"]
    SQL[("Azure SQL<br/>intentra-sqldb-monolith")]
    PG[("PostgreSQL<br/>intentra-appdb")]

    User ==>|"HTTP :80"| AGW
    AGW ==> Routing
    Route1 ==>|"/"| FE_POOL
    Route2 ==>|"/api/*"| ILB
    ILB ==> BE_POOL
    BE_POOL ==> PE_SQL
    BE_POOL ==> PE_PG
    PE_SQL ==> SQL
    PE_PG ==> PG
```

> **Current implementation note:** The backend VM `custom_data` script currently only installs `curl` and creates `/opt/backend/health.sh`. It does **not** start an HTTP server on port 8080. A real HTTP API must be deployed on the backend VMs before the `/api/todos` flow works end to end.

---

## 5. Database & Private Access Flow

```mermaid
flowchart LR
    BE1["Backend VM 01<br/>10.20.2.4"]
    BE2["Backend VM 02<br/>10.20.2.5"]

    PE_SQL["SQL PE :1433"]
    PE_PG["PostgreSQL PE :5432"]
    PE_KV["Key Vault PE :443"]
    PE_BLOB["Storage Blob PE :443"]

    SQL[("Azure SQL<br/>intentra-sqldb")]
    PG[("PostgreSQL<br/>intentra-appdb")]
    KV[("Key Vault<br/>intentra-kv")]
    SA[("Storage<br/>intentrastorage")]

    DNS["Private DNS Zones"]

    BE1 --> PE_SQL
    BE1 --> PE_PG
    BE1 --> PE_KV
    BE2 --> PE_SQL
    BE2 --> PE_PG
    BE2 --> PE_KV
    PE_SQL --> SQL
    PE_PG --> PG
    PE_KV --> KV
    PE_BLOB --> SA
    SQL -.->|"DNS"| DNS
    PG -.->|"DNS"| DNS
    KV -.->|"DNS"| DNS
    SA -.->|"DNS"| DNS
```

| Connection | Path | Port | Private DNS Zone |
|---|---|---|---|
| **SQL** | Backend VM → SQL PE → Azure SQL | 1433 | `privatelink.database.windows.net` |
| **PostgreSQL** | Backend VM → PostgreSQL PE → PostgreSQL | 5432 | `privatelink.postgres.database.azure.com` |
| **Key Vault** | Backend VM → Key Vault PE → Key Vault | 443 | `privatelink.vaultcore.azure.net` |
| **Storage** | Azure SQL → Storage Blob PE → Storage Account | 443 | `privatelink.blob.core.windows.net` |

---

## 6. Terraform Provisioning Flow

`terraform apply` reads `terraform.tfvars` / `variables.tf` and `locals.tf`, then builds the resources in dependency order, starting from the resource group.

```mermaid
flowchart TB
    APPLY(["terraform apply"])
    INPUTS["terraform.tfvars<br/>variables.tf"]
    LOCALS["locals.tf<br/>computed values"]

    RG["module.resource_group"]
    SA["module.storage_account"]
    VNET["module.vnet"]
    SUBNET["module.subnet"]
    PEER["module.vnet_peering"]
    PIP["module.public_ip"]
    NSG["module.nsg"]
    NSGA["module.nsg_association"]
    LB["module.lb"]
    NIC["module.nic"]
    VM["module.vm"]
    GW["module.gateway"]
    BAS["module.bastion"]
    SQL["module.sql"]
    PG["module.postgresql"]
    PA["module.private_access"]
    KV["module.key_vault"]
    MON["module.monitoring"]

    APPLY ==> INPUTS
    APPLY ==> LOCALS
    INPUTS ==> RG
    LOCALS ==> PA
    RG ==> SA
    RG ==> VNET
    RG ==> PIP
    RG ==> NSG
    RG ==> SQL
    RG ==> PG
    RG ==> KV
    RG ==> MON
    VNET ==> SUBNET
    VNET ==> PEER
    VNET ==> PA
    SUBNET ==> NSGA
    SUBNET ==> LB
    SUBNET ==> GW
    SUBNET ==> BAS
    SUBNET ==> NIC
    SUBNET ==> PA
    NSG ==> NSGA
    LB ==> NIC
    NIC ==> VM
    SQL ==> PA
    PG ==> PA
    KV ==> PA
```

---

## 7. 33-Stage Governed CI/CD Pipeline

Intentra uses a **trunk-based branching strategy**:

- `main`: always deployable, protected branch
- `feature/*`: short-lived, PR-driven, deleted on merge

The pipeline spans **three phases** with 33 stages, covering quality, security, cost, and governance before anything reaches production. Stages marked ✋ are manual approval gates.

### Phase 1 — Pre-Pipeline

Change intent is established before any code is written.

| # | Stage | Tool |
|---|---|---|
| 00 | Change Request | Jira / ServiceNow |
| 01 | Architecture Review | Confluence / ARB |
| 02 | Cost Estimate | Infracost |
| 03 | Development | Git + VS Code |

### Phase 2 — CI Pipeline (Pull Request, 18 stages)

Nothing merges without passing all checks.

| # | Stage | Tool |
|---|---|---|
| 04 | Checkout | GitHub Actions |
| 05 | Toolchain | tfswitch |
| 06 | Format | `terraform fmt` |
| 07 | Init | `terraform init` |
| 08 | Validate | `terraform validate` |
| 09 | Lint | TFLint |
| 10 | Unit Test | Terratest |
| 11 | IaC Scan | Checkov / Trivy |
| 12 | Secrets | Gitleaks |
| 13 | Supply Chain | Dependabot |
| 14 | Policy | OPA / Sentinel |
| 15 | Compliance | Defender |
| 16 | Naming / Tags | OPA / Conftest |
| 17 | Cost Check | Infracost |
| 18 | Plan | `terraform plan` |
| 19 | Blast Radius | plan JSON |
| 20 | Test Env | deploy test |
| 21 | PR Review ✋ | CODEOWNERS |

### Phase 3 — CD Pipeline (Post-Merge, 12 stages)

Every commit to `main` triggers this flow, ending in a verified production deployment.

| # | Stage | Tool |
|---|---|---|
| 22 | Trunk Checkout | fresh clone |
| 23 | Final Plan | prod plan |
| 24 | Consistency | plan match |
| 25 | Policy Gate | Azure Policy |
| 26 | Risk Approval ✋ | 2 approvers |
| 27 | Cloud Auth | OIDC / Managed Identity |
| 28 | Apply | `terraform apply` |
| 29 | Infra Verify | RG + state |
| 30 | Post Sec Check | Defender |
| 31 | Net Test | DNS / ports |
| 32 | Monitoring | Azure Monitor + Log Analytics |
| 33 | Smoke Test | curl / Newman |

### Pipeline Architecture

```mermaid
flowchart TB
    subgraph PRE["Phase 1 — Pre-Pipeline"]
        CR["00 · Change Request"] --> AR["01 · Architecture Review"] --> CE["02 · Cost Estimate"] --> DV["03 · Development"]
    end

    subgraph CI["Phase 2 — CI Pipeline (PR) · 18 Stages"]
        direction TB
        CO["04 · Checkout"] --> TC["05 · Toolchain"] --> FMT["06 · Format"] --> INIT["07 · Init"] --> VAL["08 · Validate"] --> LNT["09 · Lint"]
        LNT --> UT["10 · Unit Test"] --> IAS["11 · IaC Scan"] --> SEC["12 · Secrets"] --> SC["13 · Supply Chain"] --> POL["14 · Policy"] --> CMP["15 · Compliance"]
        CMP --> TAG["16 · Naming / Tags"] --> CST["17 · Cost Check"] --> PLN["18 · Plan"] --> BLR["19 · Blast Radius"] --> TE["20 · Test Env"] --> PR["21 · PR Review ✋"]
    end

    subgraph CD["Phase 3 — CD Pipeline (Post-Merge) · 12 Stages"]
        direction TB
        TCO["22 · Trunk Checkout"] --> FP["23 · Final Plan"] --> CONS["24 · Consistency"] --> POLG["25 · Policy Gate"] --> RA["26 · Risk Approval ✋"] --> AUTH["27 · Cloud Auth"]
        AUTH --> APL["28 · Apply"] --> IVF["29 · Infra Verify"] --> PSC["30 · Post Sec Check"] --> NET["31 · Net Test"] --> MON["32 · Monitoring"] --> SMK["33 · Smoke Test"]
    end

    PRE --> CI --> CD
```

---

## 8. One-Click Deployment Vision

**Goal: one pipeline, three environments, zero manual work.** The pipeline is designed to become a runtime-configurable platform. A single execution can:

- **Deploy to all three environments** (dev, stage, prod) in parallel, each with its own agent
- **Auto-install missing tools** in the pipeline environment using cached artifacts (no repeated `terraform init`)
- **Toggle scans on/off** via checkboxes at runtime, so only selected scans run
- **Toggle manual approvals**: include or skip approval gates per run (production approval stays mandatory)
- **Store plan artifacts** and apply them in parallel jobs
- **Wake agents on demand** and let them sleep when idle
- **Use fully parameterized YAML templates** with no hardcoded values

```mermaid
flowchart TB
    User(("Platform Engineer"))
    UI["Pipeline UI<br/>Environment (dev/stage/prod)<br/>Scan tool checkboxes<br/>Manual approval toggle<br/>Deployment targets"]
    Orchestrator["Orchestrator Job<br/>Parse inputs · Plan execution graph<br/>Cache tool binaries · Prepare agents"]

    subgraph Dev["DEV Environment"]
        DevPlan["Plan"] --> DevScan["Scan"] --> DevAppr["Manual Gate<br/>(if selected)"] --> DevApply["Apply"] --> DevVerify["Verify"]
    end

    subgraph Stage["STAGE Environment"]
        StagePlan["Plan"] --> StageScan["Scan"] --> StageAppr["Manual Gate<br/>(if selected)"] --> StageApply["Apply"] --> StageVerify["Verify"]
    end

    subgraph Prod["PROD Environment"]
        ProdPlan["Plan"] --> ProdScan["Scan"] --> ProdAppr["Manual Gate<br/>(MANDATORY)"] --> ProdApply["Apply"] --> ProdVerify["Verify"]
    end

    Result["Consolidated Report<br/>Per-env results · Scan outputs<br/>Apply logs · Verification status"]
    Sleep["Agents Sleep"]

    User ==> UI ==> Orchestrator
    Orchestrator ==>|"Parallel"| Dev
    Orchestrator ==>|"Parallel"| Stage
    Orchestrator ==>|"Parallel"| Prod
    Dev ==> Result
    Stage ==> Result
    Prod ==> Result
    Result ==> Sleep
```

---

## 9. Implementation Status & Roadmap

### Component Status

| Component | Status | Notes |
|---|---|---|
| Hub-Spoke Topology | ✅ Implemented | Hub + Spoke with VNet peering |
| Application Gateway | ✅ Configured | HTTP listener, WAF policy, path routing |
| Frontend VMs | ✅ Configured | Nginx + static HTML page working |
| Backend API Server | ❌ Missing | No HTTP server on :8080 |
| Internal Load Balancer | ⚠️ Configured | Probe configured; backend health depends on API |
| SQL / PostgreSQL | ⚠️ Provisioned | Private connectivity intended; application must use FQDNs |
| Key Vault | ⚠️ Provisioned | Vault + PE configured; no secrets stored yet |
| Managed Identity → Key Vault | ❌ Missing | No Key Vault Secrets User role assigned |
| Bastion → VM SSH NSG | ❌ Missing | NSG rule not added yet |
| Storage | ✅ Configured | Private blob access + SQL VA container |
| Monitoring | ⚠️ Foundation | Log Analytics + App Insights exist; diagnostics pending |
| Pipeline | ⚠️ Foundation | 33 stages defined; one-click parameterization in progress |

### Roadmap Priorities

| Priority | Item | Impact |
|---|---|---|
| **P0** | Deploy real HTTP API on backend VMs | Makes `/api/todos` functional |
| **P0** | Add Bastion → VM SSH NSG rule | Enables admin access |
| **P0** | Store DB credentials in Key Vault | Removes plain-text secrets |
| **P0** | Assign Key Vault Secrets User role to VM managed identities | Enables secret access |
| **P1** | Add Key Vault Private Endpoint | Private secret access |
| **P1** | Add diagnostic settings for all resources | Observability |
| **P1** | Implement one-click pipeline parameterization | Runtime flexibility |
| **P2** | Enable HTTPS listener | Production-ready ingress |
| **P2** | Add alert rules + Action Groups | Proactive monitoring |
| **P2** | Implement parallel environment deployment | Faster deployments |
| **P3** | Add Azure Firewall in Hub | Centralized egress |
| **P3** | Multi-region DR | Disaster recovery |

### Bottom Line

Intentra's infrastructure routing design is correct and its modular Terraform foundation is strong. The next essential steps are:

1. Deploy a real HTTP API on the backend VMs
2. Wire database and Key Vault calls into the application
3. Complete the one-click pipeline parameterization
4. Add the remaining security controls (NSG rules, role assignments)

---

## 10. Author & License

**Created by Shubham Tripathi**, creator of Intentra, built for enterprise-scale infrastructure.

- GitHub: [tripathicle/Intentra](https://github.com/tripathicle/Intentra)
- LinkedIn: [tstripathi](https://www.linkedin.com/in/tstripathi/)

© 2024 Shubham Tripathi. All rights reserved.
