# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/670a23f9-831e-4e35-bc82-7d839178781b" />

# Concepts

## Claude Code

**Claude Code** is an agentic, terminal-based CLI tool developed by Anthropic that acts as an autonomous local developer right inside your workspace and command line interface.
* Instead of operating solely as a chat sidebar, Claude Code integrates directly into your local environment to inspect, edit, and manage codebases end-to-end.

**Core Capabilities**
* **Direct Workspace Access:** Reads, creates, renames, and edits files directly within your repository tree based on project rules and skills.
* **Rule & Skill Awareness:** Reads project-level configurations (like `.claude/rules/` and `.claude/skills/`) to strictly enforce workspace-specific code formatting, naming conventions, and custom generation workflows.
* **Terminal Execution & Tooling:** Executes local terminal commands, runs tests, inspects git states, and processes code searches across large repositories without requiring manual context copying.
* **Autonomous Task Solving:** Takes high-level developer prompts (e.g., generating functional database test scripts or refactoring modules), scans existing schemas/codebases, drafts solutions, and self-corrects based on local execution results or rule feedback.

# Prerequisites

## Select Execution Host, Workspace Scope, and Underlying Model

<img alt="image" src="https://github.com/user-attachments/assets/ac79f27c-f283-44f3-abdf-e3d3bd308197" />

**1. Execution Host (`This computer`)**
* Indicates that Claude Code executes locally on your host system rather than on a remote server.
* Grants access to local development tools, terminal environments, and file system permissions.

**2. Workspace Scope (`ai_claude`)**
* Sets the active working directory for the agent session.
* Allows Claude to read local workspace configurations (e.g., `.claude/rules/SQL-style.md` and `.claude/skills/create-migration-test/SKILL.md`) and modify project files directly.

**3. Underlying Model (`Sonnet 5.5`)**
* Specifies the LLM driving the agent's reasoning and code generation capabilities.
* Combines agentic coding abilities with high context processing to handle file creation, multi-step execution, and adherence to local project guidelines.

# Define and Use Claude Code Custom Agent Skills

## File Structure

```text
ai_claude/
├── .claude/                                  # Agent Governance Directory
│   ├── CLAUDE.md                             # Central Instruction Hub (Project Entrypoint)
│   ├── rules/
│   │   └── SQL-style.md                      # Code Formatting & Style Rules
│   └── skills/
│       ├── create-migration-test/
│       │   └── SKILL.md                      # Migration & Functional Test Generator Skill
│       └── generate-jira-content/
│           └── SKILL.md                      # Jira Tickets & User Stories Generator Skill
│
└── migrations/
    └── snowflake/                            # Database Artifacts & Test Scripts
        ├── V1.0.0__TABLES.sql                # Versioned DDL Migration Scripts
        ├── R__SP_PROCESS_MONTHLY_INVOICES.sql# Repeatable Stored Procedure Definitions
        └── A__TF_*.SQL                       # Automated 3-Phase Functional Tests
```

## Central Instruction Hub (Project Entrypoint)

Central Instruction Hub (.claude/CLAUDE.md) is the primary configuration file that automatically runs as the entry point whenever Claude Code or Claude Desktop initializes within your project directory.
* It defines how the AI agent operates in your workspace by acting as the main steering center that directs Claude to your project's rules, commands, and skills.

.claude\CLAUDE.md

```md
# Project Guidelines: Snowflake Migrations & Testing

## Overview
Automated Snowflake migration management and functional test generator.

## Key Rules
- Always strictly adhere to `.claude/rules/SQL-style.md` for all SQL syntax, formatting, and casing.
- Test files generated in `migrations/snowflake/` MUST use all-caps filenames matching `A__TF_<PROCEDURE_NAME>.SQL`.

## Quick Commands
- SQL Style Guidelines: `.claude/rules/SQL-style.md`
- Test Generation Skill: `.claude/skills/create-migration-test/SKILL.md`
- Jira Generation Skill: `.claude/skills/generate-jira-content/SKILL.md`
```

## Code Formatting & Style Rules

.claude\rules\SQL-style.md

