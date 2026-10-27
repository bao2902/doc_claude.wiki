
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

# Use Claude Code to generate Snowflake Functional Test Script

## Directory & File Architecture

```text
ai_claude/
├── .claude/
│   ├── rules/
│   │   └── SQL-style.md                    # Global SQL formatting & Snowflake best practices
│   └── skills/
│       └── create-migration-test/
│           └── SKILL.md                    # Custom skill defining workflow & test script rules
└── migrations/
    └── snowflake/
        ├── V1.0.0__TABLES.sql              # Versioned DDL table definitions
        ├── R__SP_PROCESS_MONTHLY_INVOICES.sql # Repeatable stored procedure definition
        └── A__TF_SP_*.sql                  # Functional test scripts generated via skill
```

## Global SQL formatting & Snowflake best practices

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

## Custom skill defining workflow & test script rules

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

## Versioned DDL table definitions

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

## Repeatable stored procedure definition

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

## Functional test scripts generated via skill

### Claude Code Prompt and Response

**Prompt**

```text
Create a functional test file for SP_VALIDATE_PAYROLL_BALANCES.
```

**Response**

```md
I created the test file, but I haven't run it. [A__TF_SP_VALIDATE_PAYROLL_BALANCES.SQL](migrations/snowflake/A__TF_SP_VALIDATE_PAYROLL_BALANCES.SQL) uses the uppercase filename the skill requires.

**The procedure and tables are assumed.** The repo has no `SP_VALIDATE_PAYROLL_BALANCES` definition and no payroll tables. I wrote the test against this guessed contract, which is listed in the file header:
- **Procedure:** `finance_db.payroll.sp_validate_payroll_balances(pay_period DATE)` returns a VARIANT.
- **Tables:** `employee_pay` and `pay_distributions`.
- **Rule:** an employee is balanced when the sum of their distributions equals `net_pay` exactly.
- **Returned keys:** `status`, `employees_checked`, `employees_balanced`, `employees_unbalanced` and `unbalanced_employee_ids`.

Please check these against the real objects and adjust the names and keys.

**Where the content came from.** It restores the version that was committed in `HEAD` (lowercase `.sql`), which your working tree showed as deleted. I kept that content and changed only the filename casing and the formatting of one `SELECT` list. On Windows the old and new names may show up as a delete plus an untracked file in git.

**What it tests:**
- **Setup:** seeds five employees in the 2099-01 pay period:
  - two balanced employees
  - one short by a cent
  - one over-distributed
  - one with no distributions

  A sixth employee in 2099-02 must not be counted.
- **Execution:** calls the procedure with a mid-month date.
- **Assertions:**
  - the returned keys are present
  - the counts and unbalanced employee IDs are right
  - the distributions table is unchanged (the procedure should be read-only)
  - a second run gives the same counts
- **Cleanup:** deletes the test rows, and the script returns `PASS` or `FAIL` with the failure messages.

I used lowercase snake_case for identifiers, following the style rule and the previous version.
```

### Output

migrations\snowflake\A__TF_SP_VALIDATE_PAYROLL_BALANCES.sql

