# Capped: mobile job matching (diploma capstone)

**A job platform for students and graduates that matches CVs to vacancies and shows what skills are missing.**

Flutter · Python · Flask · SQLAlchemy · PostgreSQL · pytest

Role: sole developer, capstone project for my Software Engineering diploma (TelOne Centre for Learning) · Source: private

---

## 1. Problem

Students and recent graduates in Zimbabwe apply to jobs they are not matched for, and get no feedback on why. Employers receive many unsuitable applications. Job listings are spread across many websites.

## 2. Solution

- **Flutter mobile app and web portals** for students and employers, backed by one Flask API.
- **CV upload and skill extraction**, with detection of uploads that are not CVs.
- **Job aggregation** from several public job feeds into one searchable list, degrading gracefully when a provider is unavailable.
- **Match scores** for each job against the student's CV.
- **Skill-gap reports** listing the missing skills for a job, with course and video suggestions for each.
- **Employer accounts** that post jobs, review applicants and send invitations, isolated from each other.

## 3. Architecture

```mermaid
flowchart LR
    M[Flutter mobile app] --> API
    SP[Student web portal] --> API
    EP[Employer web portal] --> API
    subgraph API[Flask API]
        direction TB
        BP[Blueprints<br/>auth · jobs · matching · skill gap · invitations]
        SV[Services<br/>AuthService · JobService · MatchService · SkillGapService]
        RP[Repositories]
        BP --> SV --> RP
    end
    RP --> DB[(PostgreSQL)]
    SV --> EXT[Job feeds · course providers<br/>optional, cached]
```

The API follows a layered structure: blueprints handle HTTP, services hold the business rules, repositories handle persistence.

## 4. The matching algorithm

The score (0 to 100) combines two signals and then applies caps so that clearly wrong recommendations never rank high:

1. **Skill match**: required skills the student has, divided by required skills. Domain and tool skills (for example Java, accounting software) count fully; generic soft skills (for example communication) count at a reduced weight.
2. **Text overlap**: shared terms between the CV and the job text, used as a secondary signal.
3. **Caps**:
   - If the job belongs to a different field from the student's main field, the score is capped low.
   - If the job needs domain skills and the student has none of them, the score is capped.
   - If a job lists only soft skills, it cannot reach full marks for a student with a clear specialism it does not use.

This keeps the ranking explainable: every score can be traced to matched skills, missing skills and the rule that capped it.

## 5. Quality

- **17 pytest test modules** covering authentication, job flow, scoring, domain matching, skill-gap scores, CV detection, invitations and employer isolation (one employer can never see another's applicants).
- Postman collections for manual API checks.

## 6. What I learned

- Simple, rule-based scoring with clear caps produced more trustworthy recommendations than raw text similarity.
- Designing for unavailable external services (empty results, cached responses) from the start avoided a fragile app.
