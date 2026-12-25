# Product scope

## Product boundary

ControlSentinel is intended to support continuous monitoring of authorized financial and operational records, surfacing control exceptions, anomalies, suspicious patterns, and evidence that control owners may need to investigate.

The product focus is controls monitoring and exception analysis. It is not a full audit/GRC management suite, an external audit provider, a fraud determination authority, or a regulator.

## Capability areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Control context | Represent objectives, scope, ownership, expected conditions, and review periods. | Part of the stated concept; framework and catalog remain open. |
| Record monitoring | Examine authorized financial and operational records against defined controls. | Part of the stated concept; systems and data rights remain open. |
| Exception analysis | Surface records or patterns that may violate expected control conditions. | Intended capability; taxonomy and review criteria remain open. |
| Anomaly signals | Identify unusual patterns for further investigation. | Intended capability; no method or accuracy claim is established. |
| Suspicious-pattern signals | Help reviewers identify activity that merits closer examination. | Intended capability; no fraud determination is made. |
| Evidence provenance | Preserve source, control context, criteria, versions, and review history. | Product expectation; exact record and audit contract remain open. |
| Investigation support | Help control owners document review and follow-up. | Intended capability; accountability and workflow remain human-owned. |

## Product-level expectations

Future outputs should:
- identify the relevant control, scope, period, and source records;
- make the criteria and logic behind a flag inspectable;
- distinguish confirmed facts from indicators and interpretations;
- expose missing data, changed sources, and incomplete control definitions;
- preserve evidence provenance and reviewer history;
- avoid treating an anomaly as proof of fraud or non-compliance; and
- keep control assessment, remediation, and sign-off with authorized people.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human and organizational authority boundary

Control owners, finance teams, internal auditors, risk owners, and authorized assurance personnel retain responsibility for defining controls, reviewing evidence, investigating exceptions, assessing severity, deciding remediation, determining materiality, and signing off effectiveness.

ControlSentinel is not documented as an autonomous compliance or audit decision-maker. It does not issue audit opinions, certify compliance, modify controls, block transactions, or make disciplinary determinations.

## Non-goals and boundaries

- **Not a full audit/GRC suite.** The product focus is continuous evidence monitoring and exception analysis, not every audit, risk, and compliance workflow.
- **Not an external audit opinion.** The product does not provide an independent audit opinion or assurance certification.
- **Not a regulator or compliance certificate.** No regulatory endorsement or compliance status is claimed.
- **Not a fraud determination authority.** Suspicious patterns require investigation and are not proof of fraud or misconduct.
- **Not guaranteed detection.** No system can be assumed to detect every exception, anomaly, or control failure.
- **Not autonomous control execution.** The product does not independently change controls, block transactions, or remediate findings.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, control coverage, or measured risk reduction.

## Scope still to be resolved

Initial buyer/user workflow; control frameworks and industry settings; source systems and data rights; control definitions and ownership; record coverage and refresh cadence; exception taxonomy; anomaly and suspicious-pattern evaluation; reviewer workflow; remediation and escalation boundaries; evidence retention and audit; access and tenant separation; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe financial-system integrations, data models, rule engines, anomaly algorithms, risk scores, databases, data schemas, APIs, programming languages, model providers, deployment topology, or release processes.
