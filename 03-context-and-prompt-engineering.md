# Context and prompt engineering

Prompt iteration, structured output, tool_choice, batch processing, and context management.

## Segment 4: Prompt Engineering and Structured Output (20%)

[← Back to index](01-exam-domains.md)

Exam weight: 20%, about 12 questions.

---

### 4.1 Prompt iteration: choosing the right technique

Match the technique to the symptom.

*Note:* the names in this table ("interview pattern", "test-driven iteration", "batch feedback", "sequential feedback") are the study guide's framing. Anthropic's prompt-engineering documentation does not use these terms. The practices behind them (concrete examples, clear instructions, prompt chaining, and evaluation against success criteria) are covered in the "Prompting best practices" page of the Claude docs.

| Technique | Problem it solves | When to use | Example |
|---|---|---|---|
| Concrete input and output examples | Prose descriptions are read inconsistently | The domain is familiar, the outcome is known, and the spec is ambiguous | A security audit: show before-and-after pairs for passing and failing assessments |
| Test-driven iteration | Complex logic with many interacting parts needs precise feedback | Complex logic with several edge cases | Webhook parsing: write tests for the happy path, fraud detection, fee calculation, and errors; share the failures |
| Interview pattern | You do not know what to ask | Unfamiliar domain; requirements are uncertain | A cloud migration: let Claude ask about networking, consistency, failover, cost, and compliance first |
| Batch feedback | Several fixes affect one another | Fixing A changes B | An error response shape and the logging format, batched because logging depends on the response |
| Sequential feedback | Several fixes are independent | Fixing A does not affect B | Renaming a variable separately from changing the error response |

**Diagnostic questions**
- Is the spec ambiguous? Use examples.
- Is the implementation buggy with specific failure modes? Use tests.
- Am I in unfamiliar territory? Use the interview pattern.
- Are my fixes interacting? Batch them.

**Iterative prompt development.** Draft the prompt; test it on representative inputs; analyse the failures; add explicit criteria or examples for those failure cases; re-test. Repeat until the evaluation suite passes.

**Boundary cases matter more than happy paths.** If Claude already handles the easy cases, more easy examples waste context. Add examples for the ambiguous cases where it gets confused.

---

### 4.2 Few-shot examples

- Use two to four examples. Fewer than two does not establish a pattern. More than four adds tokens without benefit.
- Each example should show its reasoning, so the model learns the principle rather than a literal pattern.
- Cover varied phrasings and formats, plus a contrast example for boundary cases.
- Few-shot is the first tool for inconsistency. It is not the fix for malformed JSON, which needs a schema.

---

### 4.3 Tool use with JSON schemas

tool_use with a JSON schema eliminates **syntax errors** (invalid JSON, wrong types, missing fields). It does **not** eliminate **semantic errors** (a wrong date from the right field, misread context, or fabricated values for required fields).

| Error type | Example | Schema catches it? | Fix |
|---|---|---|---|
| Syntax | `"amount": "two hundred"` where a number is required | Yes: type mismatch | `"type": "number"` |
| Semantic | `"date": "2024-03-15"` when the document says March 20 | No: the format is valid | Validation and retry loop |
| Fabrication | `"date": "2024-01-01"` when the document has no date | No: the format is valid | Make the field nullable |

Syntax errors are fixed by the schema. Semantic errors need a validation layer and a retry loop.

#### Schema design practice

| Practice | Why |
|---|---|
| Mark a field required only if it is always present | A required field the source does not contain pressures the model to fabricate |
| Use `type: ["string", "null"]` for optional fields | Lets Claude state that there is no value, rather than inventing one |
| Add `"unclear"` or `"other"` to enums | Prevents forced categorisation; Claude can flag ambiguity |
| Add field-level descriptions | Disambiguates fields such as "amount" (pre-tax, post-tax, or total) |

**Enum "other" pattern.** Without an `other` option, Claude forces every item into the closest enum value, even when none fits. Use `other` with a free-text detail field for categories you cannot list in advance.

