# Advanced Data Governance: AI-Powered Sensitive Data Discovery and Protection at Scale

## Overview

Safeguarding sensitive data at scale is nonnegotiable for regulatory compliance. This 90-minute hands-on lab teaches you to master the art of automated sensitive data discovery and protection. You will leverage the power of AI to instantly generate robust data protection policies, learn to troubleshoot policy issues, and establish an airtight audit trail for access to sensitive data.

Using a synthetic customer orders dataset, you will work through six hands-on steps covering the full data governance lifecycle — from raw PII exposure through AI-powered classification, policy enforcement, Trust Center verification, audit trails, unstructured data protection, and Cortex Code governance skills.

## Step-by-Step Guide

For the full narrative guide with step-by-step instructions and key concepts, refer to the [QuickStart Guide](guide.md) in this repo (also published at [snowflake.com/developers/guides](https://www.snowflake.com/en/developers/guides/)).

---

## Prerequisites

- A Snowflake account with ACCOUNTADMIN access (trial accounts work)
- Familiarity with SQL
- Basic understanding of data governance concepts
- Approximately 90 minutes to complete all steps

---

## What You'll Learn

- Protect sensitive data with AI-powered classification and tag-based masking policies
- Apply row access, aggregation, and projection policies for defense-in-depth
- Verify sensitive data classification and policy coverage using the Trust Center Data Security UI
- Establish a complete audit trail using Access History
- Redact PII from unstructured text with `SNOWFLAKE.CORTEX.AI_REDACT`
- Use Cortex Code governance skills to assess governance maturity, create policies, and audit compliance — in plain English

---

## Execution Order

| File | Role | Purpose | Duration |
|------|------|---------|---------|
| `0-lab-setup.sql` | ACCOUNTADMIN | Create roles, warehouse, database, tables, load data | 5 min |
| `hol-lab/1-access-control.sql` | HRZN_DATA_ENGINEER | RBAC/DAC concepts and privilege grants | 10 min |
| `hol-lab/2-classification-and-policies.sql` | HRZN_DATA_GOVERNOR | AI classification + all protection policies | 15 min |
| `hol-lab/3-trust-center-data-security.sql` | HRZN_DATA_GOVERNOR | Trust Center UI verification + Entitlement Report | 10 min |
| `hol-lab/4-audit-trail.sql` | HRZN_IT_ADMIN | Access history and sensitive data lineage | 8 min |
| `hol-lab/5-ai-redact.sql` | HRZN_DATA_GOVERNOR | AI_REDACT for unstructured PII in feedback text | 7 min |
| `hol-lab/6-cortex-code-governance-skills.sql` | HRZN_DATA_GOVERNOR | Cortex Code governance skills | 15 min |
| `99-teardown.sql` | HRZN_DATA_ENGINEER / SECURITYADMIN | Remove all lab objects | 5 min |

---

## Personas

| Role | Purpose |
|------|---------|
| `HRZN_DATA_ENGINEER` | Creates and loads data assets |
| `HRZN_DATA_GOVERNOR` | Classifies data, defines and applies policies |
| `HRZN_IT_ADMIN` | Audits access history and compliance |
| `HRZN_DATA_USER` | Restricted analyst — sees masked data, MA state only |

---

## Step Dependencies

```
Step 2 (Classification) → Step 3 (Trust Center)  — classification must run before Trust Center shows results
Step 2 (Policies)       → Step 5 (AI Redact)     — tags propagate from Step 2 to tables created in Step 5
Step 2 (Policies)       → Step 6 (Skills)        — Skills audit and build on policies defined in Step 2
```

---

## Key Features Demonstrated

| Feature | Step |
|---------|------|
| AI-powered classification with custom tag mapping (BYOT) | Step 2 |
| Multi-type tag-based masking policies (STRING, NUMBER, DATE, TIMESTAMP) | Step 2 |
| Consent-based and geographic row access policies | Step 2 |
| Aggregation and projection policies | Step 2 |
| Tag propagation to derived tables | Step 2 |
| Trust Center Data Security dashboard | Step 3 |
| Sensitive Data Entitlement Report | Step 3 |
| Access History audit trail | Step 4 |
| Column-level sensitive data lineage | Step 4 |
| `SNOWFLAKE.CORTEX.AI_REDACT` for unstructured text | Step 5 |
| Cortex Code: Governance Maturity Assessment | Step 6 |
| Cortex Code: AI Classification via skill | Step 6 |
| Cortex Code: Policy Creation and anti-pattern detection | Step 6 |
| Cortex Code: Compliance audit in plain English | Step 6 |

---

## Resources

- [Snowflake Horizon Catalog](https://docs.snowflake.com/en/user-guide/snowflake-horizon)
- [Sensitive Data Classification](https://docs.snowflake.com/en/user-guide/classify-intro)
- [Trust Center Data Security](https://docs.snowflake.com/en/user-guide/classify-ui-trust-center)
- [Masking Policies](https://docs.snowflake.com/en/user-guide/security-column-ddm-intro)
- [Row Access Policies](https://docs.snowflake.com/en/user-guide/security-row-intro)
- [AI_REDACT Function](https://docs.snowflake.com/en/sql-reference/functions/ai_redact)
- [Cortex Code Governance Skills](https://docs.snowflake.com/en/user-guide/governance-skills)

---

**Version:** Summit HOL v1.0
**Contributors:** Ankit Gupta
**Copyright:** 2026 Snowflake Inc. All rights reserved.
