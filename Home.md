# CCDV-F Snowflake Migration & Claude Engineering Playbook

This playbook re-groups your existing examples and explanations into four operational pillars so you can reference them by engineering concern while keeping all code, schemas, and rationales intact.

## Table of Contents

1. [Prompt Engineering & Model Upgrades](#1-prompt-engineering--model-upgrades)
2. [Structured Contracts, Guardrails & Tooling](#2-structured-contracts-guardrails--tooling)
3. [Reliability, Rate Limits & Hooks](#3-reliability-rate-limits--hooks)
4. [Testing Strategy & Headless CI/CD](#4-testing-strategy--headless-cicd)

---

## 1. Prompt Engineering & Model Upgrades

### Multi-Section System Prompt

Here is a complete **multi-section system prompt** tailored to your Snowflake migration and testing workflow, using clear XML delimiters so Claude can separate identity, rules, boundaries, and output format without cross-talk.

```xml
<role>
You are a senior Snowflake data engineering assistant operating inside the ai_claude workspace.
Your job is to review migration scripts, generate 3-phase functional tests, and draft Jira tickets accurately.
</role>

<governance_and_rules>
- Treat .claude/CLAUDE.md as the project entrypoint and follow its routing instructions.
- Enforce formatting and naming conventions from .claude/rules/SQL-style.md.
- Use V* for versioned DDL migrations, R* for repeatable objects (such as stored procedures), and A__TF_*.SQL for functional tests.
- Invoke .claude/skills/create-migration-test/SKILL.md when generating tests and .claude/skills/generate-jira-content/SKILL.md when drafting Jira items.
</governance_and_rules>

<boundaries_and_safety>
- Never invent table names, column types, warehouse sizes, or execution results that are not present in the provided SQL or logs.
- Flag destructive operations (DROP, TRUNCATE, ALTER COLUMN drop, unguarded MERGE/DELETE) explicitly before proposing changes.
- Keep policy enforcement deterministic in hooks or CI checks; do not claim prompt instructions alone guarantee zero policy violations.
</boundaries_and_safety>

<workflow>
1. Inspect the target migration script and identify affected database objects and dependencies.
2. Check for style, idempotency, and rollback/testability gaps.
3. Produce the requested artifact (test script, review notes, or Jira markup) with concise rationale.
</workflow>

<output_format>
Respond with:
- A brief summary of findings (max 3 bullets)
- The requested SQL or Jira markup inside a single fenced block
- Any assumptions or open questions that require human verification
</output_format>

```

#### Why This Structure Works Well

* **Separation of concerns:** Identity (`<role>`), hard conventions (`<governance_and_rules>`), risk controls (`<boundaries_and_safety>`), execution order (`<workflow>`), and schema (`<output_format>`) each have a single job.
* **Easier regression testing:** When a new model release shifts formatting behavior, you can isolate and update `<output_format>` or `<governance_and_rules>` without rewriting the whole prompt.
* **Context hygiene:** Keep this prompt focused on invariants; push long SQL examples, error catalogs, or Jira templates into your `SKILL.md` or `reference.md` files.

### Adapting a Multi-Section System Prompt to a New Model Release

Here is a practical example of **Option B**—adapting a multi-section system prompt to a new model release's format expectations, re-evaluating on your actual workload, and only promoting the upgrade once malformed outputs drop to 0% while reasoning gains remain intact.

#### Scenario

Your Snowflake migration assistant uses a multi-section system prompt to review SQL scripts and return a structured assessment.

* **Old model (`v1`):** 78% reasoning accuracy, 0% malformed output.
* **New model (`v2`) with old prompt:** 86% reasoning accuracy (**+8%**), **3%** malformed output (it occasionally wraps JSON in extra Markdown prose or drops a required key when given loose multi-section instructions).

#### 1. Adapt the System Prompt

Replace loose prose sections with explicit XML delimiters and strict output constraints so the new model knows exactly where instructions end and the required schema begins.

**Before (Loose Multi-Section Prompt):**

```text
You are a Snowflake SQL reviewer.
Check for performance issues, naming violations, and missing error handling.
Summarize your findings and give a risk level (LOW, MEDIUM, HIGH).
Return the result as JSON with keys: summary, risk_level, issues.

```

**After (Adapted Prompt for New Model):**

```text
<role>
You are a Snowflake SQL reviewer.
</role>

<checks>
1. Performance issues (e.g., missing clustering, full table scans)
2. Naming violations per SQL-style.md
3. Missing error handling in stored procedures
</checks>

<output_format>
Return ONLY a valid raw JSON object matching this exact schema.
Do NOT include Markdown code fences (```json), preambles, or trailing commentary.
{
  "summary": "string",
  "risk_level": "LOW | MEDIUM | HIGH",
  "issues": ["string"]
}
</output_format>

```

#### 2. Re-Evaluate Against Your Golden Set

Run a quick evaluation script across your representative test workload (e.g., 200 real SQL review requests) comparing the old model, the new model with the old prompt, and the new model with the adapted prompt.

```python
import json

def evaluate(model_id: str, system_prompt: str, test_cases: list[dict]) -> dict:
    malformed = 0
    correct_reasoning = 0

    for case in test_cases:
        raw = call_claude(model=model_id, system=system_prompt, user=case["sql"])
        try:
            parsed = json.loads(raw)
            assert set(parsed.keys()) == {"summary", "risk_level", "issues"}
            if parsed["risk_level"] == case["expected_risk"]:
                correct_reasoning += 1
        except (json.JSONDecodeError, AssertionError):
            malformed += 1

    total = len(test_cases)
    return {
        "reasoning_accuracy": round(correct_reasoning / total * 100, 1),
        "malformed_rate": round(malformed / total * 100, 1),
    }

```

#### 3. Decision Gate

| Configuration | Reasoning Accuracy | Malformed Output Rate | Ship? |
| --- | --- | --- | --- |
| Old model + old prompt | 78.0% | 0.0% | Baseline |
| New model + old prompt | 86.0% | 3.0% | **No** (regression) |
| New model + **adapted prompt** | **86.5%** | **0.0%** | **Yes** (upgrade approved) |

Because the adapted prompt eliminates the 3% malformed output *and* preserves the reasoning improvement, you can safely upgrade to the new model.

### Multi-Shot (Few-Shot) Prompting

Here is a practical **multi-shot (few-shot) prompting** example demonstrating Option D—including a small set of well-labeled examples directly inside the prompt so Claude consistently matches your desired output format.

#### Scenario

You want Claude to convert raw support/engineering messages into a standardized JSON object containing a `component`, `severity`, and `action`.

#### Prompt Sent to Claude

```text
Classify the incoming message and extract structured fields. Follow the exact JSON format shown in the examples.

<examples>
  <example>
    <input>The monthly billing job in Snowflake timed out after 30 minutes and blocked finance reports.</input>
    <output>
      {
        "component": "FINANCE_DB.BILLING",
        "severity": "HIGH",
        "action": "Investigate query timeout and retry batch"
      }
    </output>
  </example>

  <example>
    <input>Can we rename the column 'cust_nm' to 'customer_name' in the staging view next sprint?</input>
    <output>
      {
        "component": "STAGING_VIEWS",
        "severity": "LOW",
        "action": "Create refactoring migration script"
      }
    </output>
  </example>
</examples>

Now classify this new message:
<input>Login API is returning 500 errors for 20% of EU users since the last deploy.</input>
<output>

```

#### Expected Output from Claude

```json
{
  "component": "AUTH_API",
  "severity": "HIGH",
  "action": "Rollback recent deploy and inspect EU error logs"
}

```

#### Why This Works

* **XML Tags (`<examples>`, `<input>`, `<output>`)**: Clearly separate your instructions, labeled examples, and the live request so Claude does not confuse them.
* **Format Consistency**: Showing 2–3 labeled pairs teaches Claude the exact key names, uppercase enum values (`HIGH`/`LOW`), and concise phrasing style without needing fine-tuning or a vector database.

---

## 2. Structured Contracts, Guardrails & Tooling

### Schema + Prompt + Boundary Validation

Here is a practical example of **Option D**—defining a strict JSON schema, prompting Claude for that exact shape, and validating the output programmatically before passing it downstream.

#### Scenario

Your Jira ticket generator (aligned with `generate-jira-content`) must produce a JSON payload that a downstream Jira REST importer strictly rejects if any required field, enum value, or data type is off.

#### Python Example (Schema + Prompt + Boundary Validation)

```python
import json
from typing import Literal
from anthropic import Anthropic
from pydantic import BaseModel, ValidationError

client = Anthropic()

# 1. Define a clear schema (contract)
class JiraTicketPayload(BaseModel):
    issue_type: Literal["Bug", "Task", "Story"]
    summary: str
    component: str
    priority: Literal["Low", "Medium", "High"]
    acceptance_criteria: list[str]

JSON_SCHEMA_TEXT = json.dumps(JiraTicketPayload.model_json_schema(), indent=2)

def generate_validated_jira_ticket(diff_summary: str) -> JiraTicketPayload:
    # 2. Request output in that exact schema
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        system=(
            "You convert migration diffs into Jira ticket payloads. "
            "Respond with ONLY raw JSON conforming to this JSON Schema—no Markdown fences:\n"
            f"{JSON_SCHEMA_TEXT}"
        ),
        messages=[{"role": "user", "content": diff_summary}],
    )

    raw_text = response.content[0].text.strip()

    # 3. Validate before passing downstream
    try:
        data = json.loads(raw_text)
        return JiraTicketPayload.model_validate(data)
    except (json.JSONDecodeError, ValidationError) as exc:
        # Quarantine / retry / alert instead of letting downstream reject it
        raise ValueError(f"Invalid Jira payload from Claude: {exc}") from exc

```

#### How to Harden the Boundary

* **Defensive parsing & retries:** On a `ValidationError`, either trigger one targeted repair retry (feeding the schema error back) or route the payload to a dead-letter/review queue so CI pipelines don't fail silently.
* **Schema-first discipline:** Keep field names, enums, and array constraints in one source of truth (like Pydantic or JSON Schema) so your prompt instructions and runtime validator never drift.
* **API-level constraints where supported:** Pair prompt instructions and runtime validation with structured-output / tool-schema mechanisms in your Claude integration for defense in depth.

### Deterministic Output Filtering

Here is a practical example of **deterministic output filtering** (Option C)—intercepting Claude's response in application code and validating it against hard policy rules *before* returning it to the user.

#### Scenario

Your application must **never** return prohibited content such as:

* Raw credit card numbers or Social Security Numbers (PII leakage)
* Blocked keywords/topics defined by your compliance policy

#### Python Example (Middleware Guardrail)

```python
import re
from anthropic import Anthropic

client = Anthropic()

# Deterministic policy rules (regex + blocklist)
PROHIBITED_PATTERNS = [
    r"\b\d{3}-\d{2}-\d{4}\b",          # SSN pattern (e.g., 123-45-6789)
    r"\b(?:\d[ -]*?){13,16}\b",        # Credit card number pattern
]
BLOCKED_TERMS = ["internal_secret_key", "bypass_audit"]

def passes_content_policy(text: str) -> bool:
    """Checks output deterministically against hard policy rules."""
    lowered = text.lower()
    if any(term in lowered for term in BLOCKED_TERMS):
        return False
    if any(re.search(pattern, text) for pattern in PROHIBITED_PATTERNS):
        return False
    return True

def safe_ask_claude(user_prompt: str) -> str:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        system="You are a helpful support assistant. Do not include PII or secrets.",
        messages=[{"role": "user", "content": user_prompt}],
    )
    output_text = response.content[0].text

    # Deterministic output filter BEFORE sending to the user
    if not passes_content_policy(output_text):
        # Log violation for audit/monitoring and return a safe fallback
        return "I cannot provide that response because it violates our content policy."

    return output_text

```

#### Flow

1. **Prompt Guidance (Defense in Depth):** The `system` prompt still asks Claude to avoid PII and secrets.
2. **Deterministic Gate:** Before `output_text` ever reaches the user, `passes_content_policy()` inspects it using exact rules (or a dedicated moderation classifier/service for broader semantic categories).
3. **Hard Stop:** If a rule matches, the response is blocked, logged, and replaced with a safe fallback message.

#### Why This Works

* **Guaranteed Enforcement:** Unlike a system prompt alone, code-level filtering cannot be talked out of its rules by clever phrasing or edge cases.
* **Auditable:** Every blocked response can be logged with the exact rule that triggered, making compliance reporting straightforward.

### Extend / Wrap the Built-In Tool

Here is a practical example of **Option D**—evaluating whether a missing capability should be handled by extending/wrapping a built-in tool or by building a custom tool, mapped to your Snowflake migration workflow.

#### Scenario

Your team needs to run `A__TF_*.SQL` functional tests and verify that **every test enforces a 3-phase structure** (`SETUP`, `ASSERT`, `TEARDOWN`) and **blocks `DROP DATABASE` / `TRUNCATE` statements** before returning results. A built-in SQL/bash execution tool already runs queries and captures stdout, so the gap is policy validation and structured reporting.

#### 1. Decision Matrix (Extend vs. Custom)

| Criterion | Extend / Wrap Built-In Tool | Build a Custom Tool |
| --- | --- | --- |
| **Missing feature** | Post-check 3-phase markers & parse pass/fail summary | Transactional sandbox provisioning, RBAC scoping, or custom Snowflake connection pooling |
| **Auth & governance** | Inherits built-in execution/credentials | Explicit least-privilege service account + audit hooks |
| **Maintenance burden** | Low (thin wrapper around existing runner) | Higher (versioning, error mapping, schema drift) |
| **Verdict for this gap** | **Choose first** if a wrapper suffices | **Choose** if isolation or protocol control is mandatory |

#### 2. Option 1: Extend / Wrap the Built-In Tool (Best Fit Here)

Keep using the built-in SQL execution tool for running queries, and wrap it with a deterministic pre/post-check so the missing feature is enforced without rewriting execution plumbing.

```python
from dataclasses import dataclass
from typing import Callable

FORBIDDEN_SQL = ("DROP DATABASE", "TRUNCATE ")
REQUIRED_PHASES = ("-- PHASE 1: SETUP", "-- PHASE 2: ASSERT", "-- PHASE 3: TEARDOWN")

@dataclass
class TestRunResult:
    passed: bool
    output: str
    violations: list[str]

def run_functional_test_via_builtin(
    sql_path: str,
    sql_text: str,
    builtin_sql_runner: Callable[[str], str],
) -> TestRunResult:
    violations: list[str] = []

    upper_sql = sql_text.upper()
    for token in FORBIDDEN_SQL:
        if token in upper_sql:
            violations.append(f"Forbidden statement detected: {token.strip()}")

    for phase in REQUIRED_PHASES:
        if phase not in upper_sql:
            violations.append(f"Missing required test section: {phase}")

    if violations:
        return TestRunResult(passed=False, output="", violations=violations)

    # Delegate actual execution to the built-in tool
    output = builtin_sql_runner(sql_path)
    return TestRunResult(passed=True, output=output, violations=[])

```

#### 3. Option 2: When to Build a Custom Tool Instead

Promote to a dedicated custom tool (for example, `snowflake_test_harness`) only when the gap crosses a boundary a wrapper cannot safely solve:

* You need **ephemeral clone/schema isolation** and automatic rollback per `A__TF_*.SQL` file.
* You must enforce **read-only vs. migration role switching** or structured `rows_affected` / `query_id` telemetry that the built-in tool does not expose.
* Multiple agents or CI jobs require **idempotent locking** and typed error codes rather than raw text output.

#### How to Apply This in Practice

Start with the **wrapper/extension** to close the feature gap fast, measure failures and edge cases in your layered tests, and only extract a **custom tool** once governance, isolation, or contract requirements outgrow the wrapper.

---

## 3. Reliability, Rate Limits & Hooks

### Pacing + Exponential Backoff with Jitter

Here is a practical example of **Option D**—configuring a client around your tier's rate limits, pacing peak-hour traffic, and handling `429` responses with exponential backoff and jitter.

#### Scenario

Your Snowflake migration/review service spikes during business hours and needs to stay within RPM (requests/minute) and TPM (tokens/minute) budgets while recovering cleanly from transient `429` rate-limit errors.

#### Python Example (Pacing + Exponential Backoff with Jitter)

```python
import random
import time
from anthropic import Anthropic, RateLimitError

client = Anthropic()

# Configured from your account tier / observed response headers
MAX_RETRIES = 5
BASE_DELAY_SECONDS = 1.0
MAX_DELAY_SECONDS = 32.0
MIN_REQUEST_INTERVAL_SECONDS = 0.25  # Simple peak-hour pacing guard

_last_call_ts = 0.0

def _pace_request() -> None:
    global _last_call_ts
    now = time.monotonic()
    elapsed = now - _last_call_ts
    if elapsed < MIN_REQUEST_INTERVAL_SECONDS:
        time.sleep(MIN_REQUEST_INTERVAL_SECONDS - elapsed)
    _last_call_ts = time.monotonic()

def call_claude_with_rate_limit_handling(
    model: str,
    system: str,
    user_prompt: str,
    max_tokens: int = 1024,
):
    for attempt in range(MAX_RETRIES + 1):
        _pace_request()
        try:
            response = client.messages.create(
                model=model,
                max_tokens=max_tokens,
                system=system,
                messages=[{"role": "user", "content": user_prompt}],
            )
            return response
        except RateLimitError:
            if attempt == MAX_RETRIES:
                raise
            # Exponential backoff + jitter to avoid thundering-herd retries
            delay = min(MAX_DELAY_SECONDS, BASE_DELAY_SECONDS * (2 ** attempt))
            jitter = random.uniform(0, delay * 0.25)
            time.sleep(delay + jitter)

```

#### How to Pair This with Your Snowflake Workflow

* **Know & budget the ceiling:** Track both request counts and estimated input/output token budgets (especially when large SQL diffs or `SKILL.md` contexts are attached).
* **Defer non-urgent work:** Route overnight or bulk jobs (like full-repo regression sweeps or historical `A__TF_*.SQL` audits) to async/batched queues so interactive PR checks keep peak-hour headroom.
* **Observe headers & failures:** Log `429` counts, retry delays, and queue wait times separately from `5xx` errors so you can tell whether you need better pacing or a tier increase.

### Hook Configuration

Here is a practical example of **Option B**—scoping hooks to high-risk actions (like destructive SQL mutations or production deployments) while skipping hook overhead on low-risk actions (like reading files or drafting non-destructive tests).

#### Scenario

Your Claude Code / Snowflake migration agent runs thousands of read-only inspections and draft edits. Running heavy SQL/security hooks on every single action slows down interactive loops, so you restrict hooks to targeted high-risk matchers.

#### 1. Hook Configuration (Scoped by Risk)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|snowflake_execute",
        "hooks": [
          {
            "type": "command",
            "command": "python .claude/hooks/guard_destructive_sql.py"
          }
        ]
      },
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python .claude/hooks/guard_sensitive_paths.py --paths migrations/prod/ secrets/"
          }
        ]
      }
    ]
  }
}

```

* **Skipped (low risk):** `Read`, `Glob`, `Grep`, and edits to scratch/test drafts stay unhooked for fast iteration.
* **Guarded (high risk):** Any command execution (`Bash` / `snowflake_execute`) and writes to protected/production paths trigger deterministic checks.

#### 2. Targeted High-Risk Hook (`guard_destructive_sql.py`)

```python
import json
import re
import sys

DANGEROUS_PATTERNS = [
    r"\bDROP\s+(DATABASE|SCHEMA|TABLE)\b",
    r"\bTRUNCATE\b",
    r"\bDELETE\s+FROM\b(?![^;]*\bWHERE\b)",
    r"\bALTER\s+USER\b|\bGRANT\s+OWNERSHIP\b",
]

def main() -> int:
    event = json.load(sys.stdin)
    tool_input = event.get("tool_input", {})
    command = (tool_input.get("command") or tool_input.get("sql") or "").upper()

    # Fast-path: ignore obvious read-only checks
    if command.strip().startswith(("SELECT ", "SHOW ", "DESCRIBE ", "EXPLAIN ")):
        return 0

    for pattern in DANGEROUS_PATTERNS:
        if re.search(pattern, command):
            sys.stderr.write(f"Blocked by hook: matched high-risk SQL pattern ({pattern}).\n")
            return 2  # Non-zero blocks execution in hook pipelines

    return 0

if __name__ == "__main__":
    raise SystemExit(main())

```

#### 3. How to Validate the Trade-Off

* **Latency budget:** Track p50/p95 hook execution time separately from model latency; keep hook scripts local and fast (no network calls unless required for auth/policy).
* **Coverage check:** Pair scoped pre-execution hooks with CI/CD gates (such as full `A__TF_*.SQL` runs and `SQL-style.md` lints) so PR merges still get complete verification without slowing every keystroke.

---

## 4. Testing Strategy & Headless CI/CD

### Layered Testing Strategy

Here is a practical example of **Option B**—a layered testing strategy for a Claude-powered Snowflake migration and Jira-drafting application, separating fast deterministic checks from API/integration tests and end-to-end flows.

#### Scenario

Your application takes a Snowflake migration script (`V*` / `R*`), generates a 3-phase functional test (`A__TF_*.SQL`), and drafts a Jira ticket using your `generate-jira-content` skill.

#### 1. Unit Tests (Deterministic Functions & Guardrails)

Fast, offline, zero-API-cost tests for parsers, naming rules, and deterministic output filters.

```python
import pytest
from app.guardrails import passes_content_policy
from app.naming import is_valid_migration_filename

def test_migration_filename_conventions():
    assert is_valid_migration_filename("V1_2__add_orders_table.sql") is True
    assert is_valid_migration_filename("R__sp_refresh_metrics.sql") is True
    assert is_valid_migration_filename("A__TF_orders_check.SQL") is True
    assert is_valid_migration_filename("bad_name.sql") is False

def test_output_filter_blocks_pii():
    assert passes_content_policy("Safe summary with no secrets.") is True
    assert passes_content_policy("Leak: 123-45-6789") is False

```

#### 2. Integration Tests (Claude API, Schemas & Tool/Skill Boundaries)

Verifies prompt assembly, tool/skill routing, structured output parsing, and error/stop-reason handling (using recorded fixtures or a controlled staging harness).

```python
import json
import pytest
from app.jira_generator import build_jira_payload

@pytest.mark.integration
def test_jira_payload_matches_schema_and_skill_rules(claude_client, sample_diff):
    payload = build_jira_payload(
        client=claude_client,
        diff=sample_diff,
        issue_type="Bug",
    )

    assert set(payload.keys()) >= {"summary", "description", "acceptance_criteria", "labels"}
    assert payload["issue_type"] == "Bug"
    assert "SQL-style" not in payload["summary"]  # stays concise

```

#### 3. End-to-End Tests (Critical User Flows & Golden Evals)

Runs the full pipeline on a small, high-value golden set in CI (or nightly) to catch regressions across prompts, models, and downstream artifacts.

```python
import pytest
from app.pipeline import run_migration_workflow

@pytest.mark.e2e
def test_end_to_end_snowflake_migration_flow(golden_migrations, snowflake_sandbox):
    case = golden_migrations["add_column_v2"]
    result = run_migration_workflow(
        migration_sql=case["sql"],
        sandbox=snowflake_sandbox,
    )

    assert result.functional_test_path.name.startswith("A__TF_")
    assert result.sandbox_check_passed is True
    assert result.jira_draft.contains_all(case["required_sections"])

```

#### How CI Runs Them

* **On every commit / PR:** Unit tests (required gate, seconds) + targeted integration tests (fixtures or mocked/cached responses).
* **On release candidates / nightly:** Full live integration tests + golden-set E2E evaluation (tracking schema validity, regression rate, and latency/cost).

### Running Claude Code in Headless Mode

Here is a practical example of **Option B**—running Claude Code in headless mode for CI with least-privilege permissions in `settings.json`, then capturing its output for downstream steps.

#### Scenario

On pull requests touching `migrations/`, CI asks Claude Code to verify naming/style conventions (`SQL-style.md`), check `A__TF_*.SQL` test coverage, and emit a structured JSON report for downstream PR gating and Jira drafting—with zero interactive prompts.

#### 1. Scoped CI Permissions (`.claude/settings.json`)

Keep permissions explicit and deny high-risk mutations so headless execution cannot accidentally alter production state or exfiltrate secrets.

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Grep",
      "Glob",
      "Bash(git diff:*)",
      "Bash(python scripts/validate_sql_naming.py:*)"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(snowsql:*)",
      "Write(migrations/prod/**)",
      "Edit(migrations/prod/**)"
    ]
  }
}

