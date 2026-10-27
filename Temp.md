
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
2. Locate the existing target test file in `migrations/snowflake/` named using the pattern `A__TF_<procedure_name>.sql`.
3. Read the schema requirements, input arguments, and expected return format (e.g., JSON response).

## Step 2 – Draft the Functional Test

1. Structure the test script with clear setup, execution, and assertion phases:
   - **Setup:** Create temporary test tables or populate test fixtures.
   - **Execution:** Call the target stored procedure using standard test inputs.
   - **Assertion:** Compare actual outputs against expected JSON or table contracts using `ASSERT` or conditional checking.
2. Ensure clean cleanup logic at the end of the test execution block.
```

Prompt

```text
Create a functional test file for a stored procedure named SP_PROCESS_MONTHLY_INVOICES that checks invoice total calculations.
```

```md
I created [A__TF_sp_process_monthly_invoices.sql](migrations/snowflake/A__TF_sp_process_monthly_invoices.sql). I haven't run it. As before, there's no procedure definition in the repo, so the schema and formulas are my assumptions.

**What the test checks**
- **Multi-line invoice with tax:** subtotal 25.50, tax 2.55, total 28.05.
- **Discount applied before tax:** 300.00 less 30.00 discount, plus 27.00 tax, gives 297.00.
- **Invoice with no lines:** total is `0.00`, not NULL.
- **Tax rounding:** 10.05 × 10% = 1.005 rounds to 1.01, so the total is 11.06.
- **Idempotency:** a second run leaves the totals unchanged.

Setup uses invoice IDs 9000001–9000004 and billing month 2099-01-01. Cleanup deletes those rows before the script returns `PASS` or `FAIL: <reasons>`.

**Style:** I followed the updated `SQL-style.md`. Column lists have trailing commas, phase headers use `-- /// SETUP`, `-- /// EXECUTION + ASSERTION` and `-- /// CLEANUP`, and tables are fully qualified. I merged execution and assertion into one header because they share a single scripting block.

**Assumptions to check**
- The procedure is `finance_db.billing.sp_process_monthly_invoices(billing_month DATE)` and returns a VARIANT with a `status` key.
- It reads `invoice_lines` and writes `subtotal`, `discount_amount`, `tax_amount` and `total_amount` on `invoices`.
- `discount_rate` and `tax_rate` are columns on `invoices`.
- Tax is calculated on the discounted amount.
- Tax and discount are rounded to 2 decimals, with halves rounded up.

**Earlier file:** `A__TF_sp_sync_customer_profiles.sql` still uses leading commas and has no `-- ///` headers, so it no longer matches the updated rules. I can update it if you want.
```

migrations\snowflake\A__TF_sp_process_monthly_invoices.sql

```sql
-- Functional test: SP_PROCESS_MONTHLY_INVOICES
-- Verifies invoice total calculations.
--
-- ASSUMPTIONS (adjust to match the real procedure):
--   * Procedure: finance_db.billing.sp_process_monthly_invoices(billing_month DATE) RETURNS VARIANT
--   * Reads:     finance_db.billing.invoice_lines
--   * Writes:    finance_db.billing.invoices (subtotal, discount_amount, tax_amount, total_amount)
--   * Formula:   subtotal = SUM(quantity * unit_price)
--                discount_amount = ROUND(subtotal * discount_rate, 2)
--                tax_amount = ROUND((subtotal - discount_amount) * tax_rate, 2)
--                total_amount = subtotal - discount_amount + tax_amount
--   * Test data uses invoice_id 9000001..9000004 and billing_month 2099-01-01 so it can be cleaned up safely.

-- /// SETUP
DELETE FROM finance_db.billing.invoice_lines WHERE invoice_id BETWEEN 9000001 AND 9000004;
DELETE FROM finance_db.billing.invoices WHERE invoice_id BETWEEN 9000001 AND 9000004;

INSERT INTO finance_db.billing.invoices (
  invoice_id,
  billing_month,
  discount_rate,
  tax_rate,
  subtotal,
  discount_amount,
  tax_amount,
  total_amount
)
VALUES
  (9000001, '2099-01-01'::DATE, 0.0000::NUMBER(5, 4), 0.1000::NUMBER(5, 4), NULL, NULL, NULL, NULL),
  (9000002, '2099-01-01'::DATE, 0.1000::NUMBER(5, 4), 0.1000::NUMBER(5, 4), NULL, NULL, NULL, NULL),
  (9000003, '2099-01-01'::DATE, 0.0000::NUMBER(5, 4), 0.1000::NUMBER(5, 4), NULL, NULL, NULL, NULL),
  (9000004, '2099-01-01'::DATE, 0.0000::NUMBER(5, 4), 0.1000::NUMBER(5, 4), NULL, NULL, NULL, NULL);

INSERT INTO finance_db.billing.invoice_lines (
  invoice_id,
  line_id,
  quantity,
  unit_price
)
VALUES
  -- invoice 1: multi-line, tax only
  (9000001, 1, 2::NUMBER(10, 2), 10.00::NUMBER(18, 2)),
  (9000001, 2, 1::NUMBER(10, 2), 5.50::NUMBER(18, 2)),
  -- invoice 2: discount applied before tax
  (9000002, 1, 3::NUMBER(10, 2), 100.00::NUMBER(18, 2)),
  -- invoice 3: intentionally has no lines (expected total 0.00)
  -- invoice 4: tax rounding (10.05 * 0.10 = 1.005 -> 1.01)
  (9000004, 1, 1::NUMBER(10, 2), 10.05::NUMBER(18, 2));

