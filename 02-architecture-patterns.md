# Architecture patterns

Agentic loops, multi-agent coordination, session state, and escalation.

## Segment 1: Agentic Architecture and Orchestration (27%)

[← Back to index](01-exam-domains.md)

Exam weight: 27%, about 16 questions. This is the largest segment.

---

### 1.1 The agentic loop

The agentic loop is the control pattern that makes a stateless API behave as a multi-step system. Your code sends a message, inspects `stop_reason`, executes any requested tools, feeds the results back, and repeats until Claude signals completion.

**Four-step lifecycle**

| Step | What happens | Who controls it |
|---|---|---|
| 1. Send request | Call the Messages API with the full conversation history: system prompt, prior messages, and tool results from the last iteration. | Your code |
| 2. Inspect `stop_reason` | Read `stop_reason`. This is the only reliable signal for what happens next. | Your code reads it; Claude sets it |
| 3. If `tool_use`, execute | Execute the requested tools, append the results to the history, and loop back to step 1. | Your code executes; Claude chose |
| 4. If `end_turn`, stop | Claude has finished. Present the final response. | Claude signals; your code stops |

**Why the loop exists.** The Messages API is stateless: each request is independent, and Claude does not remember earlier calls. The loop creates statefulness by appending every response and tool result to the growing messages array, so each request carries everything that happened before.

**The most common implementation bug.** Tool results must be appended to the conversation history. If they are not, the model never sees what the tool returned and has nothing new to act on on the next iteration.

#### `stop_reason` values

| Value | Meaning | Your code must | Exam frequency |
|---|---|---|---|
| `end_turn` | Claude finished its response. No tool calls needed. | Stop the loop and return the content. | High; tested as the loop terminator |
| `tool_use` | Claude wants to call one or more tools. | Execute the tools, append the results, and loop. | High; the most-tested value |
| `max_tokens` | The response was truncated mid-generation. | Either continue, or escalate if the work is incomplete. | Medium; tests context management |
| `stop_sequence` | A custom stop sequence was matched. | Handle the partial response by your stop-sequence logic. | Low |

The documentation also lists `pause_turn` (a server-tool loop reached its iteration limit; send the content back to continue), `refusal` (read `stop_details` and retry on a fallback model), and `model_context_window_exceeded` (treat the response as truncated). For the exam, focus on `tool_use` and `end_turn`. In production, treat any value other than `end_turn` as "not finished; investigate why."

#### Anti-patterns for loop control

- **Checking text presence to decide completion.** Claude can return text alongside `tool_use` blocks in the same response ("Let me look up your order" followed by a lookup call). Text presence does not mean the agent is finished. Use `stop_reason`.
- **Iteration caps as the primary control.** A cap of 10 loops either cuts off work that needs 12 or wastes iterations on a task that finishes in 3. Caps are acceptable as a **safety net** (a maximum bound) but never as the primary stopping mechanism, and they are not a fix for premature termination.
- **Forcing `tool_choice: "any"` to stop text returns.** This creates an infinite loop when the agent is genuinely finished.

#### Exam language

- "The agent stops mid-task": the answer is to switch to a `stop_reason` check. Reject iteration caps and stronger prompts.
- "How should this agent determine completion?": `stop_reason === "end_turn"`.
- "Which safety mechanism is appropriate?": iteration caps as a fallback, not as the primary mechanism. The exam uses "primary" and "fallback" deliberately.

#### Guards and termination

Every loop needs an exit condition and three guards for tasks that might run long.

- **Guards:** iteration limit, token budget, and timeout. Choose realistic values from typical call latency plus headroom. Set them even for short loops, since they cost nothing.
- **Decision tree for a terminal condition:**
  - Does the loop have a clear terminal condition? If yes, check that all three guards are present. If any is missing, add it. If there is no terminal condition, add one (for example, `stop_reason === "end_turn"`).
  - Can the task run indefinitely (research, multi-step workflows)? Require all three guards. For bounded tasks (extraction, verification), an iteration limit plus a timeout is sufficient.
  - Can the loop fail repeatedly (retries)? Add an escalation threshold: retry N times, then escalate. Otherwise, escalate on the first failure.
  - Do you need to track state across iterations? Keep the full history and pin the case facts block.
  - Is the context window at risk (above roughly 100k tokens)? Use a case facts block, not progressive summarisation.
- **Key principles:**
  - Escalation is a success outcome when the agent is out of resources and hands off correctly.
  - No infinite loops: every loop needs an exit.
  - Handle `max_tokens` gracefully: check whether the work is done; if not, escalate.

#### Exit conditions and the termination invariant

Every exit must end in one of two outcomes: a **validated resolution** or a **structured human escalation**. This applies to normal success, the iteration limit, time limits, token or cost exhaustion, tool failure, tool denial, low confidence, missing authorisation, user-requested escalation, interruption, and unrecoverable business errors.

