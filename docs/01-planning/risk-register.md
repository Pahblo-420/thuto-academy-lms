# Risk Register

**Project:** Thuto Academy LMS  
**Document ID:** TA-LMS-RSK-001  
**Version:** 0.1 — Initial draft  
**Status:** Draft for review  
**Last updated:** 14 December 2026

## 1. Purpose and scoring

This register records uncertain events that could affect project delivery or operation.

Use a preliminary scale from 1 to 5 for likelihood and impact:

- 1 = Very low
- 2 = Low
- 3 = Moderate
- 4 = High
- 5 = Very high

**Risk score = Likelihood × Impact.**

Scores are initial estimates for prioritization, not measured probabilities. They must be reviewed as evidence becomes available.

## 2. Initial risks

| ID | Risk | Likelihood | Impact | Score | Proposed response |
|---|---|---:|---:|---:|---|
| R-01 | Unreliable or expensive internet access limits student use | 4 | 4 | 16 | Keep pages lightweight; compress resources; support permitted downloads and retryable submissions |
| R-02 | Scope expands beyond available capacity | 4 | 4 | 16 | Maintain an approved MVP, prioritized backlog, and change-control process |
| R-03 | Unauthorized users access accounts or academic records | 3 | 5 | 15 | Apply secure authentication, least-privilege authorization, testing, and audit logging |
| R-04 | Incorrect grades or academic records are stored | 3 | 4 | 12 | Validate inputs, restrict edits, record changes, and test assessment workflows |
| R-05 | Data is lost or cannot be restored | 2 | 5 | 10 | Establish backups, retention rules, and periodic restore tests |
| R-06 | File and video storage costs exceed expectations | 3 | 3 | 9 | Estimate usage, set limits, monitor storage and bandwidth, and compare delivery options |
| R-07 | Teachers or students struggle to adopt the platform | 3 | 3 | 9 | Conduct usability testing, provide onboarding, and simplify workflows |
| R-08 | Future institution support creates data-isolation weaknesses | 3 | 5 | 15 | Define tenant boundaries early; enforce institution-aware authorization and test isolation before multi-institution release |
| R-09 | Privacy or safeguarding obligations are not adequately addressed | 3 | 5 | 15 | Review applicable obligations, minimize data, define access and retention rules, and obtain appropriate institutional advice |

## 3. Risk response principles

- Avoid risks where a design or scope change can remove the source.
- Mitigate risks through controls, testing, monitoring, and operational procedures.
- Transfer risks only where a suitable contractual or service arrangement exists.
- Accept low residual risks only with an explicit owner and review date.

## 4. Monitoring

Review the register at each major milestone and when requirements, architecture, infrastructure, or operating conditions change.

Each active risk should eventually have an owner, treatment status, due date, and evidence that the response is effective.

## 5. Open actions

- Validate connectivity assumptions with intended users.
- Estimate file and video usage.
- Define the account and permission model.
- Determine backup and recovery objectives.
- Review privacy and safeguarding requirements.
- Design and test institution-level data boundaries before any multi-institution launch.
