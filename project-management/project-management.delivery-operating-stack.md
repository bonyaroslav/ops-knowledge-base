## Daily operating stack

Use one fixed stack on every item: **Risk register / issue log + ROAM**, **ticket DoR gate**, **NFR gate**, **MoSCoW**, **RACI + decision log**. PMI explicitly separates risk register from issue log; RACI defines decision accountability; SAFe uses ROAM to handle risks; MoSCoW protects deadlines by flexing scope instead of silently overcommitting. ([pmi.org][1])

---

## 1) Risk assessment & business trade-offs

![Risk assessment mnemonic](./risk-assessment.ticking-vault.png)

### A. Risk scan for every change

* **Integrations**

  * Contract/schema/version change?
  * Auth/authz change?
  * Timeout/retry/idempotency defined?
  * Rate limits / throttling known?
  * Partial failure path known?
  * Reprocessing / dead-letter / manual fallback defined?
  * External owner and response SLA known?
* **Upstream data**

  * Nulls, duplicates, late/out-of-order events?
  * Reference/master data freshness?
  * Time zone / locale / effective-date logic?
  * Historical backfill or reconciliation needed?
  * Bad data detection and quarantine path?
* **Performance**

  * Peak volume and concurrency known?
  * Query/index impact checked?
  * Payload size / chatty API / N+1 risk?
  * Sync vs async path correct?
  * Batch/job windows affected?
* **Regression**

  * Shared module / legacy core touched?
  * Contract backward compatibility preserved?
  * Feature flag possible?
  * Rollback path exists?
  * Critical paths and test coverage identified?
* **Tech debt / fragility**

  * Hotspot code?
  * Low tests?
  * Tight coupling?
  * Tribal knowledge owner?
  * Manual deployment/support steps?
  * Old library / unsupported component?

Microsoft’s Well-Architected guidance centers architecture review on reliability, security, performance efficiency, operational excellence, and cost; Azure reliability guidance also expects retries, idempotency, circuit breaking, and safe deployment practices around remote failures and release risk. ([Microsoft Learn][2])

### B. Risk tracking structure

Use one row per item:

`ID | Type (Risk/Issue/Dependency/Assumption) | Area | Description | Trigger | Probability | Impact | Exposure | Mitigation | Contingency | Owner | Due date | Status | ROAM | Decision ref`

Use these **statuses**:

* **Open**
* **Analyzing**
* **Mitigating**
* **Waiting on decision**
* **Accepted**
* **Closed**

Use **ROAM** separately:

* **Resolved**
* **Owned**
* **Accepted**
* **Mitigated**

PMI recommends a risk register with fields such as probability, impact, and person responsible for the response plan; SAFe uses ROAM to make risk handling explicit and reviewable. ([pmi.org][1])

### C. Exact trade-off process for stakeholders

Use a **1-page decision brief**; never debate in free-form chat.

* **Decision needed**
* **Why now**
* **Option A / B / C**
* For each option:

  * delivery date/cost
  * compliance/security impact
  * reliability/performance impact
  * regression/support impact
  * tech debt created/reduced
* **Architect/EM recommendation**
* **Decision owner (A in RACI)**
* **Decision deadline**
* **What happens if no decision by date**

Rule:

* **Engineering owns** technical due diligence, risk visibility, and execution quality.
* **Business/accountable stakeholder owns** the choice to accept scope/date/value trade-offs.
* Record that choice in the **decision log** and link it to the risk row.

That is the clean way to avoid engineering carrying silent business risk; RACI is the baseline for who is accountable for decisions and communications. ([pmi.org][3])

---

## 2) NFR checklist for every feature

![NFR checklist mnemonic](./nfr-checklist.underwater-iceberg.png)

Use **Azure Well-Architected** as the umbrella, and **OWASP ASVS + NIST SSDF/CSF** as the minimum security/compliance baseline. ([Microsoft Learn][2])

### Mandatory NFR gate

* **Security**

  * Authentication changed?
  * Authorization/role matrix changed?
  * Least privilege preserved?
  * Secrets handled outside code/config?
  * Encryption in transit and at rest?
  * Input validation / output encoding / secure error handling?
* **Compliance / auditability**

  * Audit trail for business-critical actions?
  * Who changed what, when, why?
  * Retention/deletion rules impacted?
  * Segregation of duties affected?
  * Evidence/reporting still possible?
* **Performance**

  * Latency and throughput expectation stated?
  * Peak/parallel load known?
  * SQL/query/index impact checked?
  * Background processing needed?
  * Payload and network round-trips reviewed?
* **Reliability / resilience**

  * Timeout/retry policy?
  * Idempotency?
  * Circuit breaker / graceful degradation?
  * Duplicate/out-of-order handling?
  * Rollback or replay path?
* **Observability**

  * Logs, metrics, traces, correlation IDs?
  * Security events logged?
  * Alert thresholds defined?
* **Operability**

  * CI/CD checks updated?
  * Config/env variables documented?
  * Runbook/support notes needed?
  * Safe deployment / feature flag / rollback?
* **Compatibility / maintainability**

  * Backward-compatible API and schema?
  * Migration script and rollback?
  * Test automation updated?
  * Ownership clear?

OWASP ASVS is specifically meant as a basis for testing web application security controls; OWASP logging guidance says application logging should always be included for security events; NIST CSF 2.0 explicitly includes identity, authentication, access control, data security, platform security, resilience, and detection; Azure guidance adds least-privilege secrets handling and safe deployment practices. ([owasp.org][4])

