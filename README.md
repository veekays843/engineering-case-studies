# Engineering case studies

Write-ups of software I have designed and built. The products are commercial, so their source code is private; each case study explains the problem, the architecture, the main engineering decisions and the outcome.

For code you can read and run, see [procurement-workflow](https://github.com/veekays843/procurement-workflow), a public Spring Boot slice of the procurement work described below.

| Case study | Domain | Stack | Highlights |
|---|---|---|---|
| [Procurement OS](procurement-os.md) | Procurement, finance controls | Java 21, Spring Boot, PostgreSQL, Keycloak, Next.js | 21-module modular monolith, tenant isolation with PostgreSQL row-level security, approval chains, three-way invoice matching |
| [Property OS](property-os.md) | Property and lease management | Laravel, Vue 3, TypeScript, PostgreSQL | Append-only ledger, oldest-first payment allocation, scheduled billing, continuous delivery |
| [Capped ATS](capped-ats.md) | Recruitment | Next.js, TypeScript, PostgreSQL | CV parsing, explainable weighted scoring, optional AI scoring with per-candidate fallback |
| [Capped (capstone)](capped-capstone.md) | Graduate job matching | Flutter, Flask, PostgreSQL | Rule-based matching with domain caps, skill-gap reports, employer isolation tests |

Diagrams are written in [Mermaid](https://mermaid.js.org/) and render directly on GitHub.

No client data, credentials or proprietary source code appear in these documents.
