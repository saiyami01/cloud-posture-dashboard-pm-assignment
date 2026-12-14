# Cloud Posture Dashboard — Product Management Assignment

**Candidate:** Saiyami Pise  
**Selected Track:** [1] Cloud Posture Dashboard — Design a simple way for users to view and filter misconfigurations across multiple cloud accounts  
**Figma Prototype & Annotations:** [Cloud Posture Dashboard](https://www.figma.com/design/SW6UwilYggWM5gjH4RmbVN/Untitled?node-id=0-1&t=yWSHminkVGyd0vCK-1)

---

## Summary

Engineering and cloud security teams operating across multiple cloud accounts (AWS, GCP, and Azure across `dev`, `staging`, and `prod` environments) often deal with alert fatigue and manual account-by-account switching. This submission outlines a streamlined **Cloud Posture Dashboard** designed around a **Cloud / DevSecOps Engineer** persona to help teams spot production blast-radius risks quickly, filter findings without noise, inspect actionable remediation steps, and manage exceptions with clear accountability.

---

## Deliverables Included

* **`01-problem-statement-and-persona`** — Problem statement and primary user persona (*Rohan, Cloud / DevSecOps Engineer*).
* **`02-wireframes-and-annotations`** — Three-screen flow (*Overview*, *Findings Queue*, and *Finding Detail & Triage Modals*) with product annotations explaining layout, filtering, remediation guidance, and time-bound suppressions.
* **`03-writeup-and-handoff`** — Proposed features, impact-vs.-effort prioritization (`P0` / `P1` / `P2`), success metrics, and engineering action items for technical alignment.

---

## Key Design & Product Highlights

* **Noise Reduction First:** Surfaces production vs. non-production context, account-level risk rollups, and blast-radius tags (`Internet-facing`) so high-risk exposures stand out immediately.
* **Actionable Triage & Remediation:** Pairs plain-language risk context and copy-ready CLI/IaC fix snippets with owner assignment, ticket creation, and mandatory reason + expiry windows on suppressions.
* **Outcome-Driven Measurement:** Tracks **Time-to-First-Triage (TTFT)**, **Filter-to-Action Conversion Rate**, **Production High-Severity SLA Adherence**, and **Suppression Hygiene Rate**.
