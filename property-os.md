# Property OS

**Rent, levies and lease management for residential estates, with a phone-first portal for residents.**

Laravel 13 · Vue 3 · TypeScript · Inertia.js · Tailwind · PostgreSQL

Role: sole designer and developer · Status: core billing, resident portal and gate module built; deployed automatically after tests pass · Source: private (commercial product)

---

## 1. Business problem

Landlords, management companies and owners' associations in Zimbabwe typically track rent and levies in spreadsheets and chase payments by phone:

- Nobody can say with confidence what a unit owes today, because charges, payments and late fees are tracked by hand.
- Residents cannot see their own balance or receipts.
- Deposits are mixed with ordinary income.
- Reminders depend on someone remembering to send them.

## 2. Solution

A web app for estate staff and a mobile-first portal for residents, built around one ledger.

- **Estates, units and people**, including bulk import of units and an owners sheet to assign every apartment's owner at once.
- **Two kinds of unit, one ledger.** Leased units pay rent; owned units pay levies per period. Both bill through the same charges and payments.
- **Leases** with a creation wizard, multiple tenants per lease and lease end handling.
- **Automatic billing.** A nightly job raises rent and levy charges on their due dates and applies late-fee rules.
- **Payments and receipts**, recorded by staff or settled online, with reversals rather than edits.
- **Deposits** held in a separate ledger that only authorised roles can change.
- **Resident portal**: phone sign-in, balance, statement, receipts, what is due next and when.
- **Reminders** by WhatsApp and SMS, maintenance requests, announcements, and a gate module for visitor check-in and check-out.
- **Configurable access**: permissions are defined in code; each organisation composes its own roles from them.

## 3. Architecture

```mermaid
flowchart LR
    subgraph Web[Laravel application]
        direction TB
        UI[Vue 3 + TypeScript pages<br/>via Inertia.js] --> C[Controllers<br/>thin: validate, authorise, call an action]
        C --> AC[Actions<br/>one class per business operation]
        AC --> M[Eloquent models]
        AC --> CT[Contracts<br/>SmsSender · WhatsAppSender]
        J[Scheduler<br/>raise charges and late fees · send reminders · check online payments] --> AC
    end
    M --> DB[(PostgreSQL)]
    CT --> EXT[SMS and WhatsApp providers]
```

Business logic lives in **single-purpose Action classes** grouped by domain: `Ledger/RecordPayment`, `Ledger/AllocatePayments`, `Leases/CreateLease`, `Deposits/RefundDeposit`, `Visitors/CheckVisitorIn`. Controllers and scheduled jobs call the same actions, so a payment recorded by a staff member and one settled online go through identical code.

External messaging sits behind **contracts** (`SmsSender`, `WhatsAppSender`), so providers can be swapped or faked in tests.

## 4. The ledger

The heart of the system is how money is recorded and allocated.

```mermaid
flowchart LR
    CH[Charges<br/>rent · levy · late fee<br/>ordered by due date] --> AL{AllocatePayments}
    PY[Payments<br/>ordered by date received] --> AL
    AL --> PA[Payment allocations<br/>oldest open charge first]
    AL --> CR[Unallocated remainder<br/>becomes credit for later charges]
```

- **Money is stored as integer cents**, never floating point.
- **Corrections are new rows**: a payment is reversed, a charge is waived; nothing is edited in place, so every balance can be explained.
- **Allocation is rebuilt, not patched.** When anything changes on an account, allocations are recomputed from the full list of open charges and payments, oldest first. The result is always consistent with the ledger, whatever order events arrived in.
- **Late fees are rules, not code**: scope (organisation or estate), what they apply to, grace days, flat or percentage, repeat and cap.

## 5. Quality and delivery

- **47 PHPUnit test files** covering actions, billing and access rules.
- **PHPStan at level 7** for static analysis, plus code-style checks in CI.
- **Continuous delivery**: every push to main runs the checks, and deploys to the server only if they pass.

## 6. Outcome

- Foundation, leases, levies, ledger, resident portal, reminders, maintenance, announcements and the visitor gate module are built.
- Online payment settlement (Paynow) is implemented: a check every 15 minutes polls the provider and records paid items through the same `RecordPayment` action staff use, inside a transaction with a row lock, so a payment can never be recorded twice.

## 7. What I learned

- Recomputing allocations from the ledger is simpler and safer than updating balances incrementally.
- Keeping one class per business operation made the codebase easy to navigate and to test.

*Built with the help of AI coding agents. I set the scope and decisions, reviewed every change and verified behaviour with tests.*
