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