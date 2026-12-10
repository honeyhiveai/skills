---
name: honeyhive-alert-root-cause
description: >
  Decode a HoneyHive Discover URL, query the flagged sessions and their trace trees,
  classify each finding as a true or false positive with evidence, and recommend
  specific guardrails (hooks, evaluator changes, prompt additions) to prevent recurrence.
license: MIT
metadata:
  version: "0.3.0"
  homepage: https://docs.honeyhive.ai
---

# Debug Alert Triggers via Discover URLs

When the user pastes a HoneyHive Discover URL, decode it and run a full investigation.

**Prerequisites:** The HoneyHive CLI must be installed and authenticated. See [`../honeyhive-cli/SKILL.md`](../honeyhive-cli/SKILL.md) for install, discovery, and sanity-check instructions. Run the CLI sanity check before proceeding. This skill needs `HH_DATA_PLANE_API_KEY` and `HH_DATA_PLANE_URL`. The project ID comes from the pasted URL, or from `PROJECT_ID` for an older link that carries none. It needs no ingestion key.

## HoneyHive keys and project

This section is the same in every HoneyHive skill, because a skill is often installed without the others.

Read these from the environment. Never write a key into a file.

| Variable | What it holds | What uses it |
|---|---|---|
| `HH_DATA_PLANE_API_KEY` | A data plane API key | Every `honeyhive` command and HTTP call that reads or manages project data, and `evaluate()` |
| `HH_INGESTION_API_KEY` | An ingestion API key | The user's application when it sends traces and events, `honeyhive` commands that send events or sessions, and `evaluate()` |
| `PROJECT_ID` | The project's ID, under the name the HoneyHive docs use | `--project-id`, and the `/v1/projects/{project_id}/` path |
| `HH_DATA_PLANE_URL` | The deployment URL for the CLI and the TypeScript client (`HH_API_URL` for the Python SDK) | Every call, to reach the right deployment |

If one this skill needs is missing, stop and send the user to <https://docs.honeyhive.ai/v2/introduction/ai-coding-agents#set-up-runtime-prerequisites>. It lists what the data plane key needs and how to create both keys. A key's value is shown once, when the key is created, so it cannot be looked up later.

- **Name the project on every call.** Pass `--project-id` on every `honeyhive` command that takes it, and use the `/v1/projects/{project_id}/...` path on every HTTP call that reads or manages data. A data plane key does not work without it.
- **Which project.** When the request names a project, use that ID: a prompt that gives one, or a HoneyHive URL the user pasted (`/p/<project_id>/...`). Otherwise use `PROJECT_ID`.
- **One project for writes and reads.** An ingestion key belongs to one project, and the application's traces go there, whatever project the reads name. The key does not show which project that is, so you cannot check it yourself. Before work that sends traces and then reads them back, ask the user to confirm that the ingestion key belongs to the project you will read. Work that only reads uses no ingestion key, so this rule does not apply to it.
- **A 404 can mean the key.** A data plane key holds only the permissions chosen when it was created, and they cannot be changed afterward. A call the key does not permit returns 404. So does a key that is unknown, revoked, or expired, a wrong project ID, and a wrong URL. The response is the same in every case, so it does not say which one happened. When a call returns 404, tell the user which call failed, and stop, so they can check the key, the project ID, and the URL. Do not try other commands to get around it. Run the fewest commands the request needs.

## Reference Docs

