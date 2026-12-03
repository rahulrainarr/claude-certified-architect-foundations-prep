# Segment 2: Tool Design and MCP Integration (18%)

[← Back to index](index.md)

Exam weight: 18%, about 11 questions.

**Core idea.** Tool descriptions are the primary routing mechanism. Think of them as address labels: if two labels look nearly identical, the carrier will mix them up. You fix that by writing clearer labels, not by hiring a smarter carrier. Descriptions are written for the model, not for humans.

---

## 2.1 MCP primitives

The Model Context Protocol (MCP) is an open standard that connects Claude to external data sources and tools. One MCP server can serve any compatible client.

| Primitive | Purpose | Controlled by | Example |
|---|---|---|---|
| Tools | Actions Claude can invoke | Model: Claude decides when to call | "Query the database", "create a ticket" |
| Resources | Data exposed for Claude to reason about | App: your app decides when to read | A company's policy documents, a catalogue |
| Prompts | Instruction templates the user chooses | User: triggered like a slash command or menu option | "Analyse code changes using security best practices" |

**Test.** Tools are executed (they do something); resources are read (they provide context). "The agent needs customer data before deciding" points to a resource. "The agent needs to create a ticket" points to a tool.

---

## 2.2 Writing tool descriptions

Claude reads a description like documentation and matches the user's intent to the description that fits best. A vague or misleading description causes misrouting. A precise one enables correct selection even among many similar tools.

**Input schema versus description.** The `input_schema` defines the parameters, using JSON Schema. Claude uses the schema to construct valid input, but it uses the **description** to decide whether to call the tool at all.

**The five elements of a production-grade description**

| # | Element | Example |
|---|---|---|
| 1 | What it does | "Look up a customer's order status by order ID or email." |
| 2 | Input it expects | "Accepts order ID (format ORD-XXXX) or customer email." |
| 3 | Example queries it handles | "Use when the customer asks about shipping, delivery, or tracking." |
| 4 | Edge cases and limitations | "Cannot process refunds or modify orders." |
| 5 | Explicit boundaries against similar tools | "Do NOT use for refunds; use initiate_refund instead." |

**Structure.** The `name` is a machine identifier in snake_case. The `description` is for Claude's reasoning. The `input_schema` validates parameters.

**Length.** Aim for two to four sentences. Descriptions of 500 words or more clutter the context and can reduce selection accuracy.

**Hidden misrouting.** System-prompt keywords that accidentally match tool names can cause misrouting even when descriptions are improved. When improved descriptions do not fix misrouting, check the system prompt for conflicts.

**A useful pattern.** A description that says where to find an input ("find this in the previous lookup result") lets Claude chain tools correctly without explicit orchestration.

---

## 2.3 Tool choice modes

| Mode | Behaviour | When to use |
|---|---|---|
| `auto` | Claude decides whether to call a tool or reply directly | Default for most agents |
| `any` | Claude must call some tool; text-only replies are not allowed | When every turn must produce a tool call |
| `tool` (named) | Claude must call the specified tool | Single-tool pipelines where the tool is known |
| `none` | No tool calls; text only | Evaluation or analysis-only turns |

*Verified caveat:* the documentation says forced tool use (`any` or a named `tool`) is not supported on some current models, including Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.1 and Claude Mythos 5.1. On those models the request returns a 400 error. They also skip extended thinking. On models that support it, combine `any` with strict tool use (`strict: true`) to guarantee both a tool call and schema-valid inputs. Check the model before relying on forced tool use.

For sequencing, see [Segment 4](04-prompt-engineering-structured-output.md).

---

## 2.4 Structured error responses

**The core distinction.** An empty result is a valid answer: it means nothing was found. The `is_error` flag is the only reliable way to tell "no results" apart from "the tool broke". Without it, a failed database query looks like a query that correctly returned zero rows, and the agent can confidently tell the user "there are no matches" when the tool never checked.

**Fields**

| Field | Type | Purpose |
|---|---|---|
| `is_error` | boolean | Explicitly marks a failure, not a valid empty result |
| `errorCategory` | string enum | Classifies the error (see below) |
| `isRetryable` | boolean | Whether retrying the same call might succeed |

*Note on fields:* `is_error` is the Messages API field on a `tool_result` block. `errorCategory` and `isRetryable` are not API fields. They are conventions for the response your MCP tool or application returns. Check the exact wording of any exam question before relying on those field names.

**Error categories** (a design taxonomy from the study guide, not an official API taxonomy)

| Category | Meaning | Recovery | Retryable? |
|---|---|---|---|
| Transient | Temporary failure: network timeout, rate limit, service unavailable | Retry with exponential backoff, three attempts at most | Yes |
| Validation | Malformed input: wrong format, missing field, out of range | Reformulate the input and call again | Yes, after fixing the input |
| Business | Business rule rejects the request: insufficient funds, out of stock | Escalate to a human or report to the user | No |
| Permission | Access denied: missing credentials or insufficient role | Request elevated credentials or escalate | No, with the same credentials |