-- /// EXECUTION + ASSERTION
EXECUTE IMMEDIATE $$
DECLARE
  result VARIANT;
  failures ARRAY DEFAULT ARRAY_CONSTRUCT();
  actual_total NUMBER(18, 2);
  actual_subtotal NUMBER(18, 2);
  actual_discount NUMBER(18, 2);
  actual_tax NUMBER(18, 2);
BEGIN
  CALL finance_db.billing.sp_process_monthly_invoices('2099-01-01'::DATE) INTO :result;

  IF (result:status::VARCHAR <> 'SUCCESS') THEN
    failures := ARRAY_APPEND(:failures, 'expected status SUCCESS, got ' || COALESCE(result:status::VARCHAR, 'NULL'));
  END IF;

  -- Invoice 1: subtotal 25.50, tax 2.55 (rounded), total 28.05
  SELECT subtotal, discount_amount, tax_amount, total_amount
  INTO :actual_subtotal, :actual_discount, :actual_tax, :actual_total
  FROM finance_db.billing.invoices
  WHERE invoice_id = 9000001;
  IF (actual_subtotal <> 25.50::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000001 subtotal expected 25.50, got ' || COALESCE(actual_subtotal::VARCHAR, 'NULL'));
  END IF;
  IF (actual_discount <> 0.00::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000001 discount expected 0.00, got ' || COALESCE(actual_discount::VARCHAR, 'NULL'));
  END IF;
  IF (actual_tax <> 2.55::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000001 tax expected 2.55, got ' || COALESCE(actual_tax::VARCHAR, 'NULL'));
  END IF;
  IF (actual_total <> 28.05::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000001 total expected 28.05, got ' || COALESCE(actual_total::VARCHAR, 'NULL'));
  END IF;

  -- Invoice 2: subtotal 300.00, discount 30.00, tax 27.00 on discounted amount, total 297.00
  SELECT subtotal, discount_amount, tax_amount, total_amount
  INTO :actual_subtotal, :actual_discount, :actual_tax, :actual_total
  FROM finance_db.billing.invoices
  WHERE invoice_id = 9000002;
  IF (actual_subtotal <> 300.00::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000002 subtotal expected 300.00, got ' || COALESCE(actual_subtotal::VARCHAR, 'NULL'));
  END IF;
  IF (actual_discount <> 30.00::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000002 discount expected 30.00, got ' || COALESCE(actual_discount::VARCHAR, 'NULL'));
  END IF;
  IF (actual_tax <> 27.00::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000002 tax expected 27.00, got ' || COALESCE(actual_tax::VARCHAR, 'NULL'));
  END IF;
  IF (actual_total <> 297.00::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000002 total expected 297.00, got ' || COALESCE(actual_total::VARCHAR, 'NULL'));
  END IF;

  -- Invoice 3: no lines, total must be 0.00 (not NULL)
  SELECT total_amount
  INTO :actual_total
  FROM finance_db.billing.invoices
  WHERE invoice_id = 9000003;
  IF (actual_total IS NULL OR actual_total <> 0.00::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000003 total expected 0.00, got ' || COALESCE(actual_total::VARCHAR, 'NULL'));
  END IF;

  -- Invoice 4: tax rounding, subtotal 10.05, tax 1.01, total 11.06
  SELECT tax_amount, total_amount
  INTO :actual_tax, :actual_total
  FROM finance_db.billing.invoices
  WHERE invoice_id = 9000004;
  IF (actual_tax <> 1.01::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000004 tax expected 1.01, got ' || COALESCE(actual_tax::VARCHAR, 'NULL'));
  END IF;
  IF (actual_total <> 11.06::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000004 total expected 11.06, got ' || COALESCE(actual_total::VARCHAR, 'NULL'));
  END IF;

  -- Idempotency: a second run must produce identical totals
  CALL finance_db.billing.sp_process_monthly_invoices('2099-01-01'::DATE) INTO :result;
  SELECT total_amount
  INTO :actual_total
  FROM finance_db.billing.invoices
  WHERE invoice_id = 9000002;
  IF (actual_total <> 297.00::NUMBER(18, 2)) THEN
    failures := ARRAY_APPEND(:failures, 'inv 9000002 total changed on second run, got ' || COALESCE(actual_total::VARCHAR, 'NULL'));
  END IF;

  -- /// CLEANUP
  DELETE FROM finance_db.billing.invoice_lines WHERE invoice_id BETWEEN 9000001 AND 9000004;
  DELETE FROM finance_db.billing.invoices WHERE invoice_id BETWEEN 9000001 AND 9000004;

  IF (ARRAY_SIZE(failures) > 0) THEN
    RETURN 'FAIL: ' || ARRAY_TO_STRING(failures, '; ');
  END IF;
  RETURN 'PASS: sp_process_monthly_invoices totals verified';
END;
$$;

```