Pattern for the loop:

```python
while state.can_continue():
    response = call_model(state.messages)

    if response.stop_reason == "tool_use":
        tool_result = execute_authorized_tools(response)
        state.append_complete_turn(response, tool_result)
        continue

    if resolution_is_complete(response):
        return validate_and_finalize(response)

    if should_escalate(response, state):
        return build_structured_handoff(state)

return build_structured_handoff(
    state,
    reason="loop_terminated_without_validated_resolution",
)
```

The loop must not fall through and return an incomplete answer.

**Pairing contract.** When the model returns `tool_use` blocks, the complete assistant turn containing them must be appended before the corresponding `tool_result` blocks.

#### Workflow versus agent

Workflows and agents sit on a spectrum of model autonomy. Anthropic's guidance identifies five patterns:

| Pattern | Description | Typical use | Autonomy |
|---|---|---|---|
| Prompt chaining | Each step is predetermined; output of one call feeds the next | ETL pipelines, document processing | Lowest |
| Routing | A classifier routes input to a specialised handler | Email triage, ticket classification | Low |
| Parallelisation | Multiple calls run at once; an aggregator combines the results | Multi-section document analysis | Low |
| Orchestrator-workers | A central instance decomposes the task; workers execute | Complex research, code refactoring | Medium |
| Autonomous agent | Claude decides tools, interprets results, and iterates until done | Customer support, debugging, open-ended investigation | Highest |

**Exam cue.** "The same steps every time" or "predetermined path" means workflow. "Depends on what Claude discovers" or "cannot be determined in advance" means agent.

**Pattern questions:**
- *Which architecture?* The key is path predictability. Known steps mean workflow; a path that depends on intermediate results means agent.
- *What is wrong with this architecture?* Over-engineering means using an agent for a fixed pipeline. Under-engineering means using a fixed workflow for an open-ended investigation.
- *Which sub-pattern fits?* Know the trade-offs between chaining, routing, parallelisation, and orchestrator-workers.

**Traps.**
- A nightly ETL pipeline with fixed steps should be a workflow with explicit validation. Adding agent autonomy adds cost and unpredictability.
- Debugging a production issue from a stack trace needs an agent, because each step depends on what the investigation finds.

---

### 1.2 Model-driven decision-making

In an agentic loop, Claude decides which tool to call from the current context. That is model-driven decision-making. Pre-configured decision trees or fixed tool sequences, where the developer hard-codes which tool runs when, are the alternative.

The exam favours model-driven approaches, because they handle situations the developer never mapped out. There is one critical exception: **when business logic demands deterministic compliance** (financial operations, security checks, regulatory requirements), programmatic enforcement with hooks overrides model-driven flexibility. This principle runs across all five domains. See [Segment 3](04-agentic-systems.md) for hooks.

---

### 1.3 Multi-agent architecture: hub and spoke

A central **coordinator** receives a complex task, decomposes it into subtasks, and dispatches each to a specialised **subagent**. Each subagent has its own isolated context, scoped tools, and focused instructions. The coordinator collects results, handles errors, and synthesises the final output.

**Cardinal rule.** All communication flows through the coordinator. Subagents never communicate directly with each other, for any reason. Centralisation gives three things: observability (one place to log), consistent error handling, and controlled information flow.

**No shared memory between invocations.** If the coordinator calls a subagent twice, the second invocation knows nothing about the first. There is no shared store, session state, or persistent memory between subagent calls.

#### Subagent design principles

| Principle | Guidance | Why |
|---|---|---|
| Tool limit | 4 to 5 tools per subagent at most | 18 or more tools degrade tool selection |
| Context scope | Only what the subtask needs | Irrelevant context pollutes reasoning and wastes tokens |
| Role focus | One clear role per subagent | A "search agent" with search tools, not a generalist with 15 capabilities |
| Independent instances | A separate Claude instance per subagent | Prevents context leakage and enables parallel execution |

#### Structured error context from subagents

When a subagent fails, it returns a structured error with the failure type, the attempted query, any partial results, and a suggested next action. The coordinator can then retry, reassign, or report the gap transparently. Dropping a failed subagent's results and presenting the rest as complete is the most commonly tested anti-pattern in multi-agent questions. See [Segment 5](03-context-and-prompt-engineering.md) for the access-failure versus empty-result distinction.

#### Where incomplete output comes from

If the output is incomplete in **scope** (not depth), the coordinator's decomposition is almost always the root cause. The fix is better decomposition that covers the full breadth of the topic. It is not better search queries, a more capable synthesis agent, or more subagents.

Common traps:
1. Blaming downstream subagents for coverage gaps when the coordinator's decomposition was too narrow.
2. Assuming subagents share memory or inherit the coordinator's conversation history.
3. Proposing direct inter-subagent communication as an efficiency improvement.
4. Adding subagents to fix a decomposition problem. They receive equally narrow assignments.