**Correct response to a structured failure.** Return four things: which tool failed, what it was trying to do, partial results gathered so far, and whether retry is appropriate. The coordinator can then decide instead of guessing.

**Three common traps**

1. **Missing `is_error`.** A tool error returned as a normal result makes Claude treat the error text as valid data. Set `is_error: true`.
2. **Wrong recovery strategy.** A permission error (identity not verified) cannot be fixed by retrying or self-correction. Block and escalate.
3. **Validation self-correction.** A date sent as "MM/DD/YYYY" when the API requires "YYYY-MM-DD" can be fixed by Claude. Return the validation error with `is_error: true`, so Claude can self-correct.

**Confidently wrong answers from empty data.** Whenever the agent gives a confident answer based on empty data, the fix is to add the `is_error` flag so "no results" and "tool failed" are distinguishable.

---

## 2.5 MCP architecture and configuration scope

**Scopes**

| Scope | File | Shared? | When to use |
|---|---|---|---|
| Local | `~/.claude.json`, under that project's path | Not shared; only this project | A personal server for one project |
| Project | `.mcp.json` at the repo root | Committed to git and shared with the team | Team-wide tools: issue tracker, CI/CD, shared databases |
| User | `~/.claude.json` | Personal; never committed | Personal tools, personal API keys, private services |

**Rules**
- Never hard-code credentials in `.mcp.json`, because it is version-controlled. Reference an environment variable (`${VAR_NAME}`) instead, so each team member supplies their own value locally.
- A server configured only in user scope exists only on that machine. A teammate's clone has no config for it. Move the shared server to project scope.
- Precedence, highest first:
  1. Organisation-managed servers (the `managedMcpServers` managed setting, Claude Code v2.1.259 or later)
  2. Local scope
  3. Project scope
  4. User scope
  5. Plugin-provided servers
  6. claude.ai connectors
- If the same server is defined in more than one place, Claude Code connects once, using the definition from the highest-precedence source. The whole entry is used; fields are not merged across scopes.
- Duplicates are matched by name across the local, project and user scopes. Plugins and connectors are matched by endpoint: one that points at the same URL or command as an enabled server counts as a duplicate.
- *Correction:* the study guide previously said user scope takes precedence over project scope for a duplicate name. The documentation says project scope ranks above user scope.
- Claude Code warns when the same name is defined with different endpoints. The warning appears in `claude mcp list` and `/mcp`.

**Transports**

| Transport | How it works | When to use |
|---|---|---|
| stdio | Server runs as a child process over stdin and stdout | Local development, CLI tools; the most common |
| Streamable HTTP | Remote server over HTTP with SSE streaming | Remote and cloud servers, production |

MCP tool descriptions follow the same five-element framework as any other tool. The protocol does not exempt them from description quality.

---

## 2.6 MCP secrets and built-in tool behaviour

- Use `${ENV_VAR}` substitution for secrets in version-controlled config. If a team commits a hard-coded key, replace it with substitution and rotate the exposed key.
- The new developer who cannot reach the team's MCP server needs the project config (`.mcp.json`), which they get by pulling the repository, and their own environment variable for the token.

---

## 2.7 Guaranteed structured output with tool choice

For a pipeline that must always receive structured data, set `tool_choice` to `any` so Claude must call a tool. `auto` allows a text reply, which breaks the pipeline. See [Segment 4](04-prompt-engineering-structured-output.md).

---

## 2.8 Practice project: MCP server for developer productivity

**Problem.** Build an MCP server that exposes an internal issue tracker (or a comparable system), and show that Claude picks the right tool even when two tools look similar.

**Proves you can:**
- write descriptions precise enough to avoid selection errors;
- return structured, categorised error responses;
- configure MCP servers at the right scope (project or personal);
- give an agent only the tools it needs.

**Build steps:**
1. Define three or four tools with detailed descriptions: input formats, example queries, and explicit boundaries.
2. Deliberately include two tools with overlapping functions. Test whether Claude picks the right one, then rewrite the descriptions until it does.
3. Return structured errors with an `errorCategory`, an `isRetryable` flag, and a readable description.
4. Configure the server in a project-scoped `.mcp.json`, with environment-variable expansion for credentials. Add a personal server at user scope, and confirm both are available together.
5. Explore incrementally: use Grep to find entry points, then Read to follow imports. Do not read every file up front.

---

## 2.9 Resources for this segment

- Anthropic: tool reference; define tools; troubleshooting tool use; remote MCP servers; tool combinations.
- Model Context Protocol: modelcontextprotocol.io.
- Further course and video material is listed in the [index](index.md#resources).

---

## Verify before the exam

- **Checked (2026-10-20):** `is_error` is the API field on `tool_result` blocks. `errorCategory` and `isRetryable` are not API fields; they are conventions for your own tool responses. Precedence for same-named MCP servers is local, then project, then user, with no field merging (section 2.5).
- **Still open:** the four error categories (transient, validation, business, permission) are the study guide's taxonomy, not an official one. Check the MCP specification for any standard error codes before relying on the category names.
- **Still open:** the MCP transport names (stdio and Streamable HTTP) were not checked against the docs.
