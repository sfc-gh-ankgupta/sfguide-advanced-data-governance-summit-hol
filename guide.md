# Advanced Data Governance: AI-Powered Sensitive Data Discovery and Protection at Scale

*Snowflake Summit Hands-on Lab — 90 minutes*

---

## Overview

Safeguarding sensitive data at scale is nonnegotiable for regulatory compliance. In this essential hands-on lab you will master the art of automated sensitive data discovery and protection. You will leverage the power of AI to instantly classify PII across your data estate, generate robust data protection policies, explore the new Trust Center Data Security UI to verify your governance posture, establish an airtight audit trail, and use Cortex Code governance skills to assess maturity and build policies in plain English.

**What you'll work with:** A synthetic customer dataset containing names, SSNs, emails, credit cards, phone numbers, and order transactions — a realistic representation of the sensitive data found in enterprise systems.

**Three personas, one dataset:**

| Persona | Role | What they do |
|---------|------|-------------|
| Data Engineer | `HRZN_DATA_ENGINEER` | Creates and loads data assets; explores RBAC |
| Data Governor | `HRZN_DATA_GOVERNOR` | Classifies data; defines and applies all policies |
| IT Admin | `HRZN_IT_ADMIN` | Audits access history and compliance trail |

### Prerequisites

- A Snowflake account with `ACCOUNTADMIN` access (trial accounts work)
- Familiarity with SQL
- Basic understanding of data governance concepts

### What You'll Learn

**Core Governance:**
- Protect sensitive data with role-based masking and row access policies at scale
- Automate PII discovery using AI-powered classification with custom tag mapping
- Apply aggregation and projection policies for defense-in-depth
- Establish a complete audit trail using Access History

**AI-Powered Governance:**
- Use the Trust Center Data Security UI to verify classification results and generate entitlement reports — no SQL required
- Redact PII from free-form text with `SNOWFLAKE.CORTEX.AI_REDACT`
- Use Cortex Code governance skills to assess governance maturity, create best-practice policies, and run compliance audits in plain English

### What You'll Build

A production-ready data governance framework including:
- AI-powered classification with custom 5-tier taxonomy (PII → PUBLIC)
- Tag-based masking policies that scale automatically to derived tables
- Consent-based and geographic row access policies
- Trust Center Data Security dashboard with sensitive data entitlement reporting
- Privacy-safe analytics on unstructured feedback text
- Cortex Code skill-generated compliance reports and policy recommendations

### Key Governance Features in This Lab

| Feature | Purpose |
|---------|---------|
| `CLASSIFICATION_PROFILE` with `tag_map` | Auto-tag 50+ PII types using your custom taxonomy |
| `DATA_CLASSIFICATION` tag with `PROPAGATE` | Tags flow automatically to derived tables |
| Multi-type tag-based masking policies | One policy per data type; auto-applied to all tagged columns |
| Row access policies | Consent-based and geographic row filtering |
| Aggregation and projection policies | Prevent individual record access and column projection |
| Trust Center Data Security | No-SQL dashboard for classification results and entitlement reporting |
| `SNOWFLAKE.CORTEX.AI_REDACT` | Remove PII from free-form text for safe ML and analytics |
| Cortex Code governance skills | Plain-English governance: maturity scoring, policy creation, audit |

---

## Setup