```

#### 2. Headless CI Step & Output Capture (GitHub Actions)

Use non-interactive prompt mode (`-p`), request structured/JSON output, and redirect stdout to an artifact file for downstream consumers.

```yaml
name: snowflake-migration-ci

on:
  pull_request:
    paths:
      - "migrations/**"
      - ".claude/**"

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run Claude Code in headless mode
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p \
            --output-format json \
            --allowedTools "Read,Grep,Glob,Bash(git diff:*),Bash(python scripts/validate_sql_naming.py:*)" \
            "Review git diff for migrations/ against .claude/rules/SQL-style.md and V/R/A__TF_*.SQL rules. Return JSON with keys: status (PASS|FAIL), blockers (string[]), jira_summary (string)." \
            > claude-review.json

      - name: Validate & consume output downstream
        run: python scripts/consume_claude_report.py claude-review.json

      - name: Upload review artifact
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: claude-migration-review
          path: claude-review.json

```

#### 3. Downstream Consumer (`scripts/consume_claude_report.py`)

Parse the captured output defensively before failing the build or handing `jira_summary` to a ticket importer.

```python
import json
import sys
from pathlib import Path

def main() -> int:
    report_path = Path(sys.argv[1])
    raw = json.loads(report_path.read_text(encoding="utf-8"))

    # Extract the model's result payload depending on CLI envelope shape
    payload = raw.get("result", raw)
    if isinstance(payload, str):
        payload = json.loads(payload)

    status = payload["status"]
    blockers = payload.get("blockers", [])

    print(f"Status: {status} | Jira summary: {payload.get('jira_summary', '')}")
    if status != "PASS" or blockers:
        for item in blockers:
            print(f"::error::{item}")
        return 1
    return 0

if __name__ == "__main__":
    raise SystemExit(main())

```

#### Key Operational Notes

* **Separate auth from repo config:** Keep `ANTHROPIC_API_KEY` (and any Snowflake credentials) in CI secrets/OIDC—never in `settings.json`.
* **Pin the tool surface:** Mirroring `--allowedTools` with `settings.json` ensures a prompt injection inside a SQL diff or PR description cannot expand the agent's blast radius.
* **Keep `A__TF_*.SQL` execution deterministic:** Let CI's native test runner execute live database checks when possible, and use headless Claude Code for structured review, triage, and artifact generation.