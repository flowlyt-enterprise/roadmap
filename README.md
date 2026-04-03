# Flowlyt Roadmap

> **CI/CD Security Scanning — Product Roadmap & Feature Tracking**

This repository tracks the full product lifecycle of [Flowlyt](https://github.com/flowlyt-enterprise) — a SaaS platform that scans GitHub Actions and CI/CD workflow files for security vulnerabilities, misconfigurations, and supply chain risks.

---

## What is Flowlyt?

Flowlyt is a security scanning platform built for engineering teams that ship fast. It analyzes your CI/CD pipeline definitions — GitHub Actions workflows, scripts, and reusable actions — and surfaces issues before they reach production.

```
Developer pushes code
      ↓
Flowlyt scans the workflow files
      ↓
Findings appear in the dashboard
      ↓
Remediation guidance + one-click fixes
```

**Core components:**

| Component | Description |
|---|---|
| `flowlyt/` | Go CLI — the static analysis engine, outputs SARIF |
| `python-blackbox/` | FastAPI backend — multi-tenant API, scan orchestration |
| `frontend/` | Next.js SaaS UI — dashboard, scans, findings, settings |

---

## Project Board

**[→ View the Flowlyt Product Roadmap](https://github.com/orgs/flowlyt-enterprise/projects/2)**

The board is organized by **Status**:

| Status | Meaning |
|---|---|
| 🟢 **Done** | Shipped — live in production |
| 🔵 **Todo** | Planned — spec written, not yet started |
| 🟡 **In Progress** | Actively being built |
| 🔷 **In Review** | Built, in review/testing |

---

## Feature Areas

### Shipped ✅

Features already live in the platform:

| Area | Examples |
|---|---|
| **Authentication** | Clerk sign-in/sign-up, onboarding wizard, route protection |
| **Dashboard** | Threat score, KPI metrics, 30-day trends, top vulnerable repos |
| **Scans** | Repo/file/content scan modes, Go CLI engine, SARIF output, S3 reports |
| **Findings** | Advanced filtering, code context, CI/CD metadata, severity breakdown |
| **GitHub Integration** | App OAuth, token encryption/refresh, repo listing, webhook lifecycle |
| **Team Management** | Member invites, role management (Admin/Member), pending invites |
| **Infrastructure** | Multi-tenancy, Fernet encryption at rest, correlation IDs, structured logging |

### Planned 🗓️

Upcoming enhancements on the roadmap:

| Theme | Highlights | Target |
|---|---|---|
| **CI/CD & Workflow Security** | Auto-scan on PR, unapproved Actions detection, developer/AI profiling | Q2–Q4 2026 |
| **Threat Intelligence** | Threat feed integration (OSV/GitHub Advisory), imposter commit detection, PAT vetting | Q3 2026 |
| **AI-Powered Security** | AI remediation suggestions, one-click fixes, findings Q&A, Investigation Wizard | Q2–Q4 2026 |
| **Visibility & Integrations** | External endpoint inventory, Jira ticket integration | Q2 2026 |

---

## Issue Labels

Issues in this repo follow a consistent labelling scheme:

### Type
| Label | Meaning |
|---|---|
| `shipped` | Feature is live in production |

### Feature Area (Existing)
| Label | Color |
|---|---|
| `area: Authentication` | Lavender |
| `area: Dashboard` | Light blue |
| `area: Scans` | Light green |
| `area: Findings` | Light orange |
| `area: GitHub Integration` | Light red |
| `area: Team Management` | Light yellow |
| `area: Infrastructure` | Light grey |
| `area: Webhooks` | Pink |

### Theme (Planned)
| Label | Color |
|---|---|
| `theme: AI-Powered Security` | Purple |
| `theme: Threat Intelligence` | Red |
| `theme: CI/CD & Workflow Security` | Blue |
| `theme: Visibility & Integrations` | Green |

### Priority
`priority: High` · `priority: Medium` · `priority: Low`

### Effort
`effort: S` (days) · `effort: M` (1–2 weeks) · `effort: L` (3–4 weeks) · `effort: XL` (1+ months)

### Target Quarter
`Q1 2026` · `Q2 2026` · `Q3 2026` · `Q4 2026`

---

## Contributing

This is an internal roadmap repo for the Flowlyt team at `flowlyt-enterprise`.

- **Found a bug?** Open an issue in the relevant component repo.
- **Feature idea?** Open an issue here with a description and use case.
- **Want to work on something?** Comment on the relevant issue to claim it.

---

## Links

- [Product Roadmap Board](https://github.com/orgs/flowlyt-enterprise/projects/2)
- [Organization](https://github.com/flowlyt-enterprise)
