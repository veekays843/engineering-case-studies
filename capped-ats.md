# Capped ATS

**A white-label applicant tracking system that parses CVs and ranks candidates with scores a recruiter can explain.**

Next.js 14 · TypeScript · PostgreSQL (Supabase) · Row-level security · Node.js worker · Vitest

Role: sole designer and developer · Status: functional end to end; early pilot · Source: private (commercial product)

---

## 1. Business problem

Recruiters in Zimbabwe receive hundreds of CVs per vacancy in inconsistent formats. Shortlisting is manual, slow and hard to justify to a hiring manager or a rejected candidate. Generic AI screening tools score candidates as a black box, which recruiters do not trust and cannot defend.

## 2. Solution

- **Job board** fed by a scheduled harvester, plus jobs employers post themselves.
- **Apply flow** with CV upload; the CV is parsed into structured sections (personal details, experience, education, skills, certifications, projects, languages).
- **Ranked candidates per job**, with a score broken down into skills, keywords, experience, education and location, and a weight adjuster the recruiter controls.
- **Two scoring engines selectable per client**: a deterministic formula, or AI-first scoring that falls back to the formula for any candidate the AI step fails on.
- **Interview scheduling**: recruiter availability, slot picking, Google Calendar events with Meet links, reminder emails.
- **White-label configuration**: branding, engines and limits set per client without code changes.

## 3. Architecture

```mermaid
flowchart LR
    subgraph Web[Next.js application]
        direction TB
        P[Pages<br/>job board · apply · employer dashboard · seeker profile]
        API[API routes]
        subgraph Lib[Domain libraries]
            CV[cv-engine<br/>parse · extract · confidence]
            MT[matching<br/>scorer · criteria · weights]
            CFG[config<br/>per-client settings schema]
        end
        P --> API --> Lib
    end
    H[Harvester worker<br/>job sync every 30 min<br/>interview reminders every 5 min]
    DB[(PostgreSQL<br/>row-level security · storage)]
    AI[AI model<br/>optional]
    GC[Google Calendar]
    API --> DB
    H --> DB
    CV -. AI-first mode .-> AI
    API --> GC
```

Scoring and parsing logic sits in plain TypeScript libraries (`lib/cv-engine`, `lib/matching`) with no framework code, which keeps it unit-testable and independent of the UI.

## 4. Explainable scoring

```mermaid
flowchart TB
    CVF[Parsed CV] --> S
    JOB[Job requirements] --> S
    S{Scorer}
    S --> SK[Skills 40%]
    S --> KW[Keywords 20%]
    S --> EX[Experience 25%]
    S --> ED[Education 10%]
    S --> LO[Location 5%]
    SK & KW & EX & ED & LO --> T[Total score + breakdown<br/>shown to the recruiter]
```

- Default weights are shown above; each client, and each recruiter on a job, can adjust them.
- Skills are normalised before matching, so variants of the same skill count once.
- In AI-first mode, personal details are redacted from the CV text before anything is sent to the model. The model runs at low temperature (0.1) with bounded retries, a configurable per-minute rate limit and cached results. The model must answer in JSON; every response is parsed and validated against the expected shape, and an invalid response is retried. Each call is logged with the prompt version and model used, so any score can be traced back to the exact prompt that produced it. If the AI step still fails for a candidate, that candidate is scored by the formula instead of being dropped.

## 5. Engineering decisions

| Decision | Why | Trade-off |
|---|---|---|
| Deterministic scoring as the default | Recruiters must be able to explain a ranking | Less nuanced than a model on unusual CVs |
| AI as an option with per-candidate fallback | Better results where it helps, never a broken ranking when it fails | Two engines to maintain and test |
| Weights in configuration, not code | Different clients value experience and education differently | More settings to validate |
| Separate harvester worker | Long-running syncs and reminders do not belong in web requests | One more deployable to monitor |
| Row-level security in PostgreSQL | Employers can only ever see their own applicants | Policies must be written and reviewed per table |

## 6. Quality

- Unit tests (Vitest) for the CV parser, layout detection, both scoring engines, skill normalisation and job-query building.
- A bug log in the repository recording root cause, fix and prevention for each significant defect.

## 7. Outcome and lessons

- The product is functional end to end: posting, harvesting, applying, parsing, ranking and scheduling.
- A first pilot did not yet convert to paying clients; go-to-market work continues.
- Separating the scoring libraries from the web framework made both engines easy to test in isolation and to swap per client.

*Built with the help of AI coding agents. I designed the product and scoring approach, reviewed every change and verified behaviour with tests.*
