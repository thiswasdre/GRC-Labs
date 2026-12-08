[grc_labs_README_flat.md](https://github.com/user-attachments/files/36066633/grc_labs_README_flat.md)
# GRC Labs — Hands-On Governance, Risk & Compliance Exercises

A set of practical exercises working through the **day-to-day workflow of a GRC / security
assurance analyst**. Each lab simulates a real task, applies a repeatable method, and
produces the artifact an analyst would actually hand over.

> All scenarios use fictional companies ("Northpoint") and, where a real vendor is
> referenced, only its **publicly available** security information. No confidential,
> client, or production data is involved. Prepared for professional development.

---

## The labs

### 1. Third-Party Vendor Risk Assessment
📄 [Vendor_Risk_Assessment_Slack.pdf](./Vendor_Risk_Assessment_Slack.pdf) · Vendor: Slack (public info)
Assessed a vendor for company-wide adoption at a fintech: scoped the data and inherent
risk, gathered evidence from the vendor's trust centre, rated seven control domains,
identified gaps and follow-up questions, and gave a conditional recommendation.
*Demonstrates:* vendor/third-party risk, evidence evaluation, risk rating, remediation conditions.

### 2. Security Questionnaire Response
📄 [Security_Questionnaire_Response.pdf](./Security_Questionnaire_Response.pdf)
Answered an inbound customer security questionnaire (11 items) from the vendor side —
every gap paired with its status, timeline, and compensating controls, and no control
overstated.
*Demonstrates:* questionnaire handling, accurate disclosure, honest gap framing.

### 3. SOC 2 Report Review
📄 [SOC2_Review_Memo_DataHaven.pdf](./SOC2_Review_Memo_DataHaven.pdf)
Reviewed a vendor's SOC 2 Type II report: assessed scope and criteria, read the opinion
and exceptions, identified a systemic access-management weakness, mapped the
Complementary User Entity Controls, and recommended accept-with-follow-up.
*Demonstrates:* reading a SOC 2, Type I vs II, CUECs, audit-evidence judgement.

### 4. AI Tool Risk Assessment
📄 [AI_Tool_Risk_Assessment_NoteAI.pdf](./AI_Tool_Risk_Assessment_NoteAI.pdf)
Ran an intake → review → decision assessment on an AI meeting assistant: classified the
data, assessed AI-specific risks (training-data leakage, confidentiality/retention,
hallucination, third-party model), and set usage guardrails.
*Demonstrates:* AI governance, NIST AI RMF / EU AI Act framing, responsible-AI controls.

### 5. User Access Review
📄 [uar_print.pdf](./uar_print.pdf)
Performed a quarterly access review on a sample access list: flagged orphaned,
over-privileged, stale, and segregation-of-duties issues, assigned actions, owners, and a
sign-off.
*Demonstrates:* access reviews, least privilege, SoD, remediation tracking.

---

## Methodology principles applied throughout
- **Match review depth to data sensitivity** — inherent risk is set by the data, before controls.
- **Inherent vs residual risk** — kept separate; controls reduce residual, not inherent.
- **A certification logo is a claim; the report is the evidence** — verify, don't assume.
- **Never overclaim** — an honest "Partial" protects the organisation; a false "Yes" is an audit finding.
- **Flagging isn't finishing** — document decisions, assign owners, track to closure, keep evidence.
- **Triage by active danger**, not list order.

## Skills demonstrated
Vendor / third-party risk · security questionnaires · SOC 2 / Trust Services Criteria ·
AI governance · access reviews · risk rating · control evaluation · remediation planning ·
clear GRC documentation

*Prepared by André Field — CompTIA Security+, AWS Certified Cloud Practitioner — github.com/thiswasdre*