```md
# SQL Style & Formatting Guidelines

Apply these conventions to all SQL queries, migration scripts, and stored procedure definitions:

## Formatting Rules
- **Keywords:** Use uppercase for all SQL keywords (`SELECT`, `FROM`, `WHERE`, `JOIN`, `GROUP BY`).
- **Identifiers:** Use lowercase snake_case for column names, table names, and alias identifiers.
- **Indentation:** Use 2 spaces per indentation level.
- **Commas:** Use TRAILING commas at the end of each line in `SELECT` lists and column definitions.
- **Section Headers:** Every phase comment must begin with a triple slash prefix, e.g., `-- /// SETUP`, `-- /// EXECUTION`, `-- /// ASSERTION`, `-- /// CLEANUP`.

## Snowflake Best Practices
- Prefer `QUALIFY` over nested subqueries for window functions.
- Use explicit data type casting (`CAST(x AS TYPE)` or `x::TYPE`) rather than implicit conversion.
- Always use fully qualified table names (`DATABASE.SCHEMA.TABLE_NAME`) in migration scripts.
```

## Define Claude Code Custom Agent Skills

### Migration & Functional Test Generator Skill

.claude\skills\create-migration-test\SKILL.md

```md
---
name: create-migration-test
description: Generate a Snowflake A__TF*.sql functional test for a migration or stored procedure.
---

# Skill: create-migration-test

## When to invoke

Use this skill when asked to:
- Add tests for a new or changed stored procedure
- Add tests for a new migration file
- Expand coverage in an existing `A__TF*.sql` file
- Verify a JSON contract produced by a stored procedure

## Step 1 – Orient

1. Identify the stored procedure or migration script being tested.
2. File Naming Rule (STRICT): Always write and save the target test file under `migrations/snowflake/` using **ALL UPPERCASE LETTERS** for the filename and extension: `A__TF_<PROCEDURE_NAME>.SQL` (e.g., `A__TF_SP_VALIDATE_PAYROLL_BALANCES.SQL` or `A__TF_SP_PROCESS_MONTHLY_INVOICES.SQL`). Never use lowercase or mixed-case characters in the file path or filename.
3. Read the schema requirements, input arguments, and expected return format (e.g., JSON response).

## Step 2 – Draft the Functional Test

1. Structure the test script with clear setup, execution, and assertion phases:
   - **Setup:** Create temporary test tables or populate test fixtures.
   - **Execution:** Call the target stored procedure using standard test inputs.
   - **Assertion:** Compare actual outputs against expected JSON or table contracts using `ASSERT` or conditional checking.
2. Ensure clean cleanup logic at the end of the test execution block.
```

### Jira Tickets & User Stories Generator Skill

```md
---
name: generate-jira-content
description: Generate structured Jira tickets, epics, user stories, acceptance criteria, and bug reports following team standards.
---

# Skill: generate-jira-content

## When to invoke

Use this skill when asked to:
- Draft a Jira Epic, User Story, Task, or Bug report
- Generate Acceptance Criteria (Gherkin or BDD style) for a technical task
- Convert code changes, database migrations, or feature designs into Jira ticket descriptions
- Structure sprint migration tasks or database refactoring work items

## Step 1 – Determine Ticket Type & Context

1. Identify the requested issue type: **Epic**, **Story**, **Task**, or **Bug**.
2. Identify target components, affected systems (e.g., Snowflake, APIs, UI), and dependencies.

## Step 2 – Format Content

Apply standard Jira visual markup syntax (`h2.`, `*bold*`, `#` numbered lists) according to the templates below.

### User Story / Task Template
> ```jira
h2. Summary
[Brief, actionable title following convention: [Component] Action/Goal]

h2. Description
*As a* [role/system],
*I want* [action/capability],
*So that* [business value/outcome].

h2. Technical Details / Scope
- Database Objects: `FINANCE_DB.BILLING.*`
- Target Files: `migrations/snowflake/`
- Context: [Brief technical background or schema impact]

h2. Acceptance Criteria
# [ ] AC1: Given [initial state], when [action occurs], then [expected result].
# [ ] AC2: Given [initial state], when [action occurs], then [expected result].

h2. Definition of Done
- [ ] Database migration scripts (`V*` or `R*`) committed.
- [ ] Functional test file (`A__TF_*.SQL`) generated and verified.
- [ ] Code adheres to project rules (`SQL-style.md`).
> ```

