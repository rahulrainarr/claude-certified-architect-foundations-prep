# Agentic systems

Tool design and MCP integration, plus Claude Code configuration and workflows.

## Segment 2: Tool Design and MCP Integration (18%)

[← Back to index](01-exam-domains.md)

Exam weight: 18%, about 11 questions.

**Core idea.** Tool descriptions are the primary routing mechanism. Think of them as address labels: if two labels look nearly identical, the carrier will mix them up. You fix that by writing clearer labels, not by hiring a smarter carrier. Descriptions are written for the model, not for humans.

---

### 2.1 MCP primitives

The Model Context Protocol (MCP) is an open standard that connects Claude to external data sources and tools. One MCP server can serve any compatible client.

| Primitive | Purpose | Controlled by | Example |
|---|---|---|---|
| Tools | Actions Claude can invoke | Model: Claude decides when to call | "Query the database", "create a ticket" |
| Resources | Data exposed for Claude to reason about | App: your app decides when to read | A company's policy documents, a catalogue |
| Prompts | Instruction templates the user chooses | User: triggered like a slash command or menu option | "Analyse code changes using security best practices" |

**Test.** Tools are executed (they do something); resources are read (they provide context). "The agent needs customer data before deciding" points to a resource. "The agent needs to create a ticket" points to a tool.

---

### 2.2 Writing tool descriptions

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

### 2.3 Tool choice modes

| Mode | Behaviour | When to use |
|---|---|---|
| `auto` | Claude decides whether to call a tool or reply directly | Default for most agents |
| `any` | Claude must call some tool; text-only replies are not allowed | When every turn must produce a tool call |
| `tool` (named) | Claude must call the specified tool | Single-tool pipelines where the tool is known |
| `none` | No tool calls; text only | Evaluation or analysis-only turns |

*Verified caveat:* the documentation says forced tool use (`any` or a named `tool`) is not supported on some current models, including Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.1 and Claude Mythos 5.1. On those models the request returns a 400 error. They also skip extended thinking. On models that support it, combine `any` with strict tool use (`strict: true`) to guarantee both a tool call and schema-valid inputs. Check the model before relying on forced tool use.

For sequencing, see [Segment 4](03-context-and-prompt-engineering.md).

---

### 2.4 Structured error responses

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

### 2.5 MCP architecture and configuration scope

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

### 2.6 MCP secrets and built-in tool behaviour

- Use `${ENV_VAR}` substitution for secrets in version-controlled config. If a team commits a hard-coded key, replace it with substitution and rotate the exposed key.
- The new developer who cannot reach the team's MCP server needs the project config (`.mcp.json`), which they get by pulling the repository, and their own environment variable for the token.

---

### 2.7 Guaranteed structured output with tool choice

For a pipeline that must always receive structured data, set `tool_choice` to `any` so Claude must call a tool. `auto` allows a text reply, which breaks the pipeline. See [Segment 4](03-context-and-prompt-engineering.md).

---

### 2.8 Practice project: MCP server for developer productivity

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

### 2.9 Resources for this segment