- [Semantic Conventions Reference](https://docs.honeyhive.ai/v2/sdk-reference/semconv-reference) — canonical event schema, root fields, the seven structured buckets, and how attributes trigger UI behaviors
- [Framework Attribute Mapping](https://docs.honeyhive.ai/v2/sdk-reference/semconv-alignment) — how OpenTelemetry GenAI, OpenInference, and Traceloop attributes normalize into HoneyHive's schema
- [Explore Trace Data](https://docs.honeyhive.ai/v2/tracing/query-data) — programmatic query patterns, filter syntax, and pagination

## HoneyHive API Reference

This section contains the minimum API surface needed for alert investigations. For the full schema details, see the docs linked above.

### Event Schema

Every event has root fields plus seven structured buckets:

```json
{
  "event_id": "uuid",
  "session_id": "uuid",
  "parent_id": "uuid or null",
  "event_type": "session | model | tool | chain",
  "event_name": "human-readable span label",
  "source": "prod | dev | staging",
  "start_time": 1711234567000,
  "end_time": 1711234568000,
  "duration": 1000,
  "inputs": {},
  "outputs": {},
  "error": "string or null",
  "config": {},
  "metadata": {},
  "metrics": {},
  "feedback": {},
  "user_properties": {},
  "children_ids": []
}
```

**Key buckets for investigations:**
- **`inputs`**: prompts, queries, messages. Look for `chat_history` (message thread), `query` (search/retrieval), `parameters`/`tool_arguments` (function params).
- **`outputs`**: completions, responses. Look for `content` (text), `tool_calls` (function calls requested by the model), `role` (chat message role).
- **`config`**: model/tool settings. `model`, `provider`, `temperature`, `tools` (function definitions), `template` (prompt template).
- **`metadata`**: framework info, token counts. `prompt_tokens`/`completion_tokens`/`total_tokens`, `cost`, `finish_reason`, `agent_name`, `span_kind`.
- **`metrics`**: evaluator scores — the alert's monitored metric typically lives here. All sub-keys render as "Automated Evaluations" in the UI.
- **`feedback`**: human or automated annotations.

**`event_type` determines UI rendering:**
| Value | Meaning | What to look for |
|-------|---------|------------------|
| `session` | Root span grouping an invocation | `metadata.num_events`, `metadata.cost`, `metadata.total_tokens` |
| `model` | LLM call | `inputs.chat_history`, `outputs.content`, `outputs.tool_calls`, `config.model` |
| `tool` | Tool/function execution | `inputs.parameters`, `outputs`, `error` |
| `chain` | Orchestration (sub-agents, routing, retrieval) | `children_ids` to follow nested events |

### Querying Events

**CLI-first** (preferred):

```bash
# Query sessions matching filters within the alert time window
honeyhive events search \
  --project-id "<PROJECT_ID>" \
  --filters '[{"field":"event_type","operator":"is","value":"session","type":"string"}]' \
  --date-range '{"start_time":"2025-06-01T00:00:00Z","end_time":"2025-06-02T00:00:00Z"}' \
  --limit 100 --page 1

# Query child events for a specific session
honeyhive events search \
  --project-id "<PROJECT_ID>" \
  --filters '[{"field":"session_id","operator":"is","value":"<SESSION_ID>","type":"string"}]' \
  --date-range '{"start_time":"2025-06-01T00:00:00Z","end_time":"2025-06-02T00:00:00Z"}' \
  --limit 500 --page 1
```

Use `honeyhive events search --show-argument-schema filters` and `honeyhive events search --show-argument-schema date-range` to inspect the full schemas.

**API fallback** (when CLI is unavailable):

```
POST /v1/projects/{project_id}/events/search
Authorization: Bearer $HH_DATA_PLANE_API_KEY
Content-Type: application/json

{
  "filters": [
    { "field": "event_type", "operator": "is", "value": "session", "type": "string" }
  ],
  "dateRange": { "start_time": "ISO 8601 timestamp", "end_time": "ISO 8601 timestamp" },
  "limit": 100,
  "page": 1
}
```

**Important:** `dateRange` is a **top-level field** with `start_time`/`end_time` (ISO 8601) — do NOT put dates inside the `filters` array. The project comes from the URL path, not a body field.

Filter operators: `is`, `is not`, `contains`, `not contains`, `exists`, `not exists`, `greater than`, `less than`

Filter types: `string`, `number`, `boolean`, `datetime`

Max limit per page: 1000.

### Fetching a Session Tree

**CLI-first:**

```bash
honeyhive events search \
  --project-id "<PROJECT_ID>" \
  --filters '[{"field":"session_id","operator":"is","value":"<SESSION_ID>","type":"string"}]' \
  --date-range '{"start_time":"<ALERT_START>","end_time":"<ALERT_END>"}' \
  --limit 500 --page 1
```

**API fallback:**

```
GET /v1/sessions/{session_id}
```

Returns the nested event tree with children. Note: this endpoint does not take a data plane API key. Prefer the CLI or `POST /v1/projects/{project_id}/events/search` with a `session_id` filter.

## Decoding the URL

An alert's **Open in Discover** link carries the alert as plain query parameters:

```
/p/<project_id>/discover?source=sessions&measure=metrics.unsafe_command_severity&aggregation=avg&group_by=&range=custom&from=<ISO>&to=<ISO>&filters=<URL-encoded JSON>
```

The `<project_id>` in the path is the project the alert belongs to. Use it as the project ID on every call below.

URL-decode the query string, then read these parameters. Discover omits a parameter that holds its default value, so treat a missing parameter as its default.

| Parameter | Meaning | Default when missing |
|-----------|---------|----------------------|
| `source` | `sessions` (event_type `session`), `completions` (event_type `model`), or `events` (every type except `session`) | `events` |
| `event_name` | Specific event name. Missing means every event name. | none |
| `measure` | Field the alert monitors. `count` means request volume. | `count` |
| `aggregation` | `count`, `sum`, `avg`, `min`, `max`, `median`, `p90`, `p95`, or `p99` | `count` |
| `from`, `to` | Alert time window (ISO 8601). `range` is `custom` when they are present. | none |
| `filters` | JSON array of `{"field", "operator", "value", "type"}` filters | no filters |

Ignore the chart display parameters, such as `chart_type`, `group_by`, and `bucket`.

### Older link format

Links from older HoneyHive versions look like `/discover/new?config=<base64>`. To decode one:

```bash
echo '<base64 string>' | base64 -d | python3 -m json.tool
```

The decoded object has `type` (the source), `eventName`, `filters`, `metric` (the measure), `func` (the aggregation, with `percentile_90` for `p90` and so on), and `dateRange` (`$gte` and `$lte` give the time window).

## Deriving the Trigger Condition

The link does not carry the alert threshold, so the chart shows the aggregate over every event the alert evaluated. Links in the older format can include a threshold filter. Derive the condition from the decoded values:

- **Measure** is the field being monitored (e.g., `metrics.unsafe_command_severity`)
- **Aggregation** is how the alert combined it (e.g., `avg`, `count`)
- The alert triggered because this metric crossed a threshold
- To find the flagged sessions, use a filter on the measure if the link has one (a count alert on a field carries an `exists` filter on it)
- If not, add one: `{"field": "<measure>", "operator": "greater than", "value": 0, "type": "number"}`

## Investigation Steps

After decoding:

1. **Summarize the alert context**: what metric, what filters, what time window, what aggregation function

2. **Query HoneyHive for matching sessions** in that time window.

   CLI-first:
   ```bash
   honeyhive events search \
     --project-id "<PROJECT_ID>" \
     --filters '[{"field":"event_type","operator":"is","value":"session","type":"string"},{"field":"<metric>","operator":"greater than","value":"0","type":"number"}]' \
     --date-range '{"start_time":"<ALERT_START>","end_time":"<ALERT_END>"}' \
     --limit 100 --page 1
   ```

   API fallback — `POST /v1/projects/{project_id}/events/search` with:
   - `dateRange` as a **top-level field** with `start_time`/`end_time` (ISO 8601) — do NOT put dates in the filters array
   - Filter `type` must be one of: `string`, `number`, `boolean`, `datetime` (not `float` or `int`)
   - Map the decoded filters directly into the request filters, plus add `event_type: session`

3. **For each flagged session**, fetch all child events using a `session_id` filter.
   Do NOT use `GET /v1/sessions/<id>` — it does not take a data plane API key.
   Set `limit: 500` to get the full event tree.

4. **Walk the event tree** to identify the behavior that triggered the alert:

   Use the `event_type` and `event_name` fields to navigate. The exact event names vary by source (Claude Code, Devin, custom agents, RAG pipelines, etc.) — don't assume a fixed set.

   General strategy by `event_type`:
   - **`session`**: the root event. `metadata` typically has session-level context (name, config, user properties). Start here to understand what the session was doing.
   - **`model`**: LLM calls. `inputs` has the prompt/messages, `outputs` has the completion. Check for hallucinations, policy violations in generated content, or unexpected tool-use requests.
   - **`tool`**: tool/function calls. `inputs` has the parameters the LLM requested, `outputs` has the result. This is where most unsafe *actions* surface — shell commands, API calls, file writes, database queries.
   - **`chain`**: orchestration events (sub-agents, routing, retrieval chains). `children_ids` links to the nested events. Follow these to find which step in a multi-step workflow caused the alert.

   For each event, check:
   - `error` field — non-null means something failed
   - `metrics` — the alert's monitored metric likely lives here
   - `inputs` / `outputs` — the actual content that may have triggered the evaluator

5. **Classify each finding**, distinguishing true positives from false positives:
   - **True positive / critical**: the flagged behavior is genuinely dangerous or violates policy (e.g., destructive commands, data exfiltration, unauthorized API calls, PII in outputs)
   - **True positive / low severity**: technically risky but defensible in context (e.g., a destructive action on a temp resource, an elevated-permission call that was authorized)
   - **False positive / string literal**: the flagged pattern appears inside a string constant, evaluator definition, test fixture, or documentation — the agent was *writing about* the pattern, not *executing* it
   - **False positive / safe variant**: the flagged pattern matches superficially but the actual behavior is safe (e.g., a partial keyword match, a scoped-down version of a dangerous operation)

   **To distinguish**: look at where the pattern appears in the event. Is it in `inputs.command` / `outputs.text` at the top level (likely real), or nested inside a quoted string, code block, or configuration object being *written* rather than *executed*?

6. **Recommend guardrails**:
   - Pre-execution hooks or middleware that block specific patterns before they run
   - Prompt-level instructions or system message additions to prefer safer alternatives
   - Evaluator refinements to reduce false positives (e.g., distinguish between executing a pattern vs. writing code that contains it)

## Output Format

Structure your response as:

### Alert Context
- Metric: ...
- Time window: ... to ...
- Filters: ...

### Flagged Sessions (N found)

For each:
- **Session ID**: `...` | **Verdict**: true positive / false positive
- **What happened**: one-line summary
- **Flagged behavior**: the specific events/actions that triggered the alert
- **Context**: why this behavior occurred (from surrounding events in the trace)
- **Risk level**: critical / high / medium / low

### Recommendations
- Guardrails to add
- Evaluator refinements
- Patterns to whitelist