### Bug Report Template
> ```jira
h2. Summary
[Bug] Short description of unexpected behavior

h2. Expected Behavior
Clear statement of expected behavior.

h2. Actual Behavior
Description of observed failure or error output.

h2. Steps to Reproduce
# Step 1
# Step 2
# Step 3

h2. Root Cause / Fix Notes
[Optional technical analysis or relevant file locations]
> ```

## Step 3 – Delivery Checklist

- Ensure issue key formatting uses valid Jira markup (`h2.`, `*bold*`, `#` numbered lists).
- Ensure acceptance criteria are explicit, testable, and aligned with project definition of done standards.
```

## Database Artifacts & Test Scripts

### Versioned DDL Migration Scripts

migrations\snowflake\V1.0.0__TABLES.sql

```sql
-- Create INVOICES table
CREATE TABLE IF NOT EXISTS FINANCE_DB.BILLING.INVOICES (
  invoice_id NUMBER(38, 0) NOT NULL,
  customer_id NUMBER(38, 0) NOT NULL,
  billing_month DATE NOT NULL,
  subtotal NUMBER(38, 2) DEFAULT 0.00,
  discount_rate NUMBER(5, 4) DEFAULT 0.0000,
  discount_amount NUMBER(38, 2) DEFAULT 0.00,
  tax_rate NUMBER(5, 4) DEFAULT 0.0000,
  tax_amount NUMBER(38, 2) DEFAULT 0.00,
  total_amount NUMBER(38, 2) DEFAULT 0.00,
  created_at TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
  updated_at TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
  CONSTRAINT pk_invoices PRIMARY KEY (invoice_id)
);

-- Create INVOICE_LINES table
CREATE TABLE IF NOT EXISTS FINANCE_DB.BILLING.INVOICE_LINES (
  line_id NUMBER(38, 0) NOT NULL,
  invoice_id NUMBER(38, 0) NOT NULL,
  item_description VARCHAR(255),
  quantity NUMBER(38, 0) DEFAULT 1,
  unit_price NUMBER(38, 2) DEFAULT 0.00,
  amount NUMBER(38, 2) DEFAULT 0.00,
  created_at TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
  CONSTRAINT pk_invoice_lines PRIMARY KEY (line_id),
  CONSTRAINT fk_invoice_lines_invoices FOREIGN KEY (invoice_id) REFERENCES FINANCE_DB.BILLING.INVOICES (invoice_id)
);
```

### Repeatable Stored Procedure Definitions

migrations\snowflake\R__SP_PROCESS_MONTHLY_INVOICES.sql

```sql
CREATE OR REPLACE PROCEDURE FINANCE_DB.BILLING.SP_PROCESS_MONTHLY_INVOICES(
  BILLING_MONTH DATE
)
RETURNS VARIANT
LANGUAGE SQL
AS
$$
DECLARE
  v_rows_processed INT DEFAULT 0;
  v_result VARIANT;