> **Source of Truth:** The full SQL scripts are in the [GitHub repository](https://github.com/Snowflake-Labs/sfguide-advanced-data-governance-summit-hol). This guide provides narrative context; the SQL files are the canonical source for execution.

### Run the Setup Script

Script: [`0-lab-setup.sql`](0-lab-setup.sql)

1. In Snowsight, create a new SQL worksheet named `0_lab_setup`
2. Copy the contents of `0-lab-setup.sql` into your worksheet
3. Run all statements as `ACCOUNTADMIN`

### What the Setup Creates

| Object | Purpose |
|--------|---------|
| `HRZN_DATA_ENGINEER` role | Creates and loads data assets |
| `HRZN_DATA_GOVERNOR` role | Classification, masking policies, governance |
| `HRZN_DATA_USER` role | Restricted analyst — sees masked data, MA state only |
| `HRZN_IT_ADMIN` role | Audits access history and compliance |
| `HRZN_WH` warehouse | Compute for all lab steps |
| `HRZN_DB` database | Contains schemas: `HRZN_SCH`, `TAG_SCHEMA`, `CLASSIFIERS` |
| `CUSTOMER` table | 1,000 rows of synthetic customer PII |
| `CUSTOMER_ORDERS` table | Order transactions linked to customers |
| `ROW_POLICY_MAP` table | Maps roles to visible states (MA for `HRZN_DATA_USER`) |
| Trust Center grants | `TRUST_CENTER_ADMIN`, `DATA_SECURITY_ADMIN` on `HRZN_DATA_GOVERNOR` |
| Skills grants | `GOVERNANCE_VIEWER`, `SECURITY_VIEWER` database roles for Cortex Code |

### Key Setup Concepts

The setup script demonstrates Snowflake's Role-Based Access Control (RBAC):
- Custom roles are created and assigned to `SYSADMIN` in the hierarchy
- Each role gets the minimum privileges needed for its persona
- `APPLY TAG`, `APPLY MASKING POLICY`, `APPLY ROW ACCESS POLICY` on account let the governor define and attach policies without needing object ownership

---

## Step 1: Access Control and Role-Based Security

Script: [`hol-lab/1-access-control.sql`](hol-lab/1-access-control.sql) | Role: `HRZN_DATA_ENGINEER` | ~10 min

### RBAC and DAC Fundamentals

Snowflake access control combines two models:
- **Discretionary Access Control (DAC):** Object owners grant access to their objects
- **Role-Based Access Control (RBAC):** Privileges are assigned to roles; roles are assigned to users

**Key concepts:**

| Concept | Definition |
|---------|-----------|
| Securable Object | Entity to which access can be granted (Database, Schema, Table, View…) |
| Role | Container for privileges; assigned to users or other roles |
| Privilege | Defined level of access (SELECT, INSERT, USAGE, OWNERSHIP…) |
| User | A Snowflake identity — person or service account |

**System-defined role hierarchy:**

```
                    +---------------+
                    | ACCOUNTADMIN  |
                    +---------------+
                      ^    ^     ^
                      |    |     |
        +-------------+-+  |   ++-------------+
        | SECURITYADMIN |  |   |   SYSADMIN   |
        +---------------+  |   +--------------+
                ^          |     ^        ^
                |          |     |        |
        +-------+-------+  |     |  +-----+-------+
        |   USERADMIN   |  |     |  | CUSTOM ROLE |
        +---------------+  |     |  +-------------+
```

### Privilege Grant Pattern

The script walks through the complete grant pattern:

```sql
-- 1. Create role (USERADMIN)
CREATE OR REPLACE ROLE HRZN_DATA_ANALYST COMMENT = 'Analyst role';

-- 2. Grant warehouse access (SECURITYADMIN)
GRANT USAGE ON WAREHOUSE HRZN_WH TO ROLE HRZN_DATA_ANALYST;

-- 3. Grant database and schema access
GRANT USAGE ON DATABASE HRZN_DB TO ROLE HRZN_DATA_ANALYST;
GRANT USAGE ON ALL SCHEMAS IN DATABASE HRZN_DB TO ROLE HRZN_DATA_ANALYST;

-- 4. Grant object-level privileges
GRANT SELECT ON ALL TABLES IN SCHEMA HRZN_DB.HRZN_SCH TO ROLE HRZN_DATA_ANALYST;
```

> **Without an explicit USAGE grant on the database, accessing any object inside it returns:**  
> `"Database 'HRZN_DB' does not exist or not authorized."`  
> Access is denied by default in Snowflake — every privilege must be explicitly granted.

### Explore the Raw Data

After completing this step you will see the CUSTOMER table with all PII columns fully visible — SSN, email, credit card, phone, birthdate — with no masking whatsoever. This is the problem Step 2 solves.

**Key Takeaways:**
- All privilege grants require an explicit GRANT statement — no implicit access exists
- Role hierarchy means a role inherits all privileges of roles below it
- The raw CUSTOMER table exposes 15 columns of PII to anyone with SELECT

---

## Step 2: Know and Protect Your Data

Script: [`hol-lab/2-classification-and-policies.sql`](hol-lab/2-classification-and-policies.sql) | Role: `HRZN_DATA_GOVERNOR` | ~15 min

### AI-Powered Classification with the BYOT Pattern

Snowflake's AI classifier detects 50+ PII types. The **BYOT (Bring Your Own Tags)** pattern maps detected categories to your organization's custom taxonomy instead of relying only on Snowflake's system tags.

**Step 1: Create the enterprise DATA_CLASSIFICATION tag:**

```sql
CREATE OR REPLACE TAG HRZN_DB.TAG_SCHEMA.DATA_CLASSIFICATION
    ALLOWED_VALUES 'PII', 'RESTRICTED', 'SENSITIVE', 'INTERNAL', 'PUBLIC'
    PROPAGATE = ON_DEPENDENCY_AND_DATA_MOVEMENT;
```

> **`PROPAGATE = ON_DEPENDENCY_AND_DATA_MOVEMENT`** automatically flows this tag to tables created via `CTAS`, `INSERT ... SELECT`, and views. Downstream tables inherit governance without any manual work.

**Step 2: Create a Classification Profile with tag_map:**

```sql
CREATE SNOWFLAKE.DATA_PRIVACY.CLASSIFICATION_PROFILE
    HRZN_DB.HRZN_SCH.HRZN_STANDARD_CLASSIFICATION_PROFILE({
    'auto_tag': true,
    'tag_map': {
      'column_tag_map': [
        { 'tag_name': 'HRZN_DB.TAG_SCHEMA.DATA_CLASSIFICATION',
          'tag_value': 'PII',
          'semantic_categories': ['EMAIL', 'US_SOCIAL_SECURITY_NUMBER', 'CREDIT_CARD_NUMBER'] },
        { 'tag_name': 'HRZN_DB.TAG_SCHEMA.DATA_CLASSIFICATION',
          'tag_value': 'RESTRICTED',
          'semantic_categories': ['PHONE_NUMBER', 'DATE_OF_BIRTH'] }
      ]
    }
});
```

**Step 3: Run classification:**

```sql
CALL SYSTEM$CLASSIFY(
    'HRZN_DB.HRZN_SCH.CUSTOMER',
    'HRZN_DB.HRZN_SCH.HRZN_STANDARD_CLASSIFICATION_PROFILE'
);
```

The classifier applies both system tags (`SEMANTIC_CATEGORY`, `PRIVACY_CATEGORY`) and your custom `DATA_CLASSIFICATION` tag. Only `DATA_CLASSIFICATION` propagates to derived tables.

### Tag-Based Masking Policies

Instead of creating one masking policy per column, attach policies to the `DATA_CLASSIFICATION` tag. Any column tagged automatically gets masked — including columns added in the future.

| Policy | Data Type | PII | RESTRICTED | SENSITIVE |
|--------|-----------|-----|------------|-----------|
| `DATA_CLASSIFICATION_MASK_STRING` | VARCHAR | `***PII-REDACTED***` | `***-1234` (last 4) | SHA2 hash |
| `DATA_CLASSIFICATION_MASK_NUMBER` | NUMBER | `NULL` | Rounded | ABS(HASH) |
| `DATA_CLASSIFICATION_MASK_DATE` | DATE | `NULL` | Year only | Month only |
| `DATA_CLASSIFICATION_MASK_TIMESTAMP` | TIMESTAMP | `NULL` | Day only | Month only |

Attach all policies to the tag:

```sql
ALTER TAG HRZN_DB.TAG_SCHEMA.DATA_CLASSIFICATION
    SET MASKING POLICY HRZN_DB.TAG_SCHEMA.DATA_CLASSIFICATION_MASK_STRING;
-- Repeat for NUMBER, DATE, TIMESTAMP
```

> **Key Benefit:** Tag a column → masking is applied automatically, for the correct data type, immediately.

### Row Access Policies

Row access policies control **which rows** a role can see (vs. masking, which controls **how** data appears).

**Consent-based (opt-in) policy:**
```sql
CREATE OR REPLACE ROW ACCESS POLICY HRZN_DB.TAG_SCHEMA.CUSTOMER_OPTIN_POLICY
    AS (OPTIN_STATUS STRING) RETURNS BOOLEAN ->
    CASE
        WHEN CURRENT_ROLE() IN ('HRZN_DATA_GOVERNOR') THEN TRUE
        WHEN CURRENT_ROLE() = 'HRZN_DATA_USER' AND OPTIN_STATUS = 'Y' THEN TRUE
        ELSE FALSE
    END;
```

**State-based (geographic) policy using a mapping table:**
```sql
CREATE OR REPLACE ROW ACCESS POLICY HRZN_DB.TAG_SCHEMA.CUSTOMER_STATE_RESTRICTIONS
    AS (STATE STRING) RETURNS BOOLEAN ->
       CURRENT_ROLE() IN ('ACCOUNTADMIN', 'HRZN_DATA_GOVERNOR')
        OR EXISTS (
            SELECT 1 FROM HRZN_DB.TAG_SCHEMA.ROW_POLICY_MAP rp
            WHERE rp.ROLE = CURRENT_ROLE() AND rp.STATE_VISIBILITY = STATE
        );
```

> **Defense-in-Depth:** Row access policies (WHO sees WHICH records) + masking policies (HOW data appears when visible) = layered protection.

### Aggregation and Projection Policies

```sql
-- Aggregation: force analysts to group by ≥100 rows
CREATE OR REPLACE AGGREGATION POLICY ...
    ELSE AGGREGATION_CONSTRAINT(MIN_GROUP_SIZE => 100);

-- Projection: block ZIP from appearing in SELECT output
CREATE OR REPLACE PROJECTION POLICY ...
    ELSE PROJECTION_CONSTRAINT(ALLOW => false);
```

### Tag Propagation to Derived Tables

```sql
-- CTAS creates a new table from CUSTOMER
CREATE TABLE HRZN_DB.HRZN_SCH.CUSTOMER_COPY AS
SELECT * FROM HRZN_DB.HRZN_SCH.CUSTOMER;

-- DATA_CLASSIFICATION tags propagate automatically
-- Masking policies apply to CUSTOMER_COPY without any manual configuration
```

**Key Takeaways:**

| Feature | What It Controls |
|---------|-----------------|
| Classification + tag_map | Automated PII detection → custom taxonomy |
| Tag-based masking | Column-level masking, automatic for all tagged columns |
| Row access policy | Row-level filtering (consent, geography) |
| Aggregation policy | Query type restriction (force aggregates) |
| Projection policy | Column visibility in SELECT output |
| Tag propagation | Derived tables automatically inherit governance |

---

## Step 3: Verifying Sensitive Data in the Trust Center

Script: [`hol-lab/3-trust-center-data-security.sql`](hol-lab/3-trust-center-data-security.sql) | Role: `HRZN_DATA_GOVERNOR` | ~10 min

The Trust Center Data Security tab (GA: April 2026) provides a consolidated, no-SQL view of your sensitive data posture.

### Navigate the Dashboard

**Navigation:** Snowsight left menu → **Governance & Security** → **Trust Center** → **Data Security** tab

The dashboard shows:
- **Sensitive Objects** count — total tables and columns with detected PII, PCI, or PHI
- **PII / PCI / PHI breakdown** — tile counts per category
- **Objects that need review** — pending classification decisions
- **Classification errors** — objects that could not be classified
- **Policy coverage** — what percentage of sensitive objects have masking policies

### Review Classification Results via SQL

These queries read from `SNOWFLAKE.ACCOUNT_USAGE.DATA_CLASSIFICATION_LATEST` — the same view the dashboard reads.

```sql
-- Mirror the dashboard breakdown tiles
SELECT TAG_VALUE AS CLASSIFICATION_LEVEL,
    COUNT(DISTINCT COLUMN_NAME) AS COLUMN_COUNT,
    COUNT(DISTINCT TABLE_NAME) AS TABLE_COUNT
FROM SNOWFLAKE.ACCOUNT_USAGE.DATA_CLASSIFICATION_LATEST
WHERE TABLE_DATABASE = 'HRZN_DB'
GROUP BY TAG_VALUE ORDER BY COLUMN_COUNT DESC;
```

> **Note:** `ACCOUNT_USAGE` has up to 3-hour latency. Use `INFORMATION_SCHEMA.TAG_REFERENCES_ALL_COLUMNS` for immediate verification (demonstrated in Step 2).

### Objects That Need Review

In the dashboard, select **"Objects that need review"** to open the review workflow:
- Browse each column's: **CLASSIFICATION CATEGORY** | **TAGS** | **SAMPLE VALUES**
- Accept, change, or remove AI-generated recommendations
- Click **"Save and apply tags to selected tables"** to commit

### Sensitive Data Entitlement Report

The Entitlement Report answers: **"Who can access my sensitive data?"**

**Enable in UI:**
1. **Trust Center** → **Data Security** → **Settings** tab
2. **Reporting** section → **Sensitive Data Entitlement Report** → **Enable**
3. Select **Daily** cadence → **Enable report** → **Run now**

**Query results via SQL:**
```sql
SELECT DISTINCT USER_NAME, TABLE_CATALOG, TABLE_SCHEMA, TABLE_NAME, PRIVILEGE
FROM SNOWFLAKE.DATA_SECURITY.ENTITLEMENT_REPORT
ORDER BY USER_NAME, TABLE_NAME, PRIVILEGE;
```

### Governance Gap Analysis

```sql
-- Sensitive columns WITHOUT an active masking policy
SELECT dc.TABLE_NAME, dc.COLUMN_NAME, dc.TAG_VALUE AS SENSITIVITY_LEVEL,
    CASE WHEN pr.REF_COLUMN_NAME IS NOT NULL THEN 'Protected' ELSE 'UNPROTECTED' END AS STATUS
FROM SNOWFLAKE.ACCOUNT_USAGE.DATA_CLASSIFICATION_LATEST dc
LEFT JOIN SNOWFLAKE.ACCOUNT_USAGE.POLICY_REFERENCES pr
    ON dc.TABLE_NAME = SPLIT_PART(pr.REF_ENTITY_NAME, '.', 3)
    AND dc.COLUMN_NAME = pr.REF_COLUMN_NAME
    AND pr.POLICY_KIND = 'MASKING_POLICY'
WHERE dc.TABLE_DATABASE = 'HRZN_DB';
```

After completing Step 2, all columns tagged with `DATA_CLASSIFICATION` should show **Protected** because the tag-based policy applies automatically.

**Key Takeaways:**
- Trust Center provides a compliance dashboard without requiring SQL knowledge
- The Entitlement Report is essential for "who has access" audits required by GDPR, HIPAA, and SOX
- Gap analysis bridges classification and protection — find classified-but-unmasked columns instantly

---

## Step 4: Access and Audit Trail

Script: [`hol-lab/4-audit-trail.sql`](hol-lab/4-audit-trail.sql) | Role: `HRZN_IT_ADMIN` | ~8 min

Access History (`SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY`) tracks every query that touched your data — what was read, what was written, when, and by whom.

> **Important:** Access History has up to 3-hour latency. Some queries may return empty results immediately after lab steps. This is expected; plan for this latency in production compliance reporting.

### Query Count and Access Patterns

```sql
-- Direct access count by object
SELECT value:"objectName"::STRING AS object_name,
    COUNT(DISTINCT query_id) AS number_of_queries
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY,
LATERAL FLATTEN(input => direct_objects_accessed)
WHERE object_name ILIKE 'HRZN%'
GROUP BY object_name ORDER BY number_of_queries DESC;

-- Read vs. write breakdown with last access timestamp
SELECT value:"objectName"::STRING AS object_name,
    CASE WHEN object_modified_by_ddl IS NOT NULL THEN 'write' ELSE 'read' END AS query_type,
    COUNT(DISTINCT query_id) AS number_of_queries,
    MAX(query_start_time) AS last_access
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY,
LATERAL FLATTEN(input => direct_objects_accessed)
WHERE object_name ILIKE 'HRZN%'
GROUP BY object_name, query_type ORDER BY object_name;
```

### Sensitive Data Column-Level Lineage

This query traces how tagged columns flow from source tables to derived objects through write operations:

```sql
-- Shows: source table/column → target table/column (via INSERT, CTAS, etc.)
-- Filter: only columns classified as sensitive
```

This lets you prove to auditors that PII was not copied to unauthorized locations, and confirms that tag propagation covered all derived paths.

### Indirect Access Patterns

```sql
-- Base objects accessed indirectly (e.g., queries on views over the raw table)
SELECT base.value:"objectName"::STRING AS object_name,
    COUNT(DISTINCT query_id) AS indirect_queries
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY,
LATERAL FLATTEN(input => base_objects_accessed) base,
LATERAL FLATTEN(input => direct_objects_accessed) direct
WHERE object_name ILIKE 'HRZN%'
  AND object_name <> direct.value:"objectName"::STRING
GROUP BY object_name;
```

**Key Takeaways:**
- `DIRECT_OBJECTS_ACCESSED`: objects named explicitly in the query
- `BASE_OBJECTS_ACCESSED`: objects actually read (including through views)
- `OBJECTS_MODIFIED`: objects written (INSERT, CTAS, DDL)
- Column-level lineage proves governance coverage of downstream derived tables
- Access History is the foundation for GDPR data subject access reports, SOX audit logs, and HIPAA access audits

---

## Step 5: AI_REDACT for Unstructured PII

Script: [`hol-lab/5-ai-redact.sql`](hol-lab/5-ai-redact.sql) | Role: `HRZN_DATA_GOVERNOR` | ~7 min

Classification and masking (Step 2) protect **structured columns**. But customer feedback, support tickets, chat logs, and survey responses are free-form text with PII embedded anywhere. `SNOWFLAKE.CORTEX.AI_REDACT` handles this automatically.

### The Problem: PII in Free-Form Text

```sql
-- Raw feedback contains PII embedded in text:
-- "Customer John Smith called from 555-123-4567. Email: john.smith@email.com"
-- "Customer Sarah Williams mentioned her SSN 123-45-6789 was visible on invoice."
```

Column masking cannot help here — the PII is part of a text string, not a typed column.

### AI_REDACT: Automatic PII Removal

```sql
SELECT
    original_feedback,
    SNOWFLAKE.CORTEX.AI_REDACT(original_feedback) AS redacted_feedback
FROM sample_data;
```

**Result:**
```
ORIGINAL: "Customer John Smith called from 555-123-4567. Email: john.smith@email.com"
REDACTED: "Customer [NAME] called from [PHONE_NUMBER]. Email: [EMAIL]"
```

AI_REDACT detects and replaces 50+ PII types including `[NAME]`, `[EMAIL]`, `[PHONE_NUMBER]`, `[US_SOCIAL_SECURITY_NUMBER]`, and `[STREET_ADDRESS]` — no regex patterns or training required.

### Selective Redaction

```sql
-- Redact only names and emails; preserve phone numbers
SNOWFLAKE.CORTEX.AI_REDACT(text, ['NAME', 'EMAIL'])
```

### Pre-Compute + Secure View Pattern

Running AI_REDACT on every query is expensive. Best practice:

```sql
-- 1. Create a redacted table once (batch job or scheduled task)
CREATE TABLE HRZN_DB.HRZN_SCH.CUSTOMER_FEEDBACK_REDACTED AS
SELECT ORDER_ID, CUSTOMER_FEEDBACK AS original_feedback,
    SNOWFLAKE.CORTEX.AI_REDACT(CUSTOMER_FEEDBACK) AS redacted_feedback
FROM HRZN_DB.HRZN_SCH.CUSTOMER_ORDERS LIMIT 100;

-- 2. Secure view switches columns based on role
CREATE SECURE VIEW HRZN_DB.HRZN_SCH.CUSTOMER_FEEDBACK_SECURE AS
SELECT ORDER_ID,
    CASE WHEN CURRENT_ROLE() IN ('HRZN_DATA_GOVERNOR') THEN original_feedback
         ELSE redacted_feedback
    END AS CUSTOMER_FEEDBACK
FROM HRZN_DB.HRZN_SCH.CUSTOMER_FEEDBACK_REDACTED;
```

### Privacy-Safe Sentiment Analysis

Redacted text preserves semantic meaning — sentiment analysis works correctly because tone and context remain intact after PII removal:

```sql
SELECT redacted_feedback,
    SNOWFLAKE.CORTEX.SENTIMENT(redacted_feedback) AS sentiment_score
FROM HRZN_DB.HRZN_SCH.CUSTOMER_FEEDBACK_REDACTED;
```

> **Tag Propagation:** `CUSTOMER_FEEDBACK_REDACTED` automatically inherits `DATA_CLASSIFICATION` tags from `CUSTOMER_ORDERS` because of the propagation setting from Step 2.

**Key Takeaways:**

| Data Type | Governance Approach |
|-----------|-------------------|
| Structured columns (email, SSN, phone) | Classification + tag-based masking (Step 2) |
| Unstructured text (feedback, notes) | AI_REDACT (Step 5) |

Both approaches are complementary — together they provide complete PII coverage.

---

## Step 6: Cortex Code Governance Skills

Script: [`hol-lab/6-cortex-code-governance-skills.sql`](hol-lab/6-cortex-code-governance-skills.sql) | Role: `HRZN_DATA_GOVERNOR` | ~15 min

Cortex Code is Snowflake's AI-powered coding assistant. Its built-in data governance skills let you accomplish governance tasks in plain English — querying `ACCOUNT_USAGE` views, generating SQL, executing it, and interpreting results automatically.

**Open Cortex Code:** Click the **✨ Cortex Code** icon in the Snowsight left navigation sidebar, or use the CoCo desktop app.

### Skill Domains Used in This Lab

| Skill | What It Does |
|-------|-------------|
| General Data Governance | Audit access, compliance posture, role hierarchy, tag/policy inventory |
| Sensitive Data Classification | Scan for PII, analyze results, create profiles, build custom classifiers |
| Data Protection Policies | Create/audit masking and row access policies with best practices |

### 6.1 — Governance Maturity Assessment

Ask Cortex Code to evaluate your current governance posture:

```
"What is the governance coverage for HRZN_DB?
 Which tables have PII but no masking policy applied?"

"Generate a data governance health report for HRZN_DB.
 Include: tables with sensitive data, policy coverage percentage, and top risks."

"Show me a governance maturity score for HRZN_DB."
```

Cortex Code queries `DATA_CLASSIFICATION_LATEST` and `POLICY_REFERENCES` and returns a synthesized health summary. Verify with the SQL equivalent in the script.

### 6.2 — AI Classification via Skills

```
"Scan HRZN_DB.HRZN_SCH.CUSTOMER_ORDERS for PII and sensitive data.
 Which columns appear to contain sensitive information?"

"Which tables in HRZN_DB need re-classification because their results are older than 30 days?"

"Help me create a custom classifier for employee IDs matching the pattern EMP-XXXXX
 and store it in HRZN_DB.CLASSIFIERS."
```

Cortex Code generates and executes `SYSTEM$CLASSIFY` calls automatically, then explains the results.

### 6.3 — Policy Creation and Audit

```
"Audit all masking policies in HRZN_DB.TAG_SCHEMA. Are there anti-patterns?"

"Review my masking policies. Do they use IS_ROLE_IN_SESSION() or CURRENT_ROLE()?
 Flag any that use CURRENT_ROLE() as a security anti-pattern."
```

> **Anti-Pattern Teaching Moment:** The masking policies created in Step 2 use `CURRENT_ROLE()`. Cortex Code will flag this: `CURRENT_ROLE()` only evaluates the primary active role, while `IS_ROLE_IN_SESSION()` evaluates all active roles (including secondary roles activated with `USE SECONDARY ROLES ALL`). Best practice is always `IS_ROLE_IN_SESSION()`.

**Policy creation with best practices:**
```
"Create a GDPR-compliant masking policy for the SSN column in
 HRZN_DB.HRZN_SCH.CUSTOMER using IS_ROLE_IN_SESSION() best practice.
 Store the policy in HRZN_DB.TAG_SCHEMA."

"What is the recommended Attribute-Based Access Control (ABAC) pattern for
 masking in Snowflake? Show me a working example."

"Generate a PCI-DSS compliance checklist for my current masking policies in HRZN_DB."
```

> Cortex Code generates complete, runnable `CREATE MASKING POLICY` SQL using Snowflake best practices. Review the generated SQL before applying it to production tables.

### 6.4 — Compliance Audit

```
"Who has accessed HRZN_DB.HRZN_SCH.CUSTOMER in the last 30 days?
 Show user, role, and query count."

"Were there any queries on HRZN_DB sensitive tables outside of business hours
 (before 8am or after 7pm UTC) in the last 7 days?"

"Show me all tags applied to columns in HRZN_DB, listed by tag value."

"Which roles have the APPLY MASKING POLICY privilege on my account?"

"Show the role hierarchy for HRZN_DATA_GOVERNOR."
```

Each prompt generates SQL that queries `ACCOUNT_USAGE` automatically. The SQL equivalents in the lab script let you verify and learn what the skill generated.

**Key Takeaways:**

| Skill | Key Value |
|-------|-----------|
| Maturity Assessment | Scores governance coverage without SQL expertise |
| Classification | Runs `SYSTEM$CLASSIFY`, explains detections in plain English |
| Policy Creation | Generates best-practice policies; flags `CURRENT_ROLE()` anti-pattern |
| Compliance Audit | Answers access audit questions from `ACCOUNT_USAGE` via natural language |

**Cortex Code Tips:**
- Use fully-qualified names: `DATABASE.SCHEMA.TABLE` gives the most accurate results
- Start broad (`"health report for HRZN_DB"`) then drill in (`"which tables have PII but no policy"`)
- If `ACCOUNT_USAGE` is not yet populated, tell Cortex Code: `"Check INFORMATION_SCHEMA as ACCOUNT_USAGE may not be populated yet"`

---

## Conclusion and Resources

Congratulations on completing the Advanced Data Governance Summit HOL!

### What You Learned

| Topic | Feature | Step |
|-------|---------|------|
| Access Control | RBAC, privilege grants, role hierarchy | Step 1 |
| AI Classification | `CLASSIFICATION_PROFILE`, tag_map, BYOT pattern | Step 2 |
| Masking | Multi-type tag-based masking with propagation | Step 2 |
| Row Access | Consent-based and geographic row filtering | Step 2 |
| Advanced Policies | Aggregation and projection policies | Step 2 |
| Trust Center UI | Data Security dashboard, Entitlement Report | Step 3 |
| Audit Trail | Access History, column-level lineage | Step 4 |
| Unstructured PII | `AI_REDACT`, pre-compute + secure view pattern | Step 5 |
| Cortex Code Skills | Maturity score, policy creation, compliance audit | Step 6 |

### Clean Up

Run [`99-teardown.sql`](99-teardown.sql) to remove all lab objects from your account.

### Continue Learning

- [Snowflake Horizon Catalog](https://docs.snowflake.com/en/user-guide/snowflake-horizon)
- [Introduction to Sensitive Data Classification](https://docs.snowflake.com/en/user-guide/classify-intro)
- [Trust Center Data Security](https://docs.snowflake.com/en/user-guide/classify-ui-trust-center)
- [Masking Policies](https://docs.snowflake.com/en/user-guide/security-column-ddm-intro)
- [Row Access Policies](https://docs.snowflake.com/en/user-guide/security-row-intro)
- [Aggregation Policies](https://docs.snowflake.com/en/user-guide/aggregation-policies)
- [Projection Policies](https://docs.snowflake.com/en/user-guide/projection-policies)
- [AI_REDACT Function](https://docs.snowflake.com/en/sql-reference/functions/ai_redact)
- [Cortex Code Governance Skills](https://docs.snowflake.com/en/user-guide/governance-skills)
- [Sensitive Data Entitlement Report](https://docs.snowflake.com/en/user-guide/classify-ui-trust-center#sensitive-data-entitlement-report)

---

*Version: Summit HOL v1.0 | Author: Ankit Gupta | Copyright 2026 Snowflake Inc. All Rights Reserved*