- Anthropic: tool reference; define tools; troubleshooting tool use; remote MCP servers; tool combinations.
- Model Context Protocol: modelcontextprotocol.io.
- Further course and video material is listed in the [index](01-exam-domains.md#resources).

---

### Verify before the exam

- **Checked (2026-10-20):** `is_error` is the API field on `tool_result` blocks. `errorCategory` and `isRetryable` are not API fields; they are conventions for your own tool responses. Precedence for same-named MCP servers is local, then project, then user, with no field merging (section 2.5).
- **Still open:** the four error categories (transient, validation, business, permission) are the study guide's taxonomy, not an official one. Check the MCP specification for any standard error codes before relying on the category names.
- **Still open:** the MCP transport names (stdio and Streamable HTTP) were not checked against the docs.


## Segment 3: Claude Code Configuration and Workflows (20%)

[← Back to index](01-exam-domains.md)

Exam weight: 20%, about 12 questions.

**Core framework.** Claude Code has four governance layers. Guidance shapes behaviour; enforcement is applied by the harness. The table below sets out each layer.

| Layer | Role | Deterministic? |
|---|---|---|
| CLAUDE.md | Always-on guidance | No |
| Rules (`.claude/rules/` with path globs) | Guidance for matching files | No |
| Skills and slash commands | On-demand procedures | No (Skills are model-invoked; commands are user-invoked) |
| Hooks and settings permissions | Enforcement at the tool boundary | Yes |

**Governing rule.** A requirement that must never be violated is enforced programmatically, with hooks or permissions. A prompt or `CLAUDE.md` line is guidance and cannot guarantee compliance.

---

### 3.1 CLAUDE.md and the memory hierarchy

CLAUDE.md is a Markdown file of persistent instructions that Claude reads automatically. It is a per-project system prompt.

| Level | Location | Scope | Shared? |
|---|---|---|---|
| Enterprise | Managed policy location (for example, `/Library/Application Support/ClaudeCode/CLAUDE.md` on macOS) | All users on the machine; IT-managed | IT-managed |
| User | `~/.claude/CLAUDE.md` | All projects for one user | Personal only; not in git |
| Project | `./CLAUDE.md` or `.claude/CLAUDE.md` | This repository, including CI | Yes, via git |
| Directory | `./src/api/CLAUDE.md` | Files within that directory | Yes, via git |
| Rules | `.claude/rules/*.md` | Files matching a path pattern | Yes, via git |

**Where content belongs**

| Content | Correct location | Why |
|---|---|---|
| Team coding standards | Project CLAUDE.md | Must be shared through git |
| Personal editor preferences | User CLAUDE.md | Personal, not project-specific |
| Test file conventions | `.claude/rules/` with a path glob | Applies only to matching files |
| Hook definitions (PreToolUse blocks) | `.claude/settings.json` (project, shareable), `~/.claude/settings.json` (personal), `.claude/settings.local.json` (personal, gitignored), or managed policy settings | Hooks are defined in JSON settings files, not in CLAUDE.md. Plugin `hooks/hooks.json` and skill or subagent frontmatter also define hooks |
| Reusable workflow | Commands or Skills | Triggered on demand |
| Company security policy that must be enforced | Managed settings (`permissions.deny`, sandbox settings) | Technical enforcement that individual settings cannot exclude |
| Company compliance reminders and coding standards | Managed CLAUDE.md | Behavioural guidance, IT-managed. It loads before user and project CLAUDE.md, but it is guidance, not enforcement |

**Precedence**
- Settings files follow a documented precedence chain, highest first: managed settings, then the command line (`claude --settings`), then project local (`.claude/settings.local.json`), then shared project (`.claude/settings.json`), then user (`~/.claude/settings.json`). A key set at a higher level overrides the same key set lower down. Managed settings sit at the top. *Checked against the current settings documentation.*
- CLAUDE.md files are concatenated and do not follow a strict precedence chain. If two conflict, neither is guaranteed to win. Move the rule into settings or a hook if it must hold.
- *Confirmed against the documentation:* discovered CLAUDE.md files are concatenated into context rather than overriding each other. Content is ordered from the filesystem root down to the working directory, so instructions nearer the working directory are read last. The study guide's wording "more specific scopes override more general ones" is not how the docs describe it. Use "concatenated, ordered, not overridden" in exam answers.
- Distractors that claim "more specific scope wins" or "user overrides project" are not what the official documentation says.

**Imports and size.** Imports organise a large CLAUDE.md into modules, but they do not shrink the context Claude sees. If you need to reduce per-session context, use path-scoped rules.

**Debugging.** The `/memory` command lists the CLAUDE.md, CLAUDE.local.md and other memory file locations, including files that do not exist yet, and opens them for editing. To check which CLAUDE.md and rules files loaded at launch, run `/context`. *Correction:* the study guide said `/memory` lists the files currently loaded.

**User-level config is never shared.** If a teammate is missing a setting, check whether it lives at user level.

---

### 3.2 Path-scoped rules

Rules in `.claude/rules/` with YAML frontmatter (`paths:`) load only when Claude works on a matching file. One file and one pattern give universal coverage for that file type.

- **Rules versus Skills.** Both can auto-activate via frontmatter, but they serve different purposes. Rules stay in context as background guidance, loaded when Claude reads a matching file, so they shape every edit. Skills load on demand as task workflows.
- **Choice rule.** When the question asks for automatic, always-on convention loading for a file type, the answer is a path-specific rule.
- **Example.** A test-file convention: a rule with `paths: ["**/*.test.tsx"]`.

---

### 3.3 Four extension surfaces

| Surface | Location | Trigger | Deterministic? |
|---|---|---|---|
| CLAUDE.md | `./CLAUDE.md` | Loaded at the start of every session | No. The docs describe it as context, not enforced configuration. The study guide's "roughly 70% adherence" figure is not in the docs and should not be used |
| Commands | `.claude/commands/` | User types `/name`. Commands now belong to the Skills system, so Claude can also invoke them unless disabled | Not deterministic |
| Skills | `.claude/skills/<name>/SKILL.md` | Invoked when its description matches, or by name. The description is always loaded; the body loads only when used | No; Claude decides |
| Hooks | Settings JSON files (for example `.claude/settings.json`), plugin hooks, or skill and subagent frontmatter | Lifecycle events on each matching tool call (PreToolUse, PostToolUse) | Yes |

Hooks and settings permissions both enforce behaviour regardless of what the model decides. The docs use a PreToolUse hook for "block an action regardless of what Claude decides", and managed `permissions.deny` for access boundaries. CLAUDE.md and skills guide the model. *Correction:* the study guide said hooks are the only fully deterministic mechanism; settings permissions are also deterministic.

---

### 3.4 Hooks

**PreToolUse** runs before a tool executes. It can block, modify, or allow the call. Examples: block a DELETE on a production table, or validate that a refund is at most $500.

**PostToolUse** runs after a tool call succeeds. A separate PostToolUseFailure event runs after a failed call. PostToolUse can replace the tool's result through `updatedToolOutput`, so it can transform, mask, or log the result. Examples: mask SSN values in responses, or log tool calls for audit.

**Exit codes.** Exit 0 allows the action. Exit 2 blocks the action on events that can block. Any other non-zero code is a non-blocking error, so the action proceeds unless that hook's failure is itself defined to block. Exit 1 is not a policy block. The docs do not say that Claude "tries another approach"; they say the tool call is blocked. The exam tests exit code 2 as the deterministic block signal. *Confirmed in the docs:* a matcher is evaluated against the tool name, for example `Edit|Write` or `Bash`. *Inferred from that rule, not stated as an example in the docs:* a `Bash` call is not matched by an `Edit|Write` matcher. To filter by file path, use the `if` field, which uses permission-rule syntax such as `Edit(*.ts)`.

**Matching is by tool event.** A hook fires only for the tool it matches. A change made through a shell command does not trigger an edit-tool hook. Close that gap with a permission rule or a check outside the agent (see the gates section below).

**Hooks and PostToolUse quality checks.** Use PostToolUse when checks must run after every edit: formatting, linting, unit tests, schema validation, generated-file checks, security scans, or prohibited-pattern detection. A prompt saying "remember to run tests" depends on the model complying. A hook does not.

**Permissions versus hooks.** A path that must never be written is an access boundary: a settings deny rule. A hook adds logic on top. Use the deny rule as the primary control.

**Gates beyond the agent.** A team-wide guarantee needs a gate that runs regardless of which tool or command made the change, such as CI or a pre-commit check. A PreToolUse hook can stop the agent's commit if its matcher or `if` condition matches the commit command. This is guidance on design: the docs confirm the hook can block a tool call, not that it will catch every commit form. A CI check is still needed for commits made any other way.

---

### 3.5 Commands, Skills and plan mode

#### Choosing between commands, Skills, hooks and CLAUDE.md

- **Slash command:** choose it when a person decides the timing, for example a release checklist run before each release. It runs when typed. *Docs note:* custom commands now belong to the Skills system. A file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both create `/deploy`, and existing command files keep working. *Correction:* by default Claude can also invoke these commands, since both you and Claude can invoke any skill. To make a command person-only, set `disable-model-invocation: true` in its frontmatter. Only then does "a person decides the timing" hold. If a personal and a project skill share a name, the personal one runs.
- **Skill:** choose it when the model should recognise the task and run the procedure itself. Write a specific description, so it does not trigger during ordinary editing.
- **Hook:** choose it only when the check must run on every matching tool event.
- **CLAUDE.md:** choose it for always-on guidance. It is not a trigger for an on-demand workflow.

#### Where to put context

- **CLAUDE.md:** needed everywhere in the project.
- **Rules (with a path):** needed for a set of files.
- **`@` reference:** needed for one session. *Unverified:* the docs checked describe `@` imports inside CLAUDE.md. Check the docs for `@` references typed in a prompt before relying on that usage.
- **Inline:** needed for one request.

#### Plan mode versus direct execution

| Mode | What happens | When to use |
|---|---|---|
| Plan mode | Read-only analysis, then a plan, then approval, then execution | Multi-file changes, dependency mapping, architectural decisions |
| Direct execution | Claude edits and runs immediately | Single-file fixes, well-scoped changes, known patterns |

*Verified:* plan mode is read-only analysis, then a proposed plan, then approval before edits. Enter it with Shift+Tab, a `/plan` prefix, or `claude --permission-mode plan`. The exception is interactive terminal sessions with bypass permissions available. *Correction:* the interview pattern is a prompting technique (section 4.1), not a Claude Code mode. The docs describe no interview or clarifying-questions mode.

- **Exam pattern.** Multi-file regressions or changes that broke other files point to plan mode. The fix is the mode, not more tests or a better model.
- **TDD versus plan mode.** New functionality with testable outputs suits test-driven iteration. Refactoring with cross-file dependencies suits plan mode. A simple edit suits direct execution.

---

### 3.6 Codebase exploration: Glob, Grep, Read

Use the search tools in sequence: narrow first, then target, then read.

| Question | Tool |
|---|---|
| Find files by name or path ("all TypeScript test files") | Glob |
| Find where a function or string appears in file contents ("all callers of processPayment") | Grep |
| Read the specific files you identified | Read |
| Modify only after you understand the code | Edit or Write |

The most common mistake is reading every file up front. It wastes context and dilutes attention. The incremental approach is: Glob to find entry points, Grep to locate the relevant functions, then Read the specific files.

**Confusing Glob and Grep is the most common way to lose marks.** Glob matches paths. Grep matches contents.

#### Built-in tools instead of Bash

Use a built-in tool for each operation, not Bash.

| Task | Use | Do not use |
|---|---|---|
| Read a file | Read | `cat` |
| Search code | Grep | `grep -r` |
| Find files | Glob | `find` |
| Edit a file | Edit | `sed`, `perl`, shell editing |
| Write a file | Write | `echo ... > file` |
| Search the web | WebSearch | `curl` plus parsing |

---

### 3.7 CI/CD and non-interactive mode

- **The `-p` flag (or `--print`) enables non-interactive mode.** Claude Code processes the prompt, outputs the result, and exits. Without it, the job waits for terminal input that never arrives, so the pipeline hangs. This is the most-tested CI/CD concept.
- **Session isolation.** The code generator and the code reviewer must be separate Claude instances. Self-review inherits the generator's blind spots. The reviewer must have no access to the generation context, so it evaluates the code fresh.
- **Session management.** Use resume or continue for a multi-interaction task, rather than re-sending the whole history.
- **Headless and automation choices.** The study guide describes three options: routines for repeat work on Anthropic's infrastructure; headless mode with `-p` for pipelines that pipe data through a script; the Agent SDK for programmatic control. *Checked against the current documentation:* the docs describe `-p` (with `--bare` recommended for scripts and CI so results match on every machine), the Agent SDK as available both as a CLI for scripts and CI/CD and as Python and TypeScript packages for full programmatic control, and cloud routines for scheduled work. The docs do not describe the SDK as only for "inside your own product", and they do not call routines "the default".
- **Repeat reviews.** On a second CI run, feed in the prior review's findings so only new or unresolved issues are reported. *Correction:* Segment 4 has no section on this. It appears only in section 3.8, step 7, of this segment.

---

### 3.8 Practice project: configure Claude Code for a team and wire it into CI/CD

**Problem.** Configure Claude Code consistently across developers' machines, and add a CI review step that does not hang, does not duplicate comments across runs, and gives actionable feedback.

**Proves you can:**
- configure the CLAUDE.md hierarchy across user, project, and directory scope;
- use path-specific rules and Skills appropriately;
- judge when plan mode earns its keep;
- run Claude Code non-interactively in a pipeline.

**Build steps:**
1. Create a project-level CLAUDE.md with team standards, and confirm a fresh clone picks it up.
2. Create at least two rules files in `.claude/rules/` with path scoping, and confirm each loads only for matching files.
3. Build a project-scoped slash command in `.claude/commands/`.
4. Build a Skill that runs in a forked context, so its output does not fill the main conversation.
5. Run one well-scoped change with direct execution, and one multi-file change with plan mode. Note where plan mode changed the outcome.
6. Add a CI step that runs Claude Code with `-p` and `--output-format json`, posting structured findings as inline PR comments.
7. On a second run against updated commits, feed in the prior findings so only new or unresolved issues are flagged.

**Self-check.** Does a fresh clone pick up CLAUDE.md with no manual step? Do the path rules load only for matching files? Does the CI step finish without waiting for input? Does the second run avoid repeating comments?

---

### 3.9 Claude Code in action

These features appear in the study guide's "Claude Code in action" notes. Confirm the behaviour of each in the current documentation before relying on it.

- **`/compact` with focus.** Compaction can take an instruction on what to keep, such as how to summarise. Use it proactively, not only at the limit. *Confirmed:* the commands reference lists `/compact [instructions]`, which frees context by summarising the conversation and accepts optional focus instructions for the summary. Rules, skills, and memory files survive compaction.
- **Rewind.** `/rewind` (or Esc twice with an empty prompt) opens a menu. Its options include restoring code and conversation together, restoring either one alone, and summarising from a chosen point. Rewind does not track files changed by Bash commands such as `rm` or `mv`, only the file-editing tools' changes.
- **`/goal`.** The study guide describes it as not stopping after the first attempt until a fast evaluator confirms the stated conditions are met. *Confirmed that `/goal` exists:* it sets a goal, and Claude keeps working across turns until the condition is met or the goal is cleared. *Unverified:* the study guide's detail about a "fast evaluator"; the docs link to a separate page on how evaluation works, which was not checked.
- **Loop and Worktree.** `/loop` is a bundled skill in the docs. The docs mention a `--worktree` flag that works with a linked git worktree. The commands reference lists no `/worktree` command, so the guide's worktree description should be corrected to the flag.
- **Execution options for repeat work.**
  - Cloud routines run scheduled work on Anthropic-managed infrastructure, so your machine does not need to be on. They have a one-hour minimum interval, and they run in a fresh clone without access to your local files. Desktop scheduled tasks run on your machine, and `/loop` runs for the length of a session. *Unverified: the study guide's "default" wording.*
  - Headless mode with `-p` suits a job that runs in your pipeline and pipes data through a script.
  - `--bare` suits CI, where the same results are needed on every run.
  - The Agent SDK suits programmatic control, for example building agent workflows in Python or TypeScript. Its CLI also serves scripts and CI/CD.

---

### 3.10 CLAUDE.md locations, imports and path frontmatter

**Four locations** (from the study guide's CLAUDE.md notes):
- **Managed policy:** organisation-level files controlled by the platform team. They cannot be excluded, so organisation policy always applies.
- **User:** personal preferences, not shared.
- **Project:** shared with the team through git.
- **Local:** `./CLAUDE.local.md` at the project root, for personal project-specific preferences. It is not ignored automatically; add it to `.gitignore` yourself. It exists only in the git worktree where you created it.

The memory-hierarchy table in section 3.1 gives the scope of each location in more detail.

**Imports** organise a large CLAUDE.md into modules. They do not shrink the context Claude sees. Path-scoped rules are the tool for reducing context.

**Path frontmatter.** A rule file begins with a YAML block between two lines of three dashes. The `paths:` key holds one or more glob patterns, for example:

```yaml
---
paths: ["**/*.test.tsx"]
---
```

The rule loads only when Claude works on a file that matches.

**Frontmatter details (confirmed).** `paths` is the only field Claude Code reads from a rule; other fields are ignored without an error. The frontmatter is removed before the rule loads. If the YAML does not parse, Claude Code ignores the frontmatter and loads the rule as if it had no `paths`, so the rule applies to every file. Run `claude --debug` to see the parse error. A rule without `paths` loads unconditionally.

**Instructions and code.** CLAUDE.md and Skills are sets of instructions. Hooks are code that runs. That is why hooks can enforce and instructions cannot.

---

### 3.11 Resources for this segment

- Claude Code memory and hooks documentation (memory, hooks, and settings).
- Further course and video material is listed in the [index](01-exam-domains.md#resources).

---

### Verify before the exam

- **Adherence figure.** The "roughly 70%" CLAUDE.md adherence figure in this guide is not from an official source. Do not treat it as a fact for the exam.
- **Plan mode activation.** The study guide says plan mode is activated with Shift+Tab or `/plan`, and that it blocks write tools until approval. Confirm the activation method and behaviour in the current documentation.
- **Feature names.** The study guide mentions `/goal`, Rewind, Worktree, and `--bare`. These are not in the core exam blueprint, and their current behaviour should be confirmed in the documentation before you rely on them.
- **Skill frontmatter.** The `context: fork` setting is described in the study guide's practice project. Confirm the frontmatter field name in the current Skills documentation.
