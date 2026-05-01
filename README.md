# PipelineOps

A production-style CI/CD pipeline using GitHub Actions and Terraform. This project demonstrates end-to-end infrastructure automation — from a code push to fully provisioned cloud resources — with environment promotion, secret management, and rollback support built in.

---

## What This Does

PipelineOps automates infrastructure deployment across **dev**, **staging**, and **prod** environments using Terraform as the provisioning layer and GitHub Actions as the orchestration engine. Every commit triggers a plan. Every merge to `main` triggers a controlled apply. No manual `terraform apply` in production.

---

## Pipeline Flow

```
Developer pushes code
        │
        ▼
┌───────────────────┐
│  GitHub Actions   │  ← Triggered on push / pull request
│  Workflow starts  │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Terraform Init   │  ← Pulls remote state from Azure Blob / S3
│  + Validate       │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Terraform Plan   │  ← Output posted as PR comment (on PRs)
│                   │
└────────┬──────────┘
         │
    Merge to main
         │
         ▼
┌───────────────────┐
│  Terraform Apply  │  ← Runs against target environment
│  (Dev → Staging   │
│   → Prod)         │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Post-deploy      │  ← Health check / smoke test scripts
│  Validation       │
└────────┬──────────┘
         │
    On failure
         │
         ▼
┌───────────────────┐
│  Rollback         │  ← Reverts to last known good state
└───────────────────┘
```

---

## Repository Structure

```
PipelineOps/
├── .github/
│   └── workflows/         # GitHub Actions workflow definitions
├── terraform/             # Terraform configuration files (HCL)
├── env/                   # Environment-specific variable files (dev, staging, prod)
├── scripts/               # Shell scripts for validation and rollback
├── architecture.md        # Architecture reference
└── README.md
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| CI/CD orchestration | GitHub Actions |
| Infrastructure as Code | Terraform (HCL) |
| Cloud target | Azure / AWS |
| State management | Remote backend (Azure Blob Storage / S3) |
| Secret handling | GitHub Actions Secrets + environment variables |
| Scripting | Bash |

---

## Environments

| Environment | Trigger | Purpose |
|---|---|---|
| `dev` | Push to feature branch | Development and testing |
| `staging` | PR to `main` | Pre-production validation |
| `prod` | Merge to `main` | Live infrastructure |

Each environment uses its own `.tfvars` file under `env/` and a separate Terraform workspace or state file to prevent cross-environment interference.

---

## Security Practices

- No credentials stored in code — all secrets managed via GitHub Actions Secrets
- Remote state with locking prevents concurrent apply conflicts
- Least-privilege service principal used for cloud authentication
- Plan output reviewed before any apply to `prod`

---

## How to Use

**Prerequisites:** Terraform CLI, cloud CLI (Azure CLI or AWS CLI), GitHub repository with Actions enabled.

1. Clone the repo and configure your cloud credentials as GitHub repository secrets
2. Push a branch — GitHub Actions will run `terraform plan` automatically
3. Open a PR — the plan output will appear as a comment
4. Merge to `main` — `terraform apply` runs against the target environment

---

## What I Learned

- How to structure Terraform for multi-environment deployments without duplicating code
- How to safely pass cloud credentials to GitHub Actions using OIDC (no long-lived secrets)
- How environment promotion works in a real CI/CD pipeline
- Rollback strategies when infrastructure apply fails mid-run

---

## Topics

`terraform` `github-actions` `cicd` `devops` `infrastructure-as-code` `azure` `automation` `bash`