---

## 3) Ticket processing & prioritization

![Ticket prioritization mnemonic](./ticket-prioritization.bouncer-at-the-club.png)

### A. Ticket review checklist after BA

Do not accept a ticket into planning until these are explicit:

* Business outcome and user impact
* In scope / out of scope
* Acceptance criteria with examples
* Affected UI / API / DB / batch / integration points
* Data contract and validation rules
* Roles/permissions/compliance impact
* Dependency owner and dependency date
* NFR notes
* Test notes / edge cases
* Rollout / rollback notes
* Open questions and approver

This is your practical **Definition of Ready** gate.

### B. MoSCoW in this context

* **Must** = if missing, you should stop release. Typical examples: legal/compliance, security, data integrity, production outage/P1, hard dependency for a committed objective.
* **Should** = important, painful to miss, but a workaround exists.
* **Could** = valuable buffer; first candidate to drop if risk materializes.
* **Won’t this time** = explicitly parked, not “forgotten.”

Use these two DSDM questions:

* **“If this is missing, do we stop deployment?”**
* **“Is there any workable workaround?”**

If there is a workaround, it is not a Must. Also, do not plan a sprint/PI with nearly everything as Must; DSDM recommends keeping Musts to about **60% effort** and keeping a real contingency pool. ([agilebusiness.org][5])

---

## 4) Sprint planning & estimate lie-detector

![Sprint planning mnemonic](./sprint-planning.spaghetti-bridge.png)

### A. Questions to ask every engineer

* What dependency is outside your team?
* What shared/legacy component are you touching?
* Any schema change, migration, backfill, or reconciliation?
* Any contract/versioning/backward-compatibility risk?
* Any permission/compliance impact?
* Any retry/idempotency/partial failure path?
* Any new logging/monitoring/alerting needed?
* Any performance test or realistic data needed?
* Any release flag / rollback / support runbook needed?
* What assumption makes this estimate invalid?
* What part is “unknown” rather than “work”?

### B. Red flags that mean “split / spike / postpone”

Postpone or split into an enabler/spike when:

* no rollback path exists
* no safe way to test the critical path
* external dependency is unconfirmed
* data quality is unknown
* shared legacy hotspot has weak/no tests
* compliance/security behavior is unclear
* estimate is mostly unknowns, not execution
* release pressure is high and blast radius is broad

Azure guidance is explicit that retries must consider idempotency and transaction consistency, and safe deployment practices are part of risk control. If the team cannot explain those basics, the estimate is not ready. ([Microsoft Learn][6])

---

## 5) Stakeholder communication

![Stakeholder communication mnemonic](./stakeholder-communication.stakeholder-zoo.png)

### A. Stakeholder handling rules

* **Active / pushy stakeholder**

  * Give a fixed intake channel and fixed review cadence.
  * Do not let them reprioritize developers directly.
  * Force requests into backlog + decision brief + owner.
* **Passive / slow stakeholder**

  * Send binary choices, not open questions.
  * Include deadline, impact, and recommended option.
  * Put accountable owner in the thread.

Use **RACI** for all blockers, sign-offs, and scope decisions. One blocker = one accountable owner. ([pmi.org][3])

### B. Timely communication rule

* **Same day**: send request with decision needed, options, impact, due date
* **+24h**: reminder with “impact if no answer”
* **+48h**: escalate if it blocks sprint critical path
* **Immediately**: escalate same day for compliance, security, release, or production-impacting decisions
* **Never** treat silence as approval unless that rule is formally agreed in governance

### C. Message format

Always send:

* **What changed**
* **Decision needed**
* **Options**
* **My recommendation**
* **Impact by date**
* **Owner**

---

## Minimal one-page version

* **Risk:** log it in `Risk/Issue/Dependency/Assumption` register with owner, impact, mitigation, due date, ROAM
* **Ticket:** reject until outcome, scope, dependencies, NFRs, acceptance criteria, rollout are clear
* **NFR:** security, compliance, audit, performance, reliability, observability, operability, compatibility
* **Priority:** Must only if release should stop without it; otherwise Should/Could/Won’t
* **Estimate:** attack unknowns, dependencies, migrations, permissions, rollback, monitoring, data quality
* **Stakeholders:** one accountable decision-maker, deadline in writing, escalate on time, log acceptance

This is the most defensible daily checklist I’d use for an EM / architect-right-hand role in a compliance-heavy Azure/.NET/Angular product.

[1]: https://www.pmi.org/learning/library/project-risk-management-success-tool-6078 "Project risk management--another success-boosting tool in a PM's toolkit"
[2]: https://learn.microsoft.com/en-us/azure/well-architected/pillars "Microsoft Azure Well-Architected Framework - Microsoft Azure Well-Architected Framework | Microsoft Learn"
[3]: https://www.pmi.org/learning/library/best-practices-managing-people-quality-management-7012 "Roles, responsibilities, and resources"
[4]: https://owasp.org/www-project-application-security-verification-standard/ "OWASP Application Security Verification Standard (ASVS) | OWASP Foundation"
[5]: https://www.agilebusiness.org/dsdm-project-framework/moscow-prioritisation.html "MoSCoW Prioritisation - DSDM Project Framework Handbook | Agile Business Consortium"
[6]: https://learn.microsoft.com/en-us/azure/architecture/patterns/retry "Retry pattern - Azure Architecture Center | Microsoft Learn"