When the exam describes incomplete output where every subagent succeeded, the root cause is the coordinator's decomposition.

#### Subagent lifecycle hooks (Agent SDK)

- **SubagentStart:** fires when a subagent is spawned. Use it to log, validate, or rate-limit invocations.
- **SubagentStop:** fires when a subagent completes. Use it to validate output schema, strip sensitive data, or log performance.
- **Subagent-scoped hooks:** subagents can define their own PreToolUse and PostToolUse hooks in their definition frontmatter. These apply only to that subagent.
- **Stop-hook conversion:** Stop hooks in subagent frontmatter are converted to SubagentStop events at runtime.

---

### 1.4 Session state and resumption

- **Session management:** when a question asks about maintaining context across interactions with the same task, the answer is session management (resume or continue), not re-sending the entire conversation history manually.
- **Crash recovery:** write a manifest of completed work and the remaining plan, so work can resume after an interruption. See [Segment 5](03-context-and-prompt-engineering.md).

---

### 1.5 Decomposition and dynamic subtasks

- A fixed checklist written before any evidence is gathered, executed in full regardless of findings, is the weakest design.
- Adaptive decomposition follows a loop: inspect the current state, identify the next smallest useful subtask, execute it, evaluate what changed, then add, remove, reorder, or refine the remaining subtasks.
- Preserve completed evidence, newly discovered dependencies, blockers, authorisation state, assumptions, remaining questions, confidence, and escalation conditions when the plan changes.
- Batching files into groups helps within each batch but misses cross-batch issues. You still need an integration pass. See [Segment 4](03-context-and-prompt-engineering.md) for the multi-pass review pattern.

---

### 1.6 Enforcement and hooks at the orchestration layer

Two enforcement styles are relevant to orchestration:

- **Programmatic enforcement (deterministic):** rules enforced in code that runs every time, such as hooks, validators, and middleware. They cannot be bypassed by prompt engineering, user manipulation, or model behaviour.
- **Prompt-based enforcement (probabilistic):** behavioural guidance in the system prompt. Claude follows these most of the time, but a sufficiently creative input can cause deviation. Suitable for tone, style, and non-critical preferences.

**Language cues.** "Must never", "always enforce", "guaranteed", and "compliance" point to programmatic enforcement (PreToolUse or PostToolUse hooks). "Should", "prefer", "guide", and "encourage" point to prompt-based instructions. "Be conservative" with no specific criteria is a distractor: it is too vague, and the answer is to define explicit criteria.

**Example.** Block a DELETE on production tables, or validate that a refund amount is at most $500, with a PreToolUse hook.

---

### 1.7 Escalation handoff contents

When escalating to a human, the handoff must be **self-contained**. The human does not have access to the conversation transcript. The exam tests these five fields:

1. **Customer ID:** so the human can pull up the account.
2. **Conversation summary:** what was asked and attempted.
3. **Root-cause analysis:** the agent's assessment of the underlying issue.
4. **Refund amount:** the specific figure, not a vague reference.
5. **Recommended action:** what the agent believes the human should do.

See [Segment 5](03-context-and-prompt-engineering.md) for the escalation triggers.

---

### 1.8 Practice project: multi-agent research coordinator

**Problem.** Build a coordinator that researches a topic and produces a cited report, delegating to at least two specialised subagents (for example, one that searches the web and one that analyses documents).

**Proves you can:**
- handle `stop_reason` correctly in an agentic loop;
- orchestrate a coordinator and subagents, including decomposition and delegation;
- pass context explicitly, since subagents do not inherit conversation history;
- design multi-step workflows with programmatic enforcement where it matters.

**Build steps:**
1. Define an agent definition for the coordinator and for each subagent, with system prompts and tool restrictions.
2. Give the coordinator the ability to spawn subagents.
3. Build the loop: continue while `stop_reason` is `tool_use`, stop when it is `end_turn`.
4. Have the coordinator decompose the topic dynamically, not from a fixed list.
5. Spawn subagents in parallel where possible.
6. Pass each subagent's full context in its prompt.
7. Separate claims from metadata (source URL, document name, date) so attribution survives synthesis.
8. Add an iterative refinement loop: the coordinator reviews the synthesis for gaps and re-delegates before finishing.
9. Test with a broad topic and check whether the decomposition covers its full breadth.

---

### 1.9 Resources for this segment

- Anthropic: Building Effective AI Agents; Messages API reference; Tool use with Claude; Handling stop reasons; Agent SDK overview.
- Course and video material is listed in the [index](01-exam-domains.md#resources).

---

### Verify before the exam

- The live Messages API returns more `stop_reason` values than the two focused on for the exam. Confirm the current list against the official API reference.
- Subagent lifecycle hook names and behaviour come from the Agent SDK. Confirm them in the current SDK documentation.
