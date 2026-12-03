# Segment 4: Prompt Engineering and Structured Output (20%)

[← Back to index](index.md)

Exam weight: 20%, about 12 questions.

---

## 4.1 Prompt iteration: choosing the right technique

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

## 4.2 Few-shot examples

- Use two to four examples. Fewer than two does not establish a pattern. More than four adds tokens without benefit.
- Each example should show its reasoning, so the model learns the principle rather than a literal pattern.
- Cover varied phrasings and formats, plus a contrast example for boundary cases.
- Few-shot is the first tool for inconsistency. It is not the fix for malformed JSON, which needs a schema.

---

## 4.3 Tool use with JSON schemas

tool_use with a JSON schema eliminates **syntax errors** (invalid JSON, wrong types, missing fields). It does **not** eliminate **semantic errors** (a wrong date from the right field, misread context, or fabricated values for required fields).

| Error type | Example | Schema catches it? | Fix |
|---|---|---|---|
| Syntax | `"amount": "two hundred"` where a number is required | Yes: type mismatch | `"type": "number"` |
| Semantic | `"date": "2024-03-15"` when the document says March 20 | No: the format is valid | Validation and retry loop |
| Fabrication | `"date": "2024-01-01"` when the document has no date | No: the format is valid | Make the field nullable |

Syntax errors are fixed by the schema. Semantic errors need a validation layer and a retry loop.

### Schema design practice

| Practice | Why |
|---|---|
| Mark a field required only if it is always present | A required field the source does not contain pressures the model to fabricate |
| Use `type: ["string", "null"]` for optional fields | Lets Claude state that there is no value, rather than inventing one |
| Add `"unclear"` or `"other"` to enums | Prevents forced categorisation; Claude can flag ambiguity |
| Add field-level descriptions | Disambiguates fields such as "amount" (pre-tax, post-tax, or total) |

**Enum "other" pattern.** Without an `other` option, Claude forces every item into the closest enum value, even when none fits. Use `other` with a free-text detail field for categories you cannot list in advance.

**Required and nullable.** A field that is required but nullable keeps a stable shape while honestly representing missing information.

---

## 4.4 Choosing `tool_choice`

**Decision flow**
- Is structured output required by downstream code?
  - Yes: use `tool_choice` with a named tool. If Claude could sometimes skip the tool, use `auto` instead.
  - No: omit `tool_choice`.
- Does the tool depend on another tool's output? Describe the sequence in the tool descriptions, such as "STEP 2: use this after tool X returns data."
- Is the schema strict enough? Required fields, plus nullable fields for uncertainty. If it is permissive, tighten the schema first.