**Required and nullable.** A field that is required but nullable keeps a stable shape while honestly representing missing information.

---

### 4.4 Choosing `tool_choice`

**Decision flow**
- Is structured output required by downstream code?
  - Yes: use `tool_choice` with a named tool. If Claude could sometimes skip the tool, use `auto` instead.
  - No: omit `tool_choice`.
- Does the tool depend on another tool's output? Describe the sequence in the tool descriptions, such as "STEP 2: use this after tool X returns data."
- Is the schema strict enough? Required fields, plus nullable fields for uncertainty. If it is permissive, tighten the schema first.

**Modes**
- `{ type: "tool", name: "..." }` forces a specific tool. On some current models this returns a 400 error (see [Segment 2, section 2.3](04-agentic-systems.md#23-tool-choice-modes)). Pair it with strict tool use where supported.
- `"auto"` lets Claude choose; a conversational reply is also acceptable.
- `"any"` requires some tool call, without naming which.

**Sequencing.** Name the steps in the tool descriptions and the system prompt: STEP 1, STEP 2, STEP 3. The "STEP 1, STEP 2" labelling is a common convention, not a documented requirement. Descriptions and system prompts are guidance: they influence which tool Claude chooses and in what order, but they do not guarantee the order. For a prerequisite that must never be skipped, enforce it in code: obtain and validate the prerequisite, then offer the dependent tool.

**Traps**
- Forcing `"any"` to stop text replies can create loops when the agent is finished.
- Forcing a named tool when the document type is unknown forces the wrong schema. Use `"any"` across several extraction tools instead.

---

### 4.5 Validation, retry and feedback

**Extraction, validation, retry.** Extract the data, validate it against the schema, and retry with the error when validation fails. This works for **mis-extraction**, where the data exists but was read wrongly. It fails when the information is genuinely absent from the source. Retrying cannot extract what is not there.

**Retry with error feedback.** Send back three things: the original document, the failed extraction, and the specific validation error. Without the specific error, the model usually reproduces the same mistake.

**Feedback loops.** Capture structured metadata for every model error:
- input category;
- expected output and actual output;
- error type and the incorrect field;
- model and prompt version, and schema version;
- confidence and any reviewer correction;
- whether a retry succeeded.

Use recurring patterns to improve prompts, schemas, examples, normalisation rules, and validation logic.

**Pydantic in Python pipelines.** Parsing enforces the schema. Custom validators (`model_validator`) enforce rules a JSON schema cannot express, such as sums or date ordering. The `ValidationError` messages supply the per-field text for the retry prompt.

*Checked against the docs:* the Claude SDK's `client.messages.parse()` accepts a Pydantic model as `output_format`, sends the transformed schema, validates the response, and returns `parsed_output`. The structured-outputs page guarantees schema shape, not semantic correctness. The page does not mention `model_validator`, `ValidationError`, or custom validators for sums or date ordering. Those are Pydantic library features, and you write them yourself.

**Self-correction fields** (a study-guide design pattern, not a documented Claude feature). Extract `calculated_total` alongside `stated_total` to flag discrepancies. Add a `conflict_detected` flag, with both conflicting values and their locations, for contradictory source data (for example, two payment-terms statements).

**Detected pattern** (a study-guide design pattern, not a documented Claude feature). Record which document feature triggered each finding, in a field such as `detected_pattern`. This makes systematic analysis of dismissals possible: a pattern dismissed often needs a prompt fix.

---

### 4.6 Batch processing

#### The Message Batches API

- About 50% cheaper than synchronous calls.
- Up to a 24-hour processing window, with **no latency guarantee**. Results may arrive in minutes or take the full day. *Checked:* the docs say most batches complete within 1 hour, batches expire if processing does not finish within 24 hours, and processing may slow with demand. "No latency guarantee" is a fair reading of those statements, not the docs' own words.
- Results are correlated to requests by `custom_id`.
- **Tool use and multi-turn conversations are supported in batch requests.** The documentation says almost any Messages request can be batched, including tool use and multi-turn conversations. Server tools (such as web search and code execution) run their loop inside the batch. *The study guide's earlier claim that batches cannot do multi-turn tool calling is not how the current documentation describes it.* The docs did not confirm the client-tool case in the pages checked, so verify it before relying on it.
- **Limits:** up to 100,000 requests or 256 MB per batch, whichever is reached first. Results are available for 29 days after creation.

#### The matching rule

- **Synchronous (real-time):** blocking workflows where someone or something is waiting, such as a pre-merge review or live customer support.
- **Batch:** latency-tolerant workloads whose results are used later, such as overnight reports, weekly audits, nightly test generation, and batch document extraction.

#### The SLA buffer

Account for the full 24-hour maximum. Buffer = deadline minus 24 hours.
- For a 30-hour window: a 6-hour buffer. Submit every 4 to 6 hours.
- Submit at least 24 hours before the deadline if results must be guaranteed.

#### Sequence

1. Test the prompt on a 5-to-10-document sample.
2. Refine until the sample is accurate.
3. Submit the full batch.
4. Resubmit only the failed `custom_id`s, with targeted changes: chunk oversized documents; add format examples for schema mismatches.

**Why the sample comes first.** Retry arithmetic: 1,000 documents at 75% first-pass accuracy means 250 retries. At 90% it means 100. At 60% it means 400, four times the 90% cost.

---

### 4.7 Syntax and semantic error responses

Structured output design depends on knowing which layer catches which error. See the table in section 4.3. The schema covers the syntax layer. Validation and retry cover the semantic layer. Nullable fields cover fabrication.

---

### 4.8 Practice project: structured extraction pipeline

**Problem.** Extract line-item data from invoices, contracts, or similar documents, with validated totals and confidence-based routing to human review.

**Proves you can:**
- enforce structure with tool use and JSON schemas, not prompt instructions alone;
- apply few-shot examples to ambiguous or varied documents;
- build validation, retry, and feedback loops;
- design a batch strategy that fits latency and cost.

**Build steps:**
1. Gather 10 to 15 varied sample documents.
2. Define an extraction tool with a schema. Mark fields that may be absent as optional or nullable, and confirm the model returns null rather than inventing a value.
3. Add an enum with an `other` plus free-text pattern.
4. Build a validation-retry loop. On a semantic error (for example, line items that do not sum to the total), send back the document, the failed extraction, and the specific error.
5. Add two to four few-shot examples covering the most ambiguous or varied documents.
6. Design a batch path with the Message Batches API for a large, latency-tolerant run. Correlate failures by `custom_id`, so only failed documents are resubmitted.
7. Add field-level confidence scores, and route anything below a threshold to a human-review queue.

**Self-check.** When a field is missing from the source, does the pipeline return null? Does the retry loop tell a fixable formatting error apart from information that is simply absent? Does the batch resubmit only the failures?

---

### 4.9 Multi-pass review and independent review

*Scope note:* this section is the study guide's reasoning and exam framing. The attention-dilution explanation, the integration-pass design, and the self-review argument are not statements from Anthropic's documentation, and the docs were not checked for them. Confidence calibration is covered in Segment 5.

**Attention dilution.** A single review pass over many files gives detailed feedback on some files and superficial comments on the rest. Bugs in the middle of the set are missed, and findings can contradict one another: a pattern flagged in one file is approved in another where the code is identical. A larger context window does not fix this, because the problem is attention quality, not capacity. The study guide uses a 14-file code review as its canonical example.

**The fix: two kinds of pass.**
1. **Per-item local passes.** Each item gets dedicated attention, so local issues are caught consistently.
2. **A cross-item integration pass.** It looks at relationships between items: data-flow issues and pattern consistency. It catches problems that no single item shows.

Batching files into groups helps within each batch, but it misses cross-batch issues. The integration pass is still required.

**Independent review.** The reviewing instance must have no access to the generation context, so it evaluates the code fresh. A model reviewing its own output in the same session keeps its reasoning and is less likely to question its own decisions. Self-review by the same session is therefore not an independent review. Use a separate instance, as covered in [Segment 3, section 3.7](04-agentic-systems.md#37-cicd-and-non-interactive-mode).

**Confidence routing.** Calibrate confidence thresholds against a labelled validation set before using them to route findings. See [Segment 5, section 5.11](03-context-and-prompt-engineering.md#511-human-review-and-confidence-calibration).

**Practice question pattern.** "A code generation session also reviews its own code, and the team finds bugs the review missed. What is the fix?" The answer is an independent instance for review, not the same session.

---

### 4.10 Resources for this segment

- Anthropic: batch processing; structured outputs; handle tool calls; handle stop reasons; increase output consistency.
- Further course and video material is listed in the [index](01-exam-domains.md#resources).

---

### Verify before the exam

- The batch window, discount, and buffer figures come from the study guide. Confirm them against the current batch processing documentation.
- The validation-and-retry details are the study guide's worked patterns. Confirm the exact Pydantic and SDK behaviour against current documentation if you rely on specific names.


## Segment 5: Context Management and Reliability (15%)

[← Back to index](01-exam-domains.md)

Exam weight: 15%, about 9 questions.

---

### 5.1 Context degradation and the summarisation trap

**Summarisation loses precision.** Condensing a conversation compresses numbers, dates, percentages, and the customer's stated expectations into vague text. For example, "refund of $247.83 for order #8891, placed on 3 March" becomes "a refund for a recent order". The agent then acts on a figure that was never agreed.

**The fix: a persistent case facts block.** Extract transactional facts (amounts, dates, order numbers, statuses) into a structured block. Prepend it to every request, outside the summarised history. For multi-issue sessions, each issue gets its own entry, even when issues share an identifier.

Think of the block as a sticky note pinned to a support ticket. The conversation below it can be summarised freely, but the note stays verbatim.

**Never summarise the case facts block.** Other strategies carry different risks, compared in section 5.15.

**Progressive compaction** (summarising old turns) is medium risk: it can lose detail. Separate the conversation into two streams: the case facts (never summarised, exact values) and the narrative (can be summarised, approximate is acceptable).

**Lost in the middle.** *Not in the docs:* the "lost in the middle" description and the claim about start and end reliability are the study guide's framing. Anthropic's long-context guidance does recommend placing long documents near the top of the prompt, above the query and instructions. Models process information at the start and end of long inputs more reliably than in the middle. Prompt reminders ("pay attention to everything") do not fix this. Structure does: put a key findings summary at the start of the aggregated input, and use explicit section headers throughout.

**Positioning rule.** *Docs support:* the long-context guidance says to put long documents and inputs near the top, above the query and instructions, and to wrap documents in XML tags. Its advice is XML tags, where the study guide says section headers, so use XML tags when you structure long inputs. Put critical data at the start of the context: the system prompt and the case facts. Do not rely on its position in the conversation history.

---

### 5.2 Tool result trimming

Tool results can be large. A lookup might return 40 fields, of which five matter. Trim each result to the relevant fields **before** it enters the conversation history. Do this in the tool implementation, or in a PostToolUse-style step.

**Why before, not after.** The API is stateless, so the full history is resent on every turn. A verbose result is paid for again on each later request. Keep the relevant fields. If a field is later needed, re-run the lookup.

*Checked against the docs:* the Messages API is stateless, so you always send the full conversation history, and PostToolUse can replace a tool's output before Claude sees it. *Not in the docs:* the risk ratings below are the study guide's framing.

**Pruning is the safest saving.** It keeps the exact values and loses no data. Subagent isolation (below) is also low risk.

---

### 5.3 Full history and stateless APIs

The Claude API is stateless. Each request must include the **complete** conversation history. Selective truncation breaks coherence. Dropping the earlier turns removes the reason a refund was requested and what was already agreed.

If history is too long, use a summarised form alongside a facts block. Never cut off turns silently.

---

### 5.4 Larger context windows

A larger window does not fix lost-in-the-middle, because capacity is not the same as attention. Cost and latency still grow with length. The facts block still matters, because it keeps exact values in a fixed place.

---

### 5.5 Codebase exploration and degradation

**Context degradation** is the model losing grip on specific findings as verbose output accumulates. The agent starts using generic phrases like "typically" about code it has already read.

*Correction:* the docs describe a closely related effect, which they call *context rot*: "As token count grows, accuracy and recall degrade". So degradation does depend on how many tokens have accumulated. The study guide's "not a token-limit problem" overstates the point. The useful distinction is that a larger window does not stop accumulated noise from degrading recall. The term "context degradation" is the guide's own; the docs use "context rot".

**Attention dilution** is a different problem: uneven depth across files in a single review pass. It belongs to Segment 4's multi-pass review. *Not in the docs:* "attention dilution" is the study guide's term; the docs do not use it.

*Documented mitigations:* the context-window docs name server-side compaction as the primary strategy for long conversations (beta for Claude 4.6 and later), and context editing for clearing old tool results and thinking blocks. The docs also say cached prompt prefixes still occupy the context window. Those are documented options alongside the study guide's pruning and isolation advice.


Comparison of Attention Failures


Failure Mode	Root Cause	Systemic Symptom	Corrective Action

Context Degradation	High noise-to-signal ratio from verbose outputs accumulating over time.	The model hallucinates or defaults to generic phrases ("typically") about code it already saw.	Pruning (cleaning up old tool payloads) or spawning clean isolated subagents.

Attention Dilution	Attempting to analyze excessive breadth/multiple files in a single pass.	Uneven audit quality; missing deep structural flaws because scope is too wide.	Multi-pass review (structuring separate architecture mapping vs. file deep-dives).


#### Mitigations

| Mitigation | What it does |
|---|---|
| Scratchpad file | Writes key findings (class names, file paths, dependencies) to disk and re-reads them before later steps |
| Subagent delegation | Isolates verbose exploration, keeping the main context clean. Its primary benefit is isolation, not speed |
| Summary injection between phases | Carries Phase 1 findings into Phase 2 so agents do not rediscover the same code (the cold-start problem) |
| Crash-recovery manifest | Each agent records explored paths, findings, and next steps as the work proceeds, so a restart resumes from the last checkpoint |
| Proactive `/compact` | Keeps the context lean during long exploration, rather than only at the limit |

**Scratchpad is the primary mitigation.** A finding outside the conversation survives degradation. `/compact` summarises, so it can compress specific values. Keep critical findings in a scratchpad.

**Restarting loses accumulated knowledge.** Save findings to scratchpad files or a manifest before restarting, then inject them into the new session.

**Claude Code context tools**

| Tool | Purpose |
|---|---|
| `/compact` | Compresses the current context, keeping key facts and dropping verbose exchanges. Use it proactively, not only at the limit |
| `--resume` with a session ID | Resumes a previous session and its context |
| `fork_session` | Branches a session for exploratory work without affecting the main one |
| Scratchpad files | Persist intermediate results to disk |
| Crash-recovery manifests | Record completed work and the remaining plan, so work can resume |

**Session resumption.** Use session management for multi-interaction tasks. Do not manually re-send the whole history.

---

### 5.6 Escalation triggers

**Immediate honour rule.** When a customer explicitly asks for a human, transfer immediately. No negotiation, no "let me try one more thing", no asking why. This is tested on every sitting.

**Three valid triggers.** All three are objectively detectable:
1. **Explicit request:** the customer asks for a human.
2. **Policy gap:** the policy does not cover the situation. A documented "no" is an answer, not a gap, and does not need escalation.
3. **Inability to progress:** the agent has tried and cannot advance, for example through a tool error or missing access. Trying several times is not the trigger; being blocked is.

*Source conflict:* the study guide's wording for this trigger says the agent "has tried and failed a measurable number of times". That contradicts the blocker wording above. Use the blocker wording in the exam.

**Two unreliable triggers.** Both are subjective assessments the model cannot make reliably:
- **Sentiment.** Frustration does not track complexity. A furious customer with a simple late delivery is easy to resolve. A calm customer with a policy gap needs escalation.
- **Self-reported confidence.** Models are often confidently wrong on hard cases and uncertain on easy ones.

**Anti-pattern.** "Before I transfer you, let me try one more thing." When a customer asks for a person, the next action is the structured handoff. The handoff contents are in [Segment 1](02-architecture-patterns.md#17-escalation-handoff-contents).

**Exam pattern.** For "the most reliable escalation trigger", the sentiment, confidence, and classifier options are distractors. The answer is an explicit request, a policy gap, or inability to progress.

**Escalation criteria with few-shot examples.** Put explicit criteria and examples in the system prompt. *Docs support:* the prompting best practices recommend examples, and the docs' guidance on consistent output favours explicit instructions. *Not in the docs:* the rule that prompt optimisation comes before a classifier model. That is the study guide's engineering judgement, not a documented requirement.

**Explicit request sequencing.** An explicit request at the start means immediate escalation. A repeated request after an offer of help is the second stage of the frustration rule. *Not in the docs:* "frustration rule" and the sequencing are the study guide's own framing for customer-service escalation. The study guide's earlier point stands on its own: sentiment is not a reliable trigger, and an explicit request is.

---

### 5.7 Ambiguous customer matching

When a search matches several customers, ask for an additional identifier (email, phone, or order number). Never select a match by heuristic, such as most recent or most active. Doing so risks acting on the wrong customer's data.

Disclose nothing about the other matching accounts until the customer is verified.

---

### 5.8 Access failure versus valid empty result

These two look the same without a flag, and confusing them is one of the most dangerous production errors.

- **Access failure:** the tool could not reach the source (timeout, connection error). Consider a retry.
- **Valid empty result:** the tool reached the source and found no matches. This **is** the answer. No retry.

Without an `is_error` flag, the agent treats both as "no results", and gives confidently wrong answers about data it never checked.

---

### 5.9 Error propagation in multi-agent systems

**Structured error context.** When a subagent fails, it returns four things: the failure type, what was attempted, partial results gathered before the failure, and possible alternatives. The coordinator can then decide.

**Error categories.** Transient failures are retried locally. Validation failures go back to Claude for correction. Business failures return a structured explanation. Permission failures are blocked and escalated, not retried. See [Segment 2](04-agentic-systems.md#24-structured-error-responses).

**Silent suppression is the worst anti-pattern.** Catching a timeout and returning `{results: [], status: "success"}` prevents all recovery. The coordinator believes the search worked and found nothing, so it never retries or tries an alternative.

**Workflow termination is also wrong.** Killing the whole pipeline when one subagent fails discards the work the others completed.

**Local recovery first.** Subagents retry transient failures locally before propagating. Only errors that survive local recovery go up, with the attempted actions and partial results.

**Coverage annotations.** A report should note where findings are well supported and where gaps exist. "The geothermal section is limited because the journal source was unavailable" is better than silently omitting it. It tells the reader where coverage is weak and allows a re-run.

**Anti-patterns**
- Returning empty results marked as success.
- Stopping the pipeline on one failure.
- Returning a generic "search unavailable" that hides the query, partial results, and alternatives.
- Treating an access failure and a valid empty result the same way.
- Silently omitting a topic that has gaps.

---

### 5.10 Information provenance and multi-source synthesis

**Claim-source mapping.** Every finding needs five elements: the claim, the source URL, the document name, the supporting excerpt, and the publication date. Without them, attribution is lost during summarisation.

**Attribution dies in synthesis.** Synthesis is the most common failure point. The synthesis step must explicitly preserve and merge the mappings.

**Conflicting sources.** When two credible sources disagree, do not pick one and do not average them. Annotate both values with their attribution and dates, and let the consumer decide. Picking one (for example, the most recent) or averaging presents false certainty and creates a figure no source reported.

**Temporal awareness.** Different dates often explain different numbers. Source A (2023) reporting 8% growth and Source B (2024) reporting 12% is a trend, not a contradiction. Without dates, the reader is likely to treat it as a contradiction.

**Content-appropriate rendering.** Financial data as tables, news as prose, and technical findings as structured lists. Do not flatten everything into one format. Attribution still applies to every row, sentence, and item.

---

### 5.11 Human review and confidence calibration

#### Aggregate metrics trap

An overall accuracy of 97% can hide a 40% error rate on specific document types. Standard invoices might reach 99.5%, while handwritten receipts reach 60%, scanned PDFs 72%, and international documents 45%. The average looks strong because standard invoices dominate the volume.

Validate accuracy by document type **and** field segment before automating.

#### Stratified sampling

Sample from each stratum: document type, confidence band, and field type. Crucially, include **high-confidence** extractions. Low-confidence items already go to human review, so sampling them adds nothing. High-confidence items are automated, so they are the blind spot: a new error pattern the model is confident about passes unseen unless you sample it.

#### Confidence calibration

Raw model confidence is not calibrated. A reported 0.90 might be correct 94% of the time on date fields but 82% on amount fields.

Calibration uses a labelled validation set (ground truth):
1. Group findings by reported confidence band.
2. Measure the actual accuracy within each band, per field type and document type.
3. Set routing thresholds from that data.

Uncalibrated scores are unreliable for automated decisions. The model may be systematically overconfident on certain field types.

#### Reviewer capacity

Reviewers are limited. Route the highest-uncertainty item first, using dynamic ordering, so that each reviewer always receives the most uncertain item remaining. Spreading capacity evenly wastes time on items that are already reliable.

#### Confidence routing hierarchy

Use explicit criteria first, and confidence second. Confidence routes items that already match the criteria. It is not a filter on its own.

---

### 5.12 Provenance versus summarisation, a quick check

- Summarisation destroys numerical precision. Use a facts block for transactional values.
- Information that a summary has dropped cannot be recovered later. Keep the source.

---

### 5.13 Practice project: long-conversation support agent

**Problem.** Build a support agent that uses tools such as `get_customer`, `lookup_order`, `process_refund`, and `escalate_to_human`. It must stay reliable across long, multi-issue conversations, and hand off to a person rather than guess.

**Proves you can:**
- preserve critical information over long interactions;
- design escalation and ambiguity-resolution patterns;
- apply programmatic enforcement where prompt instructions are not reliable enough;
- propagate errors with enough context to recover.

**Build steps:**
1. Define or reuse the four tools.
2. Extract order numbers, amounts, and dates into a persistent case facts block, carried in every turn and kept separate from the summary.
3. Trim verbose tool outputs before they accumulate.
4. Add a programmatic prerequisite: block `process_refund` until `get_customer` returns a verified customer ID. Do not rely on a prompt for this.
5. Write escalation criteria into the system prompt, with few-shot examples: an explicit request for a human, a policy gap or ambiguity, and genuine inability to progress.
6. Test a message with two or more concerns. Confirm the agent addresses each one, not just the first.
7. Simulate a tool timeout mid-conversation. Confirm the error returns the failure type, what was attempted, and any partial results.

**Self-check.** After 15 or more turns, does the agent still hold the correct amount and customer details? Does it escalate immediately when asked for a human? Does it refuse a refund before identity is verified, every time?

---

### 5.14 Resources for this segment

- Anthropic: prompt caching; prompt engineering overview; batch processing (for cost).
- Further course and video material is listed in the [index](01-exam-domains.md#resources).

---

### 5.15 Cost and caching (supporting material)

These points relate to cost and efficiency. They do not override reliability requirements. Cost optimisation is always secondary: "use a cheaper model" is wrong when a task needs deterministic enforcement.

**Strategy comparison** (from the study guide's token-budget section)

| Strategy | How it works | When to use | Risk |
|---|---|---|---|
| Tool output pruning | Trim verbose responses to the relevant fields | Every tool call | Low: keeps exact values |
| Subagent isolation | Run verbose sub-tasks in separate context windows | Deep search, log analysis, audits | Low: clean separation |
| Progressive compaction | Summarise old turns and keep case facts separate | Long conversations (15 or more turns) | Medium: can lose detail |
| Prompt caching | Cache the static prefix across requests | Repeated queries against the same document | Low: pure cost saving |

Pruning is always safe. Summarising history is useful only when necessary, and it is risky for exact values. The case facts block is never summarised.

**Prompt caching** works by prefix matching. Put static content first (system prompt, tools, documents) and dynamic content last (the user message and the current turn). Anything dynamic at the start invalidates the cache for everything after it. Do not put a timestamp in the system prompt; move it to a later message.

**Token-budget hierarchy** for reducing cost without reducing quality:
1. Prune tool outputs.
2. Cache static content.
3. Use the Batch API for non-urgent work.
4. Summarise only when necessary, and never summarise the case facts.

**Caching mechanics** (checked against the prompt-caching documentation)

| Aspect | Detail |
|---|---|
| What is cached | System prompt and static content at the start of the messages |
| Cache read (hit) | 0.1× the base input price (0.05× on Claude Opus 5.5 and Sonnet 5.5; 0.025× on Fable 5.1 and Mythos 5.1) |
| Cache write, 5-minute | 1.25× the base input price |
| Cache write, 1-hour | 2× the base input price (an optional longer lifetime) |
| Minimum cacheable length | Varies by model, from 512 tokens (for example Opus 5.5 and Haiku 5.5) to 4,096 tokens (for example Haiku 4.5). Shorter prompts are not cached, and no error is returned |
| Default lifetime | 5 minutes, refreshed at no cost each time the cache is used. A 1-hour lifetime is available at extra cost |

*Correction:* the study guide's "1,024 tokens" and "about 25% more expensive" figures are model-dependent or incomplete. The break-even figure ("two to three requests") is not in the documentation, so it is unverified.

**Placement rule.** Static content (system prompt, few-shot examples, reference documents) goes first. Dynamic content (the user query, conversation turns) goes last.

**Retrieval (RAG) document selection**

*Not in the docs:* the chunking figures below are the study guide's heuristics, not documented Anthropic values. Verify them against your own retrieval evaluation.

- Chunk size: too small loses context, too large wastes the window. A typical range is 512 to 1,024 tokens per chunk.
- Number of chunks: returns diminish above three to five relevant chunks.
- Relevance threshold: set a minimum similarity score, so low-relevance chunks do not consume context.
- Deduplication: avoid several chunks from the same document.

**Extended thinking.** *Correction:* the docs say thinking tokens are a subset of `max_tokens`, are billed as output tokens, and count toward the context window. So thinking does consume the response budget and the context window. The study guide's claim that it does not consume the response budget is wrong. Effort controls reasoning depth, and higher effort raises quality, latency, and cost. Use it only when the extra reasoning adds value.

**Simple memory aid.** The context window is what Claude knows; extended thinking is how it thinks; the response budget is what it can say back.

**Response truncation.** *Docs support:* if input plus `max_tokens` exceeds the window, generation can stop with `stop_reason: "model_context_window_exceeded"` on Claude 4.5 and later models. *Not in the docs:* the 95% threshold is the study guide's heuristic. The docs describe the stop, not a percentage. Raising `max_tokens` does not fix this, because it only increases the response budget. Reduce the input instead: trim tool outputs, summarise history, or retrieve only relevant passages.

---

### 5.16 Common traps in this segment

- **Progressive summarisation risk.** "The agent forgot the refund amount discussed 20 turns ago" means the summary dropped the exact figure. Preserve precise values during compaction.
- **`/compact` versus scratchpad.** `/compact` compresses in-memory context. A scratchpad persists to disk. For long tasks with crash risk, use both.
- **Larger output budget.** Raising `max_tokens` is not a fix for a full context window.

---

### Verify before the exam

- Caching figures (90%, 25%, 1,024 tokens, five-minute TTL) are the study guide's figures. Confirm them against current prompt-caching documentation.
- The 95% truncation threshold is a heuristic from the study guide, not a documented limit. Do not rely on it as a fact.