BEGIN
  -- Update subtotal, discount_amount, tax_amount, and total_amount for all invoices in the given billing month
  UPDATE FINANCE_DB.BILLING.INVOICES AS inv
  SET
    subtotal = COALESCE(line_summary.calc_subtotal, 0.00),
    discount_amount = ROUND(COALESCE(line_summary.calc_subtotal, 0.00) * COALESCE(inv.discount_rate, 0.00), 2),
    tax_amount = ROUND((COALESCE(line_summary.calc_subtotal, 0.00) - ROUND(COALESCE(line_summary.calc_subtotal, 0.00) * COALESCE(inv.discount_rate, 0.00), 2)) * COALESCE(inv.tax_rate, 0.00), 2),
    total_amount = (COALESCE(line_summary.calc_subtotal, 0.00) - ROUND(COALESCE(line_summary.calc_subtotal, 0.00) * COALESCE(inv.discount_rate, 0.00), 2)) + ROUND((COALESCE(line_summary.calc_subtotal, 0.00) - ROUND(COALESCE(line_summary.calc_subtotal, 0.00) * COALESCE(inv.discount_rate, 0.00), 2)) * COALESCE(inv.tax_rate, 0.00), 2),
    updated_at = CURRENT_TIMESTAMP()
  FROM (
    SELECT
      invoice_id,
      SUM(amount)::NUMBER(38, 2) AS calc_subtotal
    FROM FINANCE_DB.BILLING.INVOICE_LINES
    GROUP BY invoice_id
  ) AS line_summary
  WHERE inv.invoice_id = line_summary.invoice_id
    AND DATE_TRUNC('MONTH', inv.billing_month) = DATE_TRUNC('MONTH', :BILLING_MONTH);

  v_rows_processed := SQLROWCOUNT;

  -- Handle invoices with no lines (set amounts to 0.00 rather than NULL)
  UPDATE FINANCE_DB.BILLING.INVOICES
  SET
    subtotal = 0.00,
    discount_amount = 0.00,
    tax_amount = 0.00,
    total_amount = 0.00,
    updated_at = CURRENT_TIMESTAMP()
  WHERE DATE_TRUNC('MONTH', billing_month) = DATE_TRUNC('MONTH', :BILLING_MONTH)
    AND invoice_id NOT IN (
      SELECT DISTINCT invoice_id 
      FROM FINANCE_DB.BILLING.INVOICE_LINES
    );

  v_result := OBJECT_CONSTRUCT(
    'status', 'SUCCESS',
    'billing_month', :BILLING_MONTH::STRING,
    'rows_processed', v_rows_processed,
    'message', 'Monthly invoices successfully calculated and updated.'
  );

  RETURN v_result;

EXCEPTION
  WHEN OTHER THEN
    RETURN OBJECT_CONSTRUCT(
      'status', 'ERROR',
      'error_code', SQLCODE,
      'message', SQLERRM
    );
END;
$$;
```

## Use Claude Code Custom Agent Skills

### Migration & Functional Test Generator Skill

**Claude Code Prompt**

```text
Create a functional test file for a stored procedure named SP_PROCESS_MONTHLY_INVOICES that checks invoice total calculations.
```

**Claude Code Response**

```md
I already have the procedure and table DDL from the repo, so I'm writing the test directly.

I created [A__TF_SP_PROCESS_MONTHLY_INVOICES.SQL](migrations/snowflake/A__TF_SP_PROCESS_MONTHLY_INVOICES.SQL). I haven't run it, because I have no Snowflake connection here. I worked out the expected values by hand from the procedure's logic in `R__SP_PROCESS_MONTHLY_INVOICES.sql`.

**Setup:** it seeds six invoices (IDs 9100001–9100006) with stale 999.00 values, so the procedure has to overwrite them:

| Invoice | Case | Expected subtotal / discount / tax / total |
|---|---|---|
| 9100001 | 10% discount and 8% tax, two lines | 150.00 / 15.00 / 10.80 / 145.80 |
| 9100002 | no discount, no tax | 39.98 / 0.00 / 0.00 / 39.98 |
| 9100003 | rounding (7.5% discount, 8.25% tax) | 33.33 / 2.50 / 2.54 / 33.37 |
| 9100004 | no lines | all reset to 0.00 |
| 9100005 | a different billing month | unchanged at 777.00 |
| 9100006 | billing date 2099-01-20 (not the 1st) | 200.00 / 40.00 / 16.00 / 176.00 |

**Execution and assertions:**
- It calls the procedure with `2099-01-15`.
- It checks that `status` is `SUCCESS`, that `rows_processed` is 4 (invoices with lines in the month; the line-less 9100004 is not counted), and that `billing_month` is echoed back.
- It compares every invoice's amounts against the expected table above.
- It checks that total = subtotal − discount + tax for each processed invoice.
- It checks that the invoice lines are unchanged.
- It runs the procedure a second time and checks that `rows_processed` is still 4 and the total across the six invoices is still 1172.15.

