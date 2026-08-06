# RecruitReady — Project Overview

> **Repository notice:** This repository contains project documentation only. Production source code, business rules, and client information are excluded to protect confidentiality.

## Overview

RecruitReady is a resume preparation and career-readiness application designed to help job seekers create or upload a resume, understand how clearly it presents their experience, and make truthful improvements before applying for a role. The product combines immediate rules-based guidance with optional AI-assisted review while keeping the interface focused on practical recruiter outcomes rather than technical model details.

This public repository is a sanitized case study. It intentionally contains no production source code, private prompts, scoring formulas, credentials, user records, resumes, job-posting copies, or proprietary datasets.

## The problem

Job seekers often receive vague resume advice without knowing what could prevent a recruiter from shortlisting them. They may also over-focus on keyword matching and unintentionally add claims they cannot support.

RecruitReady was designed to make the review process clearer by helping users answer four questions:

1. Is the resume complete and easy to scan?
2. Does it show credible actions, context, and results?
3. How well does the evidence align with a specific job, when one is supplied?
4. What are the highest-value, truth-preserving improvements to make next?

## Product capabilities

- Create a structured resume or import a searchable PDF or DOCX.
- Display an immediate general-readiness review based on resume evidence.
- Compare a resume with an optional job description.
- Detect likely occupation or job-family mismatches before presenting a misleading match score.
- Provide an authenticated, multi-perspective AI review with a structured final assessment.
- Present evidence-supported strengths, potential shortlist blockers, and prioritized next steps.
- Offer field-level rewrite suggestions that users review before applying.
- Preserve a non-AI fallback when an external AI service is unavailable.
- Support saved resume versions, recruiter-oriented job comparisons, interview practice, and document export.

The product provides guidance, not hiring decisions, interview guarantees, or permission to add qualifications a candidate does not possess.

## High-level system architecture

The diagram below was created independently for this public case study and intentionally omits private implementation details.

```mermaid
flowchart LR
    User["Job seeker"] --> Web["RecruitReady web application"]

    Web --> Import["Temporary PDF/DOCX extraction"]
    Web --> Quick["Immediate evidence and readability review"]
    Web --> Auth["User authentication"]
    Web --> Data["Saved resumes and version history"]

    Auth --> ReviewAPI["Protected application API"]
    ReviewAPI --> Advisor["FastAPI review service"]
    Advisor --> Panel["Independent AI review perspectives"]
    Panel --> Synthesis["Validated structured assessment"]
    Synthesis --> Web

    ReviewAPI --> Matching["Career-profile comparison"]
    ReviewAPI --> Practice["Interview practice"]

    Web --> Report["User-reviewed recommendations and export"]
```

### Simplified review flow

```text
Resume + optional job description
  → input validation
  → immediate local evidence checks
  → authenticated detailed review when requested
  → multiple independent perspectives
  → structured synthesis and validation
  → recruiter-focused findings and optional improvements
```

## Technology overview

The production system uses technologies in the following categories:

| Area | Technologies |
|---|---|
| Web application | React, Next.js, TypeScript |
| Backend services | Python, FastAPI, Pydantic |
| Data persistence | Prisma, PostgreSQL |
| Authentication | Auth.js and Google OAuth |
| AI integration | OpenAI and a multi-provider model gateway |
| Document handling | Searchable PDF and DOCX text extraction, PDF export |
| Deployment | Containerized services hosted on Render |
| Quality controls | Schema validation, automated tests, timeouts, retries, rate limits, and graceful fallbacks |

Exact dependency versions, provider configuration, prompts, scoring weights, deployment identifiers, and service credentials are intentionally excluded.

## My responsibilities

My contribution covered the product and engineering work required to turn the resume-review concept into a usable application, including:

