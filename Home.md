## deterministic output filtering

Here is a practical example of **deterministic output filtering** (Option C)—intercepting Claude's response in application code and validating it against hard policy rules *before* returning it to the user.

### Scenario

Your application must **never** return prohibited content such as:

* Raw credit card numbers or Social Security Numbers (PII leakage)
* Blocked keywords/topics defined by your compliance policy

### Python Example (Middleware Guardrail)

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

### Flow

1. **Prompt Guidance (Defense in Depth):** The `system` prompt still asks Claude to avoid PII and secrets.
2. **Deterministic Gate:** Before `output_text` ever reaches the user, `passes_content_policy()` inspects it using exact rules (or a dedicated moderation classifier/service for broader semantic categories).
3. **Hard Stop:** If a rule matches, the response is blocked, logged, and replaced with a safe fallback message.

### Why This Works

* **Guaranteed Enforcement:** Unlike a system prompt alone, code-level filtering cannot be talked out of its rules by clever phrasing or edge cases.
* **Auditable:** Every blocked response can be logged with the exact rule that triggered, making compliance reporting straightforward.

## multi-shot (few-shot) prompting

Here is a practical **multi-shot (few-shot) prompting** example demonstrating Option D—including a small set of well-labeled examples directly inside the prompt so Claude consistently matches your desired output format.

### Scenario

You want Claude to convert raw support/engineering messages into a standardized JSON object containing a `component`, `severity`, and `action`.

### Prompt Sent to Claude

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

### Expected Output from Claude

```json
{
  "component": "AUTH_API",
  "severity": "HIGH",
  "action": "Rollback recent deploy and inspect EU error logs"
}

```

### Why This Works

* **XML Tags (`<examples>`, `<input>`, `<output>`)**: Clearly separate your instructions, labeled examples, and the live request so Claude does not confuse them.
* **Format Consistency**: Showing 2–3 labeled pairs teaches Claude the exact key names, uppercase enum values (`HIGH`/`LOW`), and concise phrasing style without needing fine-tuning or a vector database.