**Cleanup:** it deletes the lines, then the invoices, and returns `PASS` or `FAIL: <reasons>`.

The test inserts rows with explicit values for every column except `created_at` and `updated_at`, which take their defaults. I used lowercase snake_case for identifiers, matching the existing style.
```

**Output: Automated 3-Phase Functional Tests**

migrations\snowflake\A__TF_SP_PROCESS_MONTHLY_INVOICES.SQL

```sql
-- Functional test: SP_PROCESS_MONTHLY_INVOICES
-- Verifies the invoice total calculations for a billing month.
--
-- Rules under test (from R__SP_PROCESS_MONTHLY_INVOICES.sql):
--   subtotal        = SUM(invoice_lines.amount)
--   discount_amount = ROUND(subtotal * discount_rate, 2)
--   tax_amount      = ROUND((subtotal - discount_amount) * tax_rate, 2)
--   total_amount    = subtotal - discount_amount + tax_amount
--   invoices with no lines are reset to 0.00; invoices in other months are untouched
--   rows_processed  = invoices in the month that have at least one line
--
-- Test data: invoice_id 9100001..9100006, line_id 9100001..9100007, billing months 2099-01 and 2099-02.

-- /// SETUP
DELETE FROM finance_db.billing.invoice_lines WHERE invoice_id BETWEEN 9100001 AND 9100006;
DELETE FROM finance_db.billing.invoices WHERE invoice_id BETWEEN 9100001 AND 9100006;

-- Calculated columns are seeded with stale values (999.00) so the procedure must overwrite them
INSERT INTO finance_db.billing.invoices (
  invoice_id,
  customer_id,
  billing_month,
  subtotal,
  discount_rate,
  discount_amount,
  tax_rate,
  tax_amount,
  total_amount
)
VALUES
  -- 1: discount and tax, two lines
  (9100001, 1, '2099-01-01'::DATE, 999.00, 0.1000, 999.00, 0.0800, 999.00, 999.00),
  -- 2: no discount, no tax
  (9100002, 2, '2099-01-01'::DATE, 999.00, 0.0000, 999.00, 0.0000, 999.00, 999.00),
  -- 3: rounding of discount and tax to cents
  (9100003, 3, '2099-01-01'::DATE, 999.00, 0.0750, 999.00, 0.0825, 999.00, 999.00),
  -- 4: no lines, must be reset to 0.00
  (9100004, 4, '2099-01-01'::DATE, 999.00, 0.1000, 999.00, 0.0800, 999.00, 999.00),
  -- 5: another billing month, must not be touched
  (9100005, 5, '2099-02-01'::DATE, 777.00, 0.1000, 0.00, 0.0800, 0.00, 777.00),
  -- 6: billing_month not on the first of the month, still in January
  (9100006, 6, '2099-01-20'::DATE, 999.00, 0.2000, 999.00, 0.1000, 999.00, 999.00);

INSERT INTO finance_db.billing.invoice_lines (
  line_id,
  invoice_id,
  item_description,
  quantity,
  unit_price,
  amount
)
VALUES
  (9100001, 9100001, 'Item A', 1, 100.00, 100.00),
  (9100002, 9100001, 'Item B', 1, 50.00, 50.00),
  (9100003, 9100002, 'Item C', 2, 19.99, 39.98),
  (9100004, 9100003, 'Item D', 1, 33.33, 33.33),
  (9100005, 9100005, 'Item E', 1, 100.00, 100.00),
  (9100006, 9100006, 'Item F', 4, 50.00, 200.00);

-- /// EXECUTION
EXECUTE IMMEDIATE $$
DECLARE
  result VARIANT;
  failures ARRAY DEFAULT ARRAY_CONSTRUCT();
  mismatches VARCHAR;
