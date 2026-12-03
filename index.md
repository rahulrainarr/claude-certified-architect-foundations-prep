# CCAR-F Study Guide: Index

Claude Certified Architect – Foundations (CCAR-F). This index organises the study guide into the five exam domains. Each segment is a standalone Markdown file.

---

## Exam blueprint

| Domain | Weight | Approx. questions (60) | Segment |
|---|---:|---:|---|
| Agentic Architecture and Orchestration | 27% | 16 | [1. Agentic architecture and orchestration](01-agentic-architecture-orchestration.md) |
| Tool Design and MCP Integration | 18% | 11 | [2. Tool design and MCP](02-tool-design-mcp.md) |
| Claude Code Configuration and Workflows | 20% | 12 | [3. Claude Code configuration](03-claude-code-configuration.md) |
| Prompt Engineering and Structured Output | 20% | 12 | [4. Prompt engineering and structured output](04-prompt-engineering-structured-output.md) |
| Context Management and Reliability | 15% | 9 | [5. Context management and reliability](05-context-management-reliability.md) |

Question counts are approximate, from the blueprint weights applied to 60 questions.

---

## Contents by segment

### 1. [Agentic architecture and orchestration (27%)](01-agentic-architecture-orchestration.md)
- [1.1 The agentic loop](01-agentic-architecture-orchestration.md#11-the-agentic-loop)
- [1.2 Model-driven decision-making](01-agentic-architecture-orchestration.md#12-model-driven-decision-making)
- [1.3 Multi-agent architecture: hub and spoke](01-agentic-architecture-orchestration.md#13-multi-agent-architecture-hub-and-spoke)
- [1.4 Session state and resumption](01-agentic-architecture-orchestration.md#14-session-state-and-resumption)
- [1.5 Decomposition and dynamic subtasks](01-agentic-architecture-orchestration.md#15-decomposition-and-dynamic-subtasks)
- [1.6 Enforcement and hooks at the orchestration layer](01-agentic-architecture-orchestration.md#16-enforcement-and-hooks-at-the-orchestration-layer)
- [1.7 Escalation handoff contents](01-agentic-architecture-orchestration.md#17-escalation-handoff-contents)
- [1.8 Practice project: multi-agent research coordinator](01-agentic-architecture-orchestration.md#18-practice-project-multi-agent-research-coordinator)

### 2. [Tool design and MCP integration (18%)](02-tool-design-mcp.md)
- [2.1 MCP primitives](02-tool-design-mcp.md#21-mcp-primitives)
- [2.2 Writing tool descriptions](02-tool-design-mcp.md#22-writing-tool-descriptions)
- [2.3 Tool choice modes](02-tool-design-mcp.md#23-tool-choice-modes)
- [2.4 Structured error responses](02-tool-design-mcp.md#24-structured-error-responses)
- [2.5 MCP architecture and configuration scope](02-tool-design-mcp.md#25-mcp-architecture-and-configuration-scope)
- [2.6 MCP secrets and built-in tool behaviour](02-tool-design-mcp.md#26-mcp-secrets-and-built-in-tool-behaviour)
- [2.7 Guaranteed structured output with tool choice](02-tool-design-mcp.md#27-guaranteed-structured-output-with-tool-choice)
- [2.8 Practice project: MCP server for developer productivity](02-tool-design-mcp.md#28-practice-project-mcp-server-for-developer-productivity)

### 3. [Claude Code configuration and workflows (20%)](03-claude-code-configuration.md)
- [3.1 CLAUDE.md and the memory hierarchy](03-claude-code-configuration.md#31-claudemd-and-the-memory-hierarchy)
- [3.2 Path-scoped rules](03-claude-code-configuration.md#32-path-scoped-rules)
- [3.3 Four extension surfaces](03-claude-code-configuration.md#33-four-extension-surfaces)
- [3.4 Hooks](03-claude-code-configuration.md#34-hooks)
- [3.5 Commands, Skills and plan mode](03-claude-code-configuration.md#35-commands-skills-and-plan-mode)
- [3.6 Codebase exploration: Glob, Grep, Read](03-claude-code-configuration.md#36-codebase-exploration-glob-grep-read)
- [3.7 CI/CD and non-interactive mode](03-claude-code-configuration.md#37-cicd-and-non-interactive-mode)
- [3.8 Practice project: team configuration and CI/CD](03-claude-code-configuration.md#38-practice-project-configure-claude-code-for-a-team-and-wire-it-into-cicd)
- [3.9 Claude Code in action](03-claude-code-configuration.md#39-claude-code-in-action)
- [3.10 CLAUDE.md locations, imports and path frontmatter](03-claude-code-configuration.md#310-claudemd-locations-imports-and-path-frontmatter)

### 4. [Prompt engineering and structured output (20%)](04-prompt-engineering-structured-output.md)
- [4.1 Prompt iteration: choosing the right technique](04-prompt-engineering-structured-output.md#41-prompt-iteration-choosing-the-right-technique)
- [4.2 Few-shot examples](04-prompt-engineering-structured-output.md#42-few-shot-examples)
- [4.3 Tool use with JSON schemas](04-prompt-engineering-structured-output.md#43-tool-use-with-json-schemas)
- [4.4 Choosing tool_choice](04-prompt-engineering-structured-output.md#44-choosing-tool_choice)
- [4.5 Validation, retry and feedback](04-prompt-engineering-structured-output.md#45-validation-retry-and-feedback)
- [4.6 Batch processing](04-prompt-engineering-structured-output.md#46-batch-processing)
- [4.7 Syntax and semantic error responses](04-prompt-engineering-structured-output.md#47-syntax-and-semantic-error-responses)
- [4.8 Practice project: structured extraction pipeline](04-prompt-engineering-structured-output.md#48-practice-project-structured-extraction-pipeline)
- [4.9 Multi-pass review and independent review](04-prompt-engineering-structured-output.md#49-multi-pass-review-and-independent-review)

### 5. [Context management and reliability (15%)](05-context-management-reliability.md)
- [5.1 Context degradation and the summarisation trap](05-context-management-reliability.md#51-context-degradation-and-the-summarisation-trap)
- [5.2 Tool result trimming](05-context-management-reliability.md#52-tool-result-trimming)
- [5.3 Full history and stateless APIs](05-context-management-reliability.md#53-full-history-and-stateless-apis)
- [5.4 Larger context windows](05-context-management-reliability.md#54-larger-context-windows)
- [5.5 Codebase exploration and degradation](05-context-management-reliability.md#55-codebase-exploration-and-degradation)
- [5.6 Escalation triggers](05-context-management-reliability.md#56-escalation-triggers)
- [5.7 Ambiguous customer matching](05-context-management-reliability.md#57-ambiguous-customer-matching)
- [5.8 Access failure versus valid empty result](05-context-management-reliability.md#58-access-failure-versus-valid-empty-result)
- [5.9 Error propagation in multi-agent systems](05-context-management-reliability.md#59-error-propagation-in-multi-agent-systems)
- [5.10 Information provenance and multi-source synthesis](05-context-management-reliability.md#510-information-provenance-and-multi-source-synthesis)
- [5.11 Human review and confidence calibration](05-context-management-reliability.md#511-human-review-and-confidence-calibration)
- [5.13 Practice project: long-conversation support agent](05-context-management-reliability.md#513-practice-project-long-conversation-support-agent)
- [5.15 Cost and caching (supporting material)](05-context-management-reliability.md#515-cost-and-caching-supporting-material)

---

## Cross-cutting principles

These run across several domains. Each segment applies them to its own topics.

- **Guidance versus enforcement.** A requirement that must never fail is enforced by hooks or permissions. A prompt or `CLAUDE.md` line is guidance only.
- **Stop on `stop_reason`, not text.** Completion is `end_turn`, and every loop exit must end in a validated result or a structured escalation.
- **Structured errors.** Failures carry a type, a retry flag, and what was attempted. A valid empty result is not a failure.
- **Preserve precision.** Exact values live in a case facts block or a scratchpad, not in summarised history.
- **Schema versus semantics.** A schema catches syntax errors; validation and retry catch semantic errors; nullable fields prevent fabrication.
- **Independent review.** The generator and the reviewer are separate instances.

---

## Resources

Links from the source guide, grouped by purpose. The source listed many duplicates; each link appears once here.

### Official documentation
- Anthropic: Building Effective AI Agents: https://www.anthropic.com/engineering/building-effective-agents
- Messages API reference: the source names "Messages - Claude API Reference" without a URL. Find it from the Anthropic documentation index.
- Tool use with Claude: https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works
- Handling stop reasons: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
- Handle tool calls: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
- Batch processing: https://platform.claude.com/docs/en/build-with-claude/batch-processing
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Agent SDK overview: https://platform.claude.com/docs/en/api/agent-sdk/overview
- Claude Code memory: https://docs.anthropic.com/en/docs/claude-code/memory
- Claude Code hooks: https://docs.anthropic.com/en/docs/claude-code/hooks
- Model Context Protocol: https://modelcontextprotocol.io/
- Prompt caching: https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching

### Study materials (third party)
- Community practice questions and cheat sheets are listed in the source guide. Treat them as supplements, and verify any claim against official documentation.

### Courses and video
- Claude Certified Architect Foundations preparation courses (Anthropic partner portal): https://anthropic-partners.skilljar.com/page/claude-certified-architect-foundations-prep-courses
- Claude with the Anthropic API (course): https://anthropic.skilljar.com/claude-with-the-anthropic-api
- Building with the Claude API (course): https://www.coursera.org/learn/building-with-the-claude-api
- Prompt engineering courses (Percipio, as listed in the source guide): links appear in the source guide's additional material section.
- Mock exam, Set 1 (Foundational, Easy), on the Percipio platform, as listed in the source guide. Its questions are for practice only.

---

## Source notes

Conversion decisions:
- **Duplicates removed.** The source repeats the Domain 3 build project and several resource lists. Each appears once.
- **Reorganised by domain.** The source mixes domains. For example, hook material appears under Domain 1 and Domain 3. Each topic is placed in the segment where the exam tests it, and cross-links point to the other segment.
- **Lists of links.** Repeated link blocks are consolidated into the Resources section above.
- **Wording.** The content is preserved. Typographic fixes and minor rewording are the only changes.

Items to verify before the exam (the study guide does not cite official sources for these):
- The CLAUDE.md adherence figure ("roughly 70%") in Segment 3.
- The prompt-caching figures and cache lifetime in Segment 5.
- The "95% of window" truncation threshold in Segment 5.
- Feature names not in the core blueprint: `/goal`, Rewind, Worktree, `--bare`, and routines (Segment 3).
- The precedence rule for same-named MCP servers across scopes (Segment 2).
- The `context: fork` Skill setting (Segment 3).

Each segment ends with its own "Verify before the exam" notes.

Conflicts within the source, flagged in the segments:
- **Escalation trigger for "inability to progress".** The source says "tried and failed a measurable number of times". Its own correction says blocked, not attempt count. Segment 5, section 5.6, uses the blocker wording.
- **CLAUDE.md precedence.** The source says both "more specific scopes override" and "neither is guaranteed to win". Segment 3, section 3.1, notes the conflict.

Editorial additions: section 5.12 is a summary of points made elsewhere in the source, not a separate source section.

## Validation log (2026-10-20)

Checked against the Claude Code and Claude Platform documentation.

**Corrected**
- MCP duplicate names: precedence is local, then project, then user, with no field merging (Segment 2, 2.5).
- CLAUDE.md: files are concatenated, not overridden (Segment 3, 3.1).
- `errorCategory` and `isRetryable` are not API fields; `is_error` is (Segment 2, 2.4).
- Forced `tool_choice` (`any` or a named tool) returns 400 on some current models (Segments 2 and 4).
- Batches support tool use and multi-turn conversations (Segment 4, 4.6).
- Prompt caching: minimum length is model-dependent, and the 1-hour lifetime and multipliers are added (Segment 5, 5.15).
- Stop reasons: `model_context_window_exceeded` and `refusal` details added (Segment 1, 1.1).
- Hook exit codes: exit 2 blocks, but Claude does not "try another approach" per the docs (Segment 3, 3.4).

**Confirmed without change**
- `${VAR}` and `${VAR:-default}` expansion; project scope in `.mcp.json`; user scope in `~/.claude.json`.
- Rules: `paths:` frontmatter; `@` imports; managed-policy CLAUDE.md locations.
- Skills: `.claude/skills/<name>/SKILL.md`; `context: fork`; description loaded, body on use.
- Hook events and matcher behaviour; SubagentStart and SubagentStop; Stop converts to SubagentStop.
- `is_error` on tool results; 50% batch discount; 24-hour expiry; 100,000-request and 256 MB limits; 29-day result window.

**Still unverified** (not found in the pages checked, or not checked)
- MCP transport names (stdio, Streamable HTTP).
- `/goal`, `/worktree`, `/compact` instructions, `fork_session`, and `/rewind` behaviour.
- The batch break-even figure, and the "2–4 few-shot examples" rule, which is course guidance rather than documentation.
- The four tool error categories (transient, validation, business, permission), which are a study-guide taxonomy.
- Plan mode activation (Shift+Tab or `/plan`).

---

*Converted from `CCAR-F -study guide.docx` on 2026-10-19.*
