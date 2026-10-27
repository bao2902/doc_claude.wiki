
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

```log
I created A__TF_sp_process_monthly_invoices.sql. I haven't run it. As before, there's no procedure definition in the repo, so the schema and formulas are my assumptions.

What the test checks
• Multi-line invoice with tax: subtotal 25.50, tax 2.55, total 28.05..
• Discount applied before tax: 300.00 less 30.00 discount, plus 27.00 tax, gives 297.00..
• Invoice with no lines: total is 0.00, not NULL..
• Tax rounding: 10.05 × 10% = 1.005 rounds to 1.01, so the total is 11.06..
• Idempotency: a second run leaves the totals unchanged..

Setup uses invoice IDs 9000001–9000004 and billing month 2099-01-01. Cleanup deletes those rows before the script returns PASS or FAIL: <reasons>.
Style: I followed the updated SQL-style.md. Column lists have trailing commas, phase headers use -- /// SETUP, -- /// EXECUTION + ASSERTION and -- /// CLEANUP, and tables are fully qualified. I merged execution and assertion into one header because they share a single scripting block.
Assumptions to check

• The procedure is finance_db.billing.sp_process_monthly_invoices(billing_month DATE) and returns a VARIANT with a status key..
• It reads invoice_lines and writes subtotal, discount_amount, tax_amount and total_amount on invoices..
• discount_rate and tax_rate are columns on invoices..
• Tax is calculated on the discounted amount..
• Tax and discount are rounded to 2 decimals, with halves rounded up..
Earlier file: A__TF_sp_sync_customer_profiles.sql still uses leading commas and has no -- /// headers, so it no longer matches the updated rules. I can update it if you want.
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

<section>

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

</section>