**Modes**
- `{ type: "tool", name: "..." }` forces a specific tool. On some current models this returns a 400 error (see [Segment 2, section 2.3](02-tool-design-mcp.md#23-tool-choice-modes)). Pair it with strict tool use where supported.
- `"auto"` lets Claude choose; a conversational reply is also acceptable.
- `"any"` requires some tool call, without naming which.

**Sequencing.** Name the steps in the tool descriptions and the system prompt: STEP 1, STEP 2, STEP 3. The "STEP 1, STEP 2" labelling is a common convention, not a documented requirement. Descriptions and system prompts are guidance: they influence which tool Claude chooses and in what order, but they do not guarantee the order. For a prerequisite that must never be skipped, enforce it in code: obtain and validate the prerequisite, then offer the dependent tool.

**Traps**
- Forcing `"any"` to stop text replies can create loops when the agent is finished.
- Forcing a named tool when the document type is unknown forces the wrong schema. Use `"any"` across several extraction tools instead.

---

## 4.5 Validation, retry and feedback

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

## 4.6 Batch processing

### The Message Batches API

- About 50% cheaper than synchronous calls.
- Up to a 24-hour processing window, with **no latency guarantee**. Results may arrive in minutes or take the full day. *Checked:* the docs say most batches complete within 1 hour, batches expire if processing does not finish within 24 hours, and processing may slow with demand. "No latency guarantee" is a fair reading of those statements, not the docs' own words.
- Results are correlated to requests by `custom_id`.
- **Tool use and multi-turn conversations are supported in batch requests.** The documentation says almost any Messages request can be batched, including tool use and multi-turn conversations. Server tools (such as web search and code execution) run their loop inside the batch. *The study guide's earlier claim that batches cannot do multi-turn tool calling is not how the current documentation describes it.* The docs did not confirm the client-tool case in the pages checked, so verify it before relying on it.
- **Limits:** up to 100,000 requests or 256 MB per batch, whichever is reached first. Results are available for 29 days after creation.

### The matching rule

- **Synchronous (real-time):** blocking workflows where someone or something is waiting, such as a pre-merge review or live customer support.
- **Batch:** latency-tolerant workloads whose results are used later, such as overnight reports, weekly audits, nightly test generation, and batch document extraction.

### The SLA buffer

Account for the full 24-hour maximum. Buffer = deadline minus 24 hours.
- For a 30-hour window: a 6-hour buffer. Submit every 4 to 6 hours.
- Submit at least 24 hours before the deadline if results must be guaranteed.

### Sequence

1. Test the prompt on a 5-to-10-document sample.
2. Refine until the sample is accurate.
3. Submit the full batch.
4. Resubmit only the failed `custom_id`s, with targeted changes: chunk oversized documents; add format examples for schema mismatches.

**Why the sample comes first.** Retry arithmetic: 1,000 documents at 75% first-pass accuracy means 250 retries. At 90% it means 100. At 60% it means 400, four times the 90% cost.

---

## 4.7 Syntax and semantic error responses

Structured output design depends on knowing which layer catches which error. See the table in section 4.3. The schema covers the syntax layer. Validation and retry cover the semantic layer. Nullable fields cover fabrication.

---

## 4.8 Practice project: structured extraction pipeline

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

## 4.9 Multi-pass review and independent review

*Scope note:* this section is the study guide's reasoning and exam framing. The attention-dilution explanation, the integration-pass design, and the self-review argument are not statements from Anthropic's documentation, and the docs were not checked for them. Confidence calibration is covered in Segment 5.

**Attention dilution.** A single review pass over many files gives detailed feedback on some files and superficial comments on the rest. Bugs in the middle of the set are missed, and findings can contradict one another: a pattern flagged in one file is approved in another where the code is identical. A larger context window does not fix this, because the problem is attention quality, not capacity. The study guide uses a 14-file code review as its canonical example.

**The fix: two kinds of pass.**
1. **Per-item local passes.** Each item gets dedicated attention, so local issues are caught consistently.
2. **A cross-item integration pass.** It looks at relationships between items: data-flow issues and pattern consistency. It catches problems that no single item shows.

Batching files into groups helps within each batch, but it misses cross-batch issues. The integration pass is still required.

**Independent review.** The reviewing instance must have no access to the generation context, so it evaluates the code fresh. A model reviewing its own output in the same session keeps its reasoning and is less likely to question its own decisions. Self-review by the same session is therefore not an independent review. Use a separate instance, as covered in [Segment 3, section 3.7](03-claude-code-configuration.md#37-cicd-and-non-interactive-mode).

**Confidence routing.** Calibrate confidence thresholds against a labelled validation set before using them to route findings. See [Segment 5, section 5.11](05-context-management-reliability.md#511-human-review-and-confidence-calibration).

**Practice question pattern.** "A code generation session also reviews its own code, and the team finds bugs the review missed. What is the fix?" The answer is an independent instance for review, not the same session.

---

## 4.10 Resources for this segment

- Anthropic: batch processing; structured outputs; handle tool calls; handle stop reasons; increase output consistency.
- Further course and video material is listed in the [index](index.md#resources).

---

## Verify before the exam

- The batch window, discount, and buffer figures come from the study guide. Confirm them against the current batch processing documentation.
- The validation-and-retry details are the study guide's worked patterns. Confirm the exact Pydantic and SDK behaviour against current documentation if you rely on specific names.