BEGIN
  -- Mid-month input date also proves the procedure matches on billing month, not exact date
  CALL finance_db.billing.sp_process_monthly_invoices('2099-01-15'::DATE) INTO :result;

  -- /// ASSERTION
  -- Contract
  IF (result:status::VARCHAR IS DISTINCT FROM 'SUCCESS') THEN
    failures := ARRAY_APPEND(:failures, 'expected status SUCCESS, got ' || COALESCE(result:status::VARCHAR, 'NULL'));
  END IF;
  IF (result:rows_processed::NUMBER IS DISTINCT FROM 4) THEN
    failures := ARRAY_APPEND(:failures, 'expected rows_processed 4, got ' || COALESCE(result:rows_processed::VARCHAR, 'NULL'));
  END IF;
  IF (result:billing_month::VARCHAR IS DISTINCT FROM '2099-01-15') THEN
    failures := ARRAY_APPEND(:failures, 'expected billing_month 2099-01-15, got ' || COALESCE(result:billing_month::VARCHAR, 'NULL'));
  END IF;

  -- Calculated amounts for every test invoice (9100004 = line-less reset, 9100005 = untouched other month)
  SELECT LISTAGG(i.invoice_id::VARCHAR, ',') WITHIN GROUP (ORDER BY i.invoice_id)
  INTO :mismatches
  FROM finance_db.billing.invoices AS i
  INNER JOIN (
    SELECT
      column1::NUMBER AS invoice_id,
      column2::NUMBER(38, 2) AS subtotal,
      column3::NUMBER(38, 2) AS discount_amount,
      column4::NUMBER(38, 2) AS tax_amount,
      column5::NUMBER(38, 2) AS total_amount
    FROM VALUES
      (9100001, 150.00, 15.00, 10.80, 145.80),
      (9100002, 39.98, 0.00, 0.00, 39.98),
      (9100003, 33.33, 2.50, 2.54, 33.37),
      (9100004, 0.00, 0.00, 0.00, 0.00),
      (9100005, 777.00, 0.00, 0.00, 777.00),
      (9100006, 200.00, 40.00, 16.00, 176.00)
  ) AS e
    ON i.invoice_id = e.invoice_id
  WHERE i.subtotal IS DISTINCT FROM e.subtotal
    OR i.discount_amount IS DISTINCT FROM e.discount_amount
    OR i.tax_amount IS DISTINCT FROM e.tax_amount
    OR i.total_amount IS DISTINCT FROM e.total_amount;
  IF (mismatches IS NOT NULL) THEN
    failures := ARRAY_APPEND(:failures, 'wrong amounts for invoice_id: ' || mismatches);
  END IF;

  -- Invariant: total = subtotal - discount + tax for every processed invoice
  SELECT LISTAGG(invoice_id::VARCHAR, ',') WITHIN GROUP (ORDER BY invoice_id)
  INTO :mismatches
  FROM finance_db.billing.invoices
  WHERE invoice_id BETWEEN 9100001 AND 9100006
    AND invoice_id <> 9100005
    AND total_amount IS DISTINCT FROM (subtotal - discount_amount + tax_amount);
  IF (mismatches IS NOT NULL) THEN
    failures := ARRAY_APPEND(:failures, 'total <> subtotal - discount + tax for invoice_id: ' || mismatches);
  END IF;

  -- The procedure must not modify invoice lines
  SELECT COUNT(*)::VARCHAR
  INTO :mismatches
  FROM finance_db.billing.invoice_lines
  WHERE invoice_id BETWEEN 9100001 AND 9100006;
  IF (mismatches <> '6') THEN
    failures := ARRAY_APPEND(:failures, 'invoice_lines changed, expected 6 rows, got ' || mismatches);
  END IF;

  -- Idempotency: a second run must give the same result and amounts
  CALL finance_db.billing.sp_process_monthly_invoices('2099-01-01'::DATE) INTO :result;
  IF (result:rows_processed::NUMBER IS DISTINCT FROM 4) THEN
    failures := ARRAY_APPEND(:failures, 'second run expected rows_processed 4, got ' || COALESCE(result:rows_processed::VARCHAR, 'NULL'));
  END IF;
  SELECT SUM(total_amount)::VARCHAR
  INTO :mismatches
  FROM finance_db.billing.invoices
  WHERE invoice_id BETWEEN 9100001 AND 9100006;
  IF (mismatches IS DISTINCT FROM '1172.15') THEN
    failures := ARRAY_APPEND(:failures, 'second run total_amount sum expected 1172.15, got ' || COALESCE(mismatches, 'NULL'));
  END IF;

  -- /// CLEANUP
  DELETE FROM finance_db.billing.invoice_lines WHERE invoice_id BETWEEN 9100001 AND 9100006;
  DELETE FROM finance_db.billing.invoices WHERE invoice_id BETWEEN 9100001 AND 9100006;

  IF (ARRAY_SIZE(failures) > 0) THEN
    RETURN 'FAIL: ' || ARRAY_TO_STRING(failures, '; ');
  END IF;
  RETURN 'PASS: sp_process_monthly_invoices totals verified';
