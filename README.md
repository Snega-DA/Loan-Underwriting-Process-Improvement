# Loan Underwriting Process Improvement
### CIBIL-Based Pre-Screening Automation — Requirements & Functional Design

## Overview
This project analyzes 4,269 historical loan applications to identify the key drivers of approval decisions, then translates those findings into a business requirements traceability matrix (RTM) and functional requirements document (FRD) for an automated CIBIL-based pre-screening system — designed to reduce manual underwriting effort while flagging genuinely ambiguous applications for human review.

## Problem Statement
Manual underwriting reviews every loan application regardless of how clear-cut the credit risk is, creating unnecessary workload for underwriters and slower turnaround for low-risk and high-risk applicants alike. The goal was to find a data-driven way to auto-decision the clear cases and route only the ambiguous ones to manual review.

## Dataset
- 4,269 loan applications
- Fields: CIBIL score, income, loan amount, loan term, dependents, education, self-employment status, residential/commercial/luxury/bank asset values, loan status (Approved/Rejected)

## Approach
1. **Exploratory & correlation analysis (SQL)** — tested which fields actually predicted approval outcome.
2. **Root cause isolation** — identified CIBIL score as the dominant driver and asset coverage as statistically negligible.
3. **Segmentation** — split applications into three CIBIL bands to determine where automation was safe vs. where human judgment was still required.
4. **Requirements definition** — converted findings into a formal RTM (BR-01–BR-10) and FRD, so the recommendation could actually be handed to a development team.

## Key Findings
| CIBIL Band | % of Applications | Historical Approval Rate | Recommended Treatment |
|---|---|---|---|
| Below 500 | — | 10.5% | Auto-reject |
| 500–649 | 25.2% | Mixed / not reliably predictable | Route to manual underwriter review |
| 650 and above | — | 99%+ | Auto-approve |

Asset coverage (residential, commercial, luxury, bank assets) showed **negligible correlation** with approval outcome and was excluded from the automated decision logic — retained only as read-only reference context for underwriters during manual review.

## Deliverables
- **Requirements Traceability Matrix (RTM)** — maps 10 business requirements through functional specs, design references, test cases, and sign-off status
- **Functional Requirements Document (FRD)** — detailed specs for each requirement (triggers, business rules, inputs/outputs, exception handling), including audit logging and underwriter override controls added after Compliance review
- **AS-IS / TO-BE process flow diagrams** — current manual workflow vs. proposed automated pre-screening workflow
- SQL scripts used for the underlying data analysis

## Tools & Skills
`SQL` `MS Excel` `Requirements Traceability Matrix` `Functional Requirements Document` `AS-IS/TO-BE Process Mapping` `Gap Analysis` `Stakeholder Analysis`