- Translating recruiter and candidate needs into a clear product workflow.
- Designing the resume creation, import, review, job-comparison, and interview-practice experiences.
- Connecting the web application to protected Python/FastAPI services.
- Designing structured AI response contracts and validating model output before displaying or applying suggestions.
- Building deterministic checks so users still receive useful guidance when an AI provider is unavailable.
- Adding safeguards against invented qualifications, unsupported metrics, prompt injection, stale field updates, and misleading job-match conclusions.
- Implementing authentication, service-to-service authorization, request limits, timeout handling, and user-friendly failure states.
- Testing production builds and deployment behavior and diagnosing cloud configuration issues.

Before publishing, this section should be adjusted if multiple contributors or contractual attribution requirements apply.

## Key design decisions

### Make complexity invisible

The review engine can use several independent AI perspectives, but the user sees one clear action: **Review my resume**. The interface emphasizes the overall recommendation, the three most important next steps, existing strengths, possible interview blockers, and optional improvements.

### Keep recommendations evidence-based

Suggested changes must target existing resume fields and preserve the candidate's actual experience. Any proposed claim that requires confirmation is clearly marked for fact verification rather than silently applied.

### Provide a graceful fallback

An immediate local review remains available if AI connectivity, authentication, provider capacity, or an upstream service fails. This keeps the primary workflow useful and prevents a temporary dependency failure from becoming a blank screen.

### Separate general readiness from job fit

Without a job description, RecruitReady evaluates general completeness, evidence, impact, and readability. With a job description, it evaluates supported alignment and identifies gaps without treating keyword presence as proof of experience.

### Minimize exposed personal data

The detailed review is designed to operate on the resume evidence required for analysis while avoiding unnecessary personal contact information. Uploaded documents are processed for extraction and are not included in this public repository.

## Challenges addressed

- Extracting useful structure from resumes with inconsistent formatting.
- Preventing scores from appearing before meaningful resume content exists.
- Distinguishing job requirements from employer boilerplate and generic language.
- Detecting obvious cross-category resume and job mismatches.
- Recovering safely from incomplete or malformed AI responses.
- Preventing unsupported AI rewrites from being applied to a resume.
- Keeping long-running AI requests reliable on hosted infrastructure.
- Explaining sophisticated analysis in language that is understandable to nontechnical users.

## What I learned

- AI output is most useful when it is constrained by typed contracts and verified against source evidence.
- A deterministic fallback is part of the product experience, not merely an infrastructure backup.
- Resume scoring needs explicit context; general readiness and job alignment should not be presented as the same measurement.
- Job matching requires domain-aware evidence, not raw substring or keyword counts.
- Users benefit more from three prioritized actions than from a large collection of unexplained metrics.
- Authentication, deployment configuration, timeout budgets, retries, and failure messages must be designed together for long-running AI workflows.
- Privacy-friendly documentation should describe architecture and decisions without revealing production logic or user data.

## Screenshots and demonstration data

No production screenshots or user resumes are included. Any future screenshots must:

- Use clearly fictional names, employers, contact details, resumes, and job descriptions.
- Contain no real user, client, analytics, billing, environment, deployment, or account information.
- Exclude browser tabs, URLs, tokens, logs, record identifiers, and administrative controls.
- Be reviewed and approved by the project owner before publication.
- Be labeled **Fictional demonstration data**.

See [`assets/README.md`](assets/README.md) for the screenshot policy.

## Privacy and confidentiality

This case study does not expose:

- Production source code or repository history
- Proprietary prompts, evaluation rules, scoring weights, or model-routing logic
- API keys, OAuth credentials, service tokens, environment variables, or production URLs
- Real resumes, job applications, job-posting copies, user accounts, or client information
- Private datasets, operational logs, database schemas, or deployment configuration

## Why the source code is private

The production application contains implementation details, evaluation logic, deployment configuration, and security-sensitive integration patterns that are not appropriate for public distribution. Keeping the source private protects users, project stakeholders, operational security, and the original business logic while still allowing this case study to explain the problem, responsibilities, architecture, and engineering lessons at a high level.

## Repository status

This repository is a portfolio case study, not an installable application or open-source distribution. It does not accept production data and cannot be used to run the RecruitReady service.

No license to use the private RecruitReady source code, prompts, business rules, branding, or datasets is granted by this documentation repository.