```sql
-- Functional test: SP_VALIDATE_PAYROLL_BALANCES
-- Verifies that each employee's pay distributions add up to their net pay.
--
-- ASSUMPTIONS (no payroll DDL or procedure exists in the repo yet; adjust to match the real objects):
--   * Procedure: finance_db.payroll.sp_validate_payroll_balances(pay_period DATE) RETURNS VARIANT
--   * Reads:     finance_db.payroll.employee_pay (employee_id, pay_period, gross_pay, tax_withheld, deductions, net_pay)
--                finance_db.payroll.pay_distributions (distribution_id, employee_id, pay_period, account_type, amount)
--   * Rule:      net_pay = gross_pay - tax_withheld - deductions
--                an employee is balanced when SUM(pay_distributions.amount) = net_pay exactly (no tolerance)
--   * Contract:  { status, pay_period, employees_checked, employees_balanced, employees_unbalanced,
--                  unbalanced_employee_ids, message }
--   * The procedure is read-only: it must not modify either table.
--
-- Test data: employee_id 9000001..9000006, distribution_id 9000001..9000007, pay periods 2099-01 and 2099-02.

-- /// SETUP
DELETE FROM finance_db.payroll.pay_distributions WHERE employee_id BETWEEN 9000001 AND 9000006;
DELETE FROM finance_db.payroll.employee_pay WHERE employee_id BETWEEN 9000001 AND 9000006;

INSERT INTO finance_db.payroll.employee_pay (
  employee_id,
  pay_period,
  gross_pay,
  tax_withheld,
  deductions,
  net_pay
)
VALUES
  -- 1: balanced, net pay split across two accounts
  (9000001, '2099-01-01'::DATE, 5000.00, 1000.00, 500.00, 3500.00),
  -- 2: balanced, single account
  (9000002, '2099-01-01'::DATE, 4000.00, 800.00, 200.00, 3000.00),
  -- 3: unbalanced by one cent (under-distributed)
  (9000003, '2099-01-01'::DATE, 4000.00, 800.00, 200.00, 3000.00),
  -- 4: unbalanced, over-distributed
  (9000004, '2099-01-01'::DATE, 2500.00, 400.00, 100.00, 2000.00),
  -- 5: unbalanced, no distributions at all
  (9000005, '2099-01-01'::DATE, 1200.00, 150.00, 50.00, 1000.00),
  -- 6: unbalanced but in another pay period, must not be counted
  (9000006, '2099-02-01'::DATE, 1200.00, 150.00, 50.00, 1000.00);

INSERT INTO finance_db.payroll.pay_distributions (
  distribution_id,
  employee_id,
  pay_period,
  account_type,
  amount
)
VALUES
  (9000001, 9000001, '2099-01-01'::DATE, 'CHECKING', 3000.00),
  (9000002, 9000001, '2099-01-01'::DATE, 'SAVINGS', 500.00),
  (9000003, 9000002, '2099-01-01'::DATE, 'CHECKING', 3000.00),
  (9000004, 9000003, '2099-01-01'::DATE, 'CHECKING', 2999.99),
  (9000005, 9000004, '2099-01-01'::DATE, 'CHECKING', 1500.00),
  (9000006, 9000004, '2099-01-01'::DATE, 'SAVINGS', 600.00),
  (9000007, 9000006, '2099-02-01'::DATE, 'CHECKING', 100.00);

-- /// EXECUTION
EXECUTE IMMEDIATE $$
DECLARE
  result VARIANT;
  failures ARRAY DEFAULT ARRAY_CONSTRUCT();
  distribution_count NUMBER;
  distribution_total NUMBER(38, 2);
  unbalanced_ids VARCHAR;
BEGIN
  -- Mid-month input date also proves the procedure matches on pay period, not exact date
  CALL finance_db.payroll.sp_validate_payroll_balances('2099-01-15'::DATE) INTO :result;

  -- /// ASSERTION
  -- Contract shape
  IF (result:status IS NULL) THEN
    failures := ARRAY_APPEND(:failures, 'missing key: status');
  END IF;
  IF (result:employees_checked IS NULL) THEN
    failures := ARRAY_APPEND(:failures, 'missing key: employees_checked');
  END IF;
  IF (result:employees_balanced IS NULL) THEN
    failures := ARRAY_APPEND(:failures, 'missing key: employees_balanced');
  END IF;
  IF (result:employees_unbalanced IS NULL) THEN
    failures := ARRAY_APPEND(:failures, 'missing key: employees_unbalanced');
  END IF;
  IF (result:unbalanced_employee_ids IS NULL) THEN
    failures := ARRAY_APPEND(:failures, 'missing key: unbalanced_employee_ids');
  END IF;

  -- Contract values
  IF (result:status::VARCHAR <> 'SUCCESS') THEN
    failures := ARRAY_APPEND(:failures, 'expected status SUCCESS, got ' || COALESCE(result:status::VARCHAR, 'NULL'));
  END IF;
  IF (result:employees_checked::NUMBER <> 5) THEN
    failures := ARRAY_APPEND(:failures, 'expected employees_checked 5, got ' || COALESCE(result:employees_checked::VARCHAR, 'NULL'));
  END IF;
  IF (result:employees_balanced::NUMBER <> 2) THEN
    failures := ARRAY_APPEND(:failures, 'expected employees_balanced 2, got ' || COALESCE(result:employees_balanced::VARCHAR, 'NULL'));
  END IF;
  IF (result:employees_unbalanced::NUMBER <> 3) THEN
    failures := ARRAY_APPEND(:failures, 'expected employees_unbalanced 3, got ' || COALESCE(result:employees_unbalanced::VARCHAR, 'NULL'));
  END IF;

  -- Exactly employees 3 (one cent short), 4 (over) and 5 (no distributions) are flagged; 6 is another period
  SELECT ARRAY_TO_STRING(ARRAY_SORT(:result:unbalanced_employee_ids::ARRAY), ',')
  INTO :unbalanced_ids;
  IF (unbalanced_ids IS DISTINCT FROM '9000003,9000004,9000005') THEN
    failures := ARRAY_APPEND(:failures, 'expected unbalanced ids 9000003,9000004,9000005, got ' || COALESCE(unbalanced_ids, 'NULL'));
  END IF;

  -- Read-only: distributions must be exactly as seeded (7 rows, total 11699.99)
  SELECT
    COUNT(*),
    SUM(amount)::NUMBER(38, 2)
  INTO :distribution_count, :distribution_total
  FROM finance_db.payroll.pay_distributions
  WHERE employee_id BETWEEN 9000001 AND 9000006;
  IF (distribution_count <> 7) THEN
    failures := ARRAY_APPEND(:failures, 'distribution rows changed, expected 7, got ' || distribution_count::VARCHAR);
  END IF;
  IF (distribution_total <> 11699.99::NUMBER(38, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'distribution total changed, expected 11699.99, got ' || COALESCE(distribution_total::VARCHAR, 'NULL'));
  END IF;

  -- Idempotency: a second run must give the same counts
  CALL finance_db.payroll.sp_validate_payroll_balances('2099-01-01'::DATE) INTO :result;
  IF (result:employees_checked::NUMBER <> 5 OR result:employees_unbalanced::NUMBER <> 3) THEN
    failures := ARRAY_APPEND(:failures, 'second run gave different counts: ' || result::VARCHAR);
  END IF;

  -- /// CLEANUP
  DELETE FROM finance_db.payroll.pay_distributions WHERE employee_id BETWEEN 9000001 AND 9000006;
  DELETE FROM finance_db.payroll.employee_pay WHERE employee_id BETWEEN 9000001 AND 9000006;

  IF (ARRAY_SIZE(failures) > 0) THEN
    RETURN 'FAIL: ' || ARRAY_TO_STRING(failures, '; ');
  END IF;
  RETURN 'PASS: sp_validate_payroll_balances pay distributions verified';
END;
$$;
```



