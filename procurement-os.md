# Procurement OS

**A multi-tenant procurement platform that runs an organisation's purchasing from request to payment.**

Java 21 · Spring Boot 3.4 · PostgreSQL · Flyway · Keycloak · Next.js · Docker

Role: sole designer and developer · Status: deployed, onboarding pilot organisations · Source: private (commercial product). A public, simplified slice of the requisition-to-purchase-order flow is in [procurement-workflow](https://github.com/veekays843/procurement-workflow).

---

## 1. Business problem

Schools, NGOs and mid-sized companies in Zimbabwe often run procurement on paper forms, email and WhatsApp:

- Purchase requests are filled in by hand and walked between offices for signatures.
- Approvals happen in chat threads, so there is no record of who approved what, at which amount.
- Suppliers are invited to quote informally; bids are compared in spreadsheets.
- Invoices are paid without checking them against what was ordered and what was delivered, which leads to duplicate or unmatched payments.
- Donor-funded organisations struggle at audit time because the trail is incomplete.

## 2. Solution

One platform covering the whole purchasing cycle, with every step recorded and every control configurable per organisation.

```mermaid
flowchart LR
    R[Requisition] --> A{Approval chain}
    A -- approved --> Q[RFQ to vendors]
    A -- returned --> R
    Q --> B[Vendor bids]
    B --> E[Evaluation and award]
    E --> PO[Purchase order]
    PO --> GR[Goods receipt]
    GR --> I[Invoice]
    I --> M{Three-way match:<br/>PO · receipt · invoice}
    M -- matched --> P[Payment]
    M -- exception --> X[Dispute or audited override]
```

Main capabilities:

- **Requisitions** with line items, cost centres and budget checks.
- **Multi-level approval chains** configured by each organisation (by amount, department or document type), with escalation and return-for-changes.
- **RFQs and a vendor portal**: officers invite suppliers, including ones not yet on the platform; vendors sign in and price every line.
- **Bid comparison** across vendors and lines, then award.
- **Purchase orders and goods receipts**, with payments capped at the value actually received.
- **Invoices with three-way matching** against the PO and receipt, within a tenant-set price tolerance; exceptions go to dispute or to an audited override.
- **Finance controls**: general-ledger coding, cost-centre budgets per fiscal year, a finance review step.
- **Reporting**: 22 reports (registers, ageing, savings, approval turnaround, control overrides) exportable to CSV, Excel and PDF.
- **Feature switches**: each organisation turns modules on or off without code changes.

## 3. Architecture

A **modular monolith**: one deployable Spring Boot application made of 21 Gradle modules with strict boundaries. For a one-person team this keeps operations simple (one service, one database) while the module boundaries keep the code ready to split later if load or team size demands it.

```mermaid
flowchart TB
    UI[Next.js front end<br/>tenant console · vendor portal · system console]
    KC[Keycloak<br/>identity and sign-in]
    subgraph APP[Spring Boot application]
        direction TB
        subgraph MOD[Business modules]
            REQ[requisition] --- APR[approval] --- RFQ[rfq] --- BID[bid]
            PUR[purchasing] --- INV[invoicing] --- FIN[finance] --- PAY[payment]
            VEN[vendor] --- ORG[organization] --- RBAC[rbac] --- REP[reporting]
        end
        SK[shared-kernel<br/>tenancy · audit · errors · upload policy]
        MOD --> SK
    end
    DB[(PostgreSQL<br/>row-level security)]
    MQ[[RabbitMQ<br/>notifications]]
    UI -->|REST + JWT| APP
    UI --> KC
    APP -->|validates tokens| KC
    APP --> DB
    APP --> MQ
```

Inside every module the same four layers apply, and dependencies point inwards only:

```mermaid
flowchart LR
    P[presentation<br/>REST controllers, DTOs] --> A[application<br/>use-case services]
    A --> D[domain<br/>entities, rules, repository interfaces]
    I[infrastructure<br/>JPA, email, storage] --> D
```

- The **domain** layer has no Spring or JPA imports. Business rules, such as which status transitions an RFQ allows, live in plain Java.
- **Repositories** are interfaces in the domain layer, implemented with JPA in infrastructure. Services depend on the interface only.
- **Modules talk through ports**, for example the payment module asks the invoicing module through an `InvoicePaymentPort`, never by reaching into its tables.
- **Logging and auditing are declarative**: `@Loggable` and `@Auditable` annotations, handled by aspects, so no service can forget them.

## 4. Engineering decisions

| Decision | Why | Trade-off |
|---|---|---|
| Modular monolith instead of microservices | One person operates it; module boundaries keep a later split possible | Modules share one database, so boundaries are enforced by convention and review |
| **Tenant isolation in PostgreSQL row-level security** | A missed `WHERE organization_id = …` in code cannot leak another organisation's data; the database refuses the read | Every table needs a policy in the same migration that creates it; a test checks every migration for this |
| Application connects as a non-superuser role | Row-level security does not apply to superusers, so the app must never be one | Cross-tenant jobs (onboarding, audit) need an explicit, narrow bypass path |
| Keycloak for identity | Standards-based OAuth2/OIDC, password reset, email verification and vendor self-service without writing auth code | One more service to run and upgrade |
| Flyway migrations, never manual schema edits | Every environment's schema is reproducible from version control | Migrations must be written carefully; they are never edited once released |
| Uploads validated by file content, not name | A renamed executable cannot pass as a PDF | Only PDF, PNG and JPEG are accepted |
| Startup guard in production | The application refuses to start with blank or development secrets | Deployments fail fast if configuration is incomplete, by design |

## 5. Quality and operations

- **138 unit tests** across the modules, run in GitHub Actions with a secret scanner on every pull request and every push to main.
- **Database migrations** checked by a test that rejects any new table without a row-level security policy.
- **Docker Compose** deployment on a Linux VPS, with the management endpoints off the public port, rate limits on sign-up and sign-in, and email verification for self sign-up.
- **Backups** verified by a restore drill, not just scheduled.

## 6. Outcome

- Requisition-to-payment flow, vendor portal, three-way matching, finance controls and reporting are implemented and deployed.
- Onboarding pilot organisations; no paying customers yet.
- Next: automated deployment pipeline, integration tests against a real database for the persistence layer, and a full end-to-end test pass.

## 7. What I learned

- Putting tenant isolation in the database removed a whole class of bugs I would otherwise have had to catch in review.
- Writing a decision record before each phase made it far easier to change direction later, because I knew why each choice had been made.
- A modular monolith gives most of the clarity of microservices at a fraction of the operating cost for a small team.

*Built with the help of AI coding agents. I designed the architecture, wrote the phase specifications, reviewed every change and verified behaviour with tests and manual walk-throughs.*
