# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ControlSentinel product concept. It is not an approved execution plan, audit methodology, control standard, architecture, regulatory assessment, or release gate.

## Users and control context

- Who is the primary buyer and day-to-day control owner?
- Which industries, entity sizes, and financial/operational control areas should be considered first?
- Which recurring reviews are most manual, delayed, or difficult to evidence?
- Which teams define the control, provide the records, review exceptions, and approve remediation?
- What decisions should the product support, and which remain outside its authority?

## Control definitions and evidence

- Which control objectives, policies, frameworks, and procedures are relevant?
- How are control scope, population, owner, frequency, expected conditions, and evidence requirements defined?
- How are control definitions versioned when policies or business processes change?
- What evidence is sufficient to support a monitoring result?
- How are incomplete control mappings or missing source records surfaced?

## Financial and operational records

- Which financial and operational source systems are available under appropriate rights?
- What record categories, fields, periods, and refresh frequencies are in scope?
- How are identifiers, currencies, timestamps, entities, and record relationships reconciled?
- Which data-quality issues could create false exceptions or hide real issues?
- What is the authoritative source when records conflict?

## Exceptions and anomaly signals

- Which exception categories are relevant to the intended control areas?
- Which thresholds or expected conditions are defined by policy owners?
- How should unusual values, duplicates, timing differences, missing approvals, or incomplete reconciliations be considered?
- How are changes in business operations, seasonality, and system migrations accounted for?
- How should false positives, false negatives, and reviewer feedback be evaluated?

## Suspicious-pattern review

- Which patterns may justify closer review without implying misconduct?
- What evidence and contextual information should accompany a signal?
- How are reviewers protected from confirmation bias or unsupported accusations?
- Which cases need escalation to a separate authorized investigation process?
- How should the system record a reviewer decision without turning it into an automatic fraud finding?

## Investigation and remediation

- Who owns each exception and investigation?
- Which statuses and evidence are required to document review and follow-up?
- How are remediation actions approved and recorded?
- What determines that an exception has been resolved or a control has been retested?
- Which actions require segregation of duties or independent sign-off?

## Security, privacy, and auditability

- Which financial, employee, customer, and commercially confidential records may be present?
- What lawful basis, authorization, purpose limitation, and data-use agreements apply?
- Which roles may view source records, exceptions, supporting evidence, and reviewer notes?
- What tenant separation, retention, deletion, and access-audit requirements apply?
- Which records or investigations require additional confidentiality safeguards?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Monitoring results should identify the control, scope, period, source records, and criteria used.
2. Missing, malformed, unauthorized, stale, or contradictory source records should be surfaced rather than silently interpreted.
3. A flag should be distinguishable from a confirmed control failure or misconduct finding.
4. Anomaly and suspicious-pattern signals should expose evidence and limitations for reviewer assessment.
5. Authorized reviewers should be able to document investigation rationale and follow-up without losing provenance.
6. Control changes, remediation decisions, and sign-off should remain subject to authorized roles and required segregation of duties.
7. Financial, operational, and employee data should respect access, retention, deletion, and audit expectations.

## Evidence required before claims are made

Do not claim anomaly-detection accuracy, fraud detection, compliance, control effectiveness, audit readiness, reduced losses, risk elimination, privacy compliance, or production readiness without evidence appropriate to the exact control, record population, operating context, and evaluation method.

Useful evidence may eventually include authorized de-identified financial/operational records, documented control definitions, known historical exceptions, reviewed anomaly cases, normal operational variations, data-quality failures, false-positive and false-negative review, reproducibility checks, and feedback from control owners. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose financial-system integrations, source connectors, control frameworks, rule engines, anomaly algorithms, risk scores, identity models, data schemas, databases, APIs, programming languages, model providers, deployment platforms, delivery forms, or release processes.

Those decisions should follow validated assurance workflows, source permissions, control-owner requirements, security and privacy constraints, and measurable evidence criteria rather than being inferred from this discovery note.