END;
$$;
```

### Jira Tickets & User Stories Generator Skill

**Claude Code Prompt**

```text
Draft a Jira story for adding the SP_PROCESS_MONTHLY_INVOICES stored procedure and its corresponding migration test.
```

**Claude Code Response**

```jira
h2. Summary
[Snowflake / Billing] Add SP_PROCESS_MONTHLY_INVOICES stored procedure and functional test

h2. Description
*As a* billing platform engineer,
*I want* a stored procedure that recalculates invoice amounts for a given billing month, with a functional test that verifies the calculations,
*So that* monthly invoice totals are computed consistently in Snowflake and regressions are caught automatically.

h2. Technical Details / Scope
- Database Objects: `FINANCE_DB.BILLING.INVOICES`, `FINANCE_DB.BILLING.INVOICE_LINES`, `FINANCE_DB.BILLING.SP_PROCESS_MONTHLY_INVOICES(BILLING_MONTH DATE)`
- Target Files:
-- `migrations/snowflake/V1.0.0__TABLES.sql` (table DDL)
-- `migrations/snowflake/R__SP_PROCESS_MONTHLY_INVOICES.sql` (procedure)
-- `migrations/snowflake/A__TF_SP_PROCESS_MONTHLY_INVOICES.SQL` (functional test)
- Context: The procedure returns a VARIANT with `status`, `billing_month`, `rows_processed` and `message`. On failure it returns `status = ERROR` with `error_code` and `message`. Calculation rules:
-- subtotal = SUM(invoice_lines.amount)
-- discount_amount = ROUND(subtotal * discount_rate, 2)
-- tax_amount = ROUND((subtotal - discount_amount) * tax_rate, 2)
-- total_amount = subtotal - discount_amount + tax_amount
-- Invoices with no lines are reset to 0.00. Invoices in other months are not modified.

h2. Acceptance Criteria
# [ ] AC1: Given invoices with lines in the billing month, when the procedure is called with any date in that month, then subtotal, discount_amount, tax_amount and total_amount are recalculated per the rules above.
# [ ] AC2: Given discount and tax values that do not divide evenly into cents, when the procedure runs, then each is rounded to 2 decimal places and total = subtotal - discount + tax.
# [ ] AC3: Given an invoice in the month with no lines, when the procedure runs, then all four amounts are set to 0.00 (not NULL).
# [ ] AC4: Given an invoice in a different billing month, when the procedure runs, then its values are unchanged.
# [ ] AC5: Given a successful run, then the result has `status = SUCCESS`, the echoed `billing_month`, and `rows_processed` equal to the number of invoices in the month that have at least one line.
# [ ] AC6: Given the procedure is run twice for the same month, then the second run produces identical amounts and `rows_processed`.
# [ ] AC7: Given the test file is executed, then it seeds its own fixtures, asserts the above, removes its test data, and returns `PASS` or `FAIL` with the reasons.

h2. Definition of Done
- [ ] Database migration scripts (`V*` or `R*`) committed.
- [ ] Functional test file (`A__TF_SP_PROCESS_MONTHLY_INVOICES.SQL`) generated and verified against Snowflake.
- [ ] Code adheres to project rules (`SQL-style.md`).
```

I left out assignee, story points and sprint, since I don't know them. I can create the ticket in Jira if you give me the project key.











