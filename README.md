# Azure Labs

Hands-on Azure labs I am building to sharpen my cloud engineering skills. Each lab is a building block for a secure Azure landing zone.

## Labs

| # | Lab | Topics | Status |
|---|---|---|---|
| 1 | [Private Azure Storage](01-private-storage/) | Private endpoint, private DNS, managed identity, RBAC | Complete |
| 2 | [Hub and Spoke Networking](02-networking/) | Peering, route tables, NSGs, Linux router | Complete |
| 3 | Entra ID | PIM, MFA, Conditional Access | Planned |
| 4 | Azure DevOps | YAML pipeline, Bicep, workload identity federation | Planned |

## Principles

- Least privilege and identity-based access
- Private networking and secure defaults
- Tagging and cost control

## Later

Automate the landing zone with Terraform and GitHub Actions, using OIDC so no secrets are stored.
