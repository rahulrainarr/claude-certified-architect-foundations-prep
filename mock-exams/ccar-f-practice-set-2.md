# CCAR-F Practice Exam, Set 2

**Time limit:** 120 minutes
**Questions:** 60

## Instructions

- This is a closed-book practice exam. Answer every question.
- Each question has four options (A–D), except "Select TWO" questions, which have five options (A–E) and exactly two correct answers. Partial credit is not given for "Select TWO" questions.
- Some stems ask for the LEAST or WEAKEST choice. Read the stem carefully.
- Submit your answers as a single list, for example: `1-C, 2-A, 3-D, 4-AD, ...`
- Do not look up answers while you take the exam.

---

## Questions

**1.** Brightwell Lending onboards small-business borrowers through an agent that runs three checks: a sanctions screen, a verification of the business address against registry records, and a credit score. The address check needs the registry extract, which is valid only for the registered officer named in the record. The sanctions screen must confirm that same officer, and its name format differs from the registry's. The address check must not run on any applicant the sanctions screen has not cleared. The current build starts all three subagents at once and lets each write to the shared application record when it finishes. Last month an address was recorded as verified for an applicant the sanctions screen later rejected. The audit team wants the order of the checks enforced by the data each step receives, not by timing.

- A. Start all three subagents at once, and have the orchestrator reconcile the shared record when they finish.
- B. Run the address check and the sanctions screen in parallel, and discard any address result that the sanctions screen rejects.
- C. Run the sanctions screen first, then pass its cleared officer record as the input to the address check, and run scoring after both.
- D. Let the address check read the sanctions subagent's working log while it runs, so it can stop early on a rejection.

---

**2.** A helpdesk agent delegates log analysis for a payment outage ticket to a subagent. The subagent times out after reading 60% of the log files and returns a partial summary with an error flag. The orchestrator has 40 minutes before the incident channel needs an update. Engineers need a root-cause summary they can act on. Team policy says partial analysis may inform the incident channel only when it is clearly labeled as partial, and the unread files must be named.

Which handling is the LEAST appropriate?

- A. Re-dispatch the analysis to a subagent with a narrower time range.
- B. Post the partial findings with a label that names the files not yet analyzed.
- C. Hold all updates until the subagent's full result arrives, regardless of the 40-minute window.
- D. Present the partial summary as the completed root-cause analysis in the incident channel.

---

**3.** A research subagent is asked to summarize one long regulation as a JSON object. Its response returns with stop_reason "max_tokens", and the object is cut off in the middle of a field. The orchestrator's parser rejects the output, and the report is due in an hour.

- A. Accept the partial object, since most required fields are present.
- B. Re-send the identical request, since the cut-off was probably random.
- C. Discard the task and tell the user the regulation cannot be summarized.
- D. Treat the truncated object as invalid, and re-request with a larger output budget or a narrower summary scope.

---

**4.** Select TWO.

A marketing-operations orchestrator dispatches eight subagents to pull campaign metrics from different vendor APIs and assemble one weekly report. Two vendors respond slowly. In past weeks the orchestrator waited hours on one stalled subagent, and the report was late. Every subagent result must be recorded as complete, failed, or missing before the report is published, and reviewers need to know which vendor data is absent.

- A. Give each subagent its own deadline, and record a subagent that misses its deadline as failed, with the reason.
- B. Keep waiting for every subagent so the report always includes every vendor.
- C. Raise the output limit of each subagent so results arrive sooner.
- D. Record each subagent's final status, publish only when every status is recorded, and mark any missing vendor in the report.
- E. Publish the report once six subagents return, and add the other two in an appendix later.

---

**5.** A law firm's intake agent sends a contract excerpt to a subagent that checks clause numbering. The subagent does not need the client's identity or billing details. Firm policy limits client-confidential data to the smallest set each task needs.

Which approach is the LEAST appropriate?

- A. Send only the clause text the subagent is asked to check.
- B. Send the full client file to every subagent, so none has to ask for more.
- C. Replace client names with placeholders before any subagent receives the text.
- D. Log which subagent accessed which excerpt, and when.

---

**6.** A six-hour reconciliation job crashed at step 4 of 7. Steps 1 through 3 completed and produced validated results, but the conversation context was lost on restart. The team wants the job to finish without repeating work that already passed validation.

- A. Restart from step 1 with the full original transcript pasted into the prompt.
- B. Ask the model to recall the results of steps 1 through 3 from its earlier answers.
- C. Keep everything in one long context, and summarize the run at the end.
- D. Save each validated step's result to durable storage, and resume from the last saved step.

---

**7.** A planning agent can spawn subagents, and each subagent can spawn its own. In one run, a chain of subagents reached 14 levels deep and used the whole run budget before any result was produced. The team wants fan-out to stay bounded.

- A. Allow subagents to spawn further subagents for as long as budget remains.
- B. Cap the nesting depth in the orchestration, and pass a depth counter with each subtask.
- C. Remove subagents entirely, and have the top-level agent perform every step sequentially.
- D. Let the model decide when further spawning is no longer worthwhile.

---

**8.** Select TWO.

A data-platform agent can delete customer records when a support ticket asks for it. Deletions are irreversible, and a policy requires a human reviewer to approve each one. The team wants the approval to be verifiable after the fact, not just requested.

- A. Instruct the model in the system prompt to ask the user to confirm before any deletion.
- B. Require a reviewer's approval, tied to the request ID, to be recorded before the deletion executes.
- C. Auto-approve a deletion when the model's confidence score is above 0.9.
- D. Approve a pending deletion automatically if no reviewer responds within 24 hours.
- E. Log the approver's identity and the request ID alongside each executed deletion.

---

**9.** A competitive-intelligence agent was given a 20-minute limit and reached 14 of its 20 planned sources. The report will be read by an executive deciding on a market entry.

Which handling of the report is the LEAST appropriate?

- A. List the six sources that were not reached.
- B. State which findings were validated and which were not.
- C. Present the report as a complete review of all 20 sources.
- D. Offer to run the remaining six sources as a follow-up.

---

**10.** A customer writes that they will contact their lawyer about a delayed refund. Company policy says any legal threat must be routed to the legal team with the full case, and support must not negotiate it.

- A. Offer the refund immediately, and ask the customer for feedback on the delay.
- B. Ask a clarifying question about the refund amount before deciding how to proceed.
- C. Continue the normal refund workflow, and note the threat in the case history.
- D. Escalate now with a legal-threat reason code, attaching the conversation.

---

**11.** A research system runs three subagents per request. Across a day, the same three subagents repeat identical web searches for requests that ask the same question, and the token spend has tripled. The product team does not want to cut the number of subagents, and results must stay current within the hour.

- A. Raise the cost budget for each run so the system can keep its current pattern.
- B. Reuse validated results for identical subtasks within the hour, keyed by the query.
- C. Let each subagent search independently, so the answers cover more sources.
- D. Remove the orchestrator, so subagents run without supervision and skip coordination.

---

**12.** Two subagents update the same ledger row. Each reads the balance, adds its own amount, and writes the new balance back. The finance team needs both amounts reflected, and no update may be lost.

Which approach is the LEAST appropriate?

- A. Route all writes to each ledger row through one owner.
- B. Give each subagent ownership of a separate row, and merge the rows afterward.
- C. Let both subagents write their new balance, and keep whichever write finishes last.
- D. Write only if the row's version is unchanged since it was read, and retry on conflict.

---

**13.** A verification subagent reports that a company is not on the business registry. The registry query completed successfully, and the subagent returned a schema-valid result with status "not_found".

- A. Retry the query until a record appears.
- B. Treat the result as a tool failure, and re-run the whole pipeline.
- C. Accept "not_found" as a valid result, and carry it into the final answer.
- D. Replace the missing record with the model's best guess of the registration number.

---

**14.** Select TWO.

A research agent keeps calling the search tool with near-identical queries. Its context grows with each result, and by turn 30 it has not written an answer. The team wants the run to finish with a usable answer and to avoid repeating searches.

- A. Add a rule that stops the run after repeated near-identical search calls and forces a final answer from the findings so far.
- B. Raise the temperature so the model produces more varied queries.
- C. Track the queries already run, and pass that list to the orchestrator before each new search.
- D. Tell the model in the system prompt to stop searching once it feels done.
- E. Raise max_tokens so the final answer has more room.

---

**15.** A support platform runs one agent process for many customers. The current build stores the agent's working notes in one shared memory store, and the agent sometimes uses notes from one customer when answering another. The team wants each customer's data isolated, with no cross-customer leakage.

- A. Keep one shared memory store, and let the model choose the most relevant entries.
- B. Clear the shared store every 24 hours to limit how long notes persist.
- C. Ask customers not to include sensitive details in their messages.
- D. Scope each run's memory and state to a single customer identifier.

---

**16.** An agent reports that its task is complete after writing a summary file. The task spec lists five required sections, and the file is missing one of them.

- A. Ask the model to double-check its work and report again.
- B. Check the output file against the spec's required sections before marking the task complete.
- C. Mark the task complete, since the model said it finished.
- D. Ask the user to review the file before the run ends.

---

**17.** A CRM MCP tool requires a customer identifier. The model keeps passing an email address, and the tool returns a generic error. The team wants the model to pass the correct identifier on the first try.

- A. Rename the parameter from customer_id to id.
- B. Add a note about customer identifiers to the system prompt.
- C. Describe the required identifier format in the tool description, and return a clear error result when the input does not match that format.
- D. Let the tool accept any string, and search every field for a match.

---

**18.** An MCP tool must support report generation that takes about ten minutes. The agent must not block for the whole run, and the user needs to know when the report is ready.

- A. Expose a start tool that returns a job ID, and a status tool the agent can call with that ID.
- B. Expose one tool that blocks for ten minutes until the report is ready.
- C. Expose one tool that returns a partial report immediately, and asks the user to refresh.
- D. Ask the user to run the report manually and paste the result back into the chat.

---

**19.** A help agent sometimes needs to call lookup_order, and sometimes it should answer a policy question from its instructions without calling any tool. Both kinds of request arrive in the same session, and the product needs the model to choose.

- A. Set tool_choice to none.
- B. Set tool_choice to any.
- C. Set tool_choice to the named tool lookup_order.
- D. Set tool_choice to auto.

---

**20.** Select TWO.

Two agents update the same shipment record through an MCP tool. Lost updates have occurred when one agent overwrote changes the other had just made. The team wants the tool to prevent silent overwrites, and wants each caller to confirm what was stored.

- A. Make every parameter optional, so each update succeeds regardless of the record's state.
- B. Return success immediately, and write the change later in the background.
- C. Require the version the caller read, and reject any write whose version is stale.
- D. Retry a rejected write silently until it succeeds.
- E. Return the updated record in the response, so the caller can verify what was stored.

---

**21.** Which tool description gives the model the least useful guidance?

- A. "Updates a customer's shipping address by customer_id. Use only after identity verification."
- B. "Updates a record."
- C. "Looks up an order by order_number and returns its status and estimated arrival."
- D. "Cancels a subscription by subscription_id. This cannot be undone."

---

**22.** A document export tool must return a 20 MB PDF to the agent. The agent only needs the file's location to pass to the user, and the team wants to keep the context small.

- A. Return a reference the client can fetch, along with a short summary of the document.
- B. Return the full file, base64-encoded, inside the tool result.
- C. Return only the file's name, and skip the reference.
- D. Split the file into 1,000 small tool results.

---

**23.** A tool deletes every record matching a filter, and the model has been running it with overly broad filters. The team wants the delete to happen only after the caller has seen exactly what it will remove.

- A. Add a sentence to the tool description telling the model to use the tool with care.
- B. Require the caller to repeat the word "confirm" in a free-text reason field.
- C. Make the filter parameter optional, so the model is less likely to pass a broad one.
- D. Add a preview tool that lists what would be removed, and have the delete accept only a token that the preview returned.

---

**24.** A search tool returns at most 100 records per call, but the query matches 4,000. The agent's answer will be wrong if it treats the first page as the full result set.

- A. Return the first 100 records, and say nothing about the rest.
- B. Return an error that the query is too large, and nothing else.
- C. Return the 100 records with truncated set to true, and a cursor for the next page.
- D. Return all 4,000 records in one response.

---

**25.** An MCP server exposes a tool that reverses a refund and can be used only by administrators. The server is shared by every agent session in the company.

Which access design is the LEAST appropriate?

- A. Expose the reversal tool to every session, and note in its description that administrators should use it.
- B. Split the read tools and the admin tools into separate servers, each with its own credentials.
- C. Issue each session a credential that covers only the tools that session needs.
- D. Deny every tool by default, and allow a short list for each role.

---

**26.** A tool's parameter is being renamed from region_code to region. Deployed clients still send region_code.

- A. Rename the parameter, and tell clients to update.
- B. Add region as the new parameter, keep region_code as an alias for a deprecation period, and document the change.
- C. Remove region_code silently, since clients will fail loudly and get fixed.
- D. Keep both names indefinitely without any documentation.

---

**27.** A team needs an MCP server that reads each engineer's personal analytics credentials. The server should work for every engineer without anyone's secret appearing in shared files.

- A. Commit the credential to the project's MCP configuration file.
- B. Put the credential in the shared team configuration.
- C. Use one team service account for everyone.
- D. Configure the server at user scope, reading each person's credential from their own environment.

---

**28.** A project's CLAUDE.md has grown long. It includes the full release procedure, which is used about twice a quarter, alongside the coding standards every session needs. The team wants each session to load only what it usually needs.

- A. Move the release procedure into a project slash command, and keep CLAUDE.md to standards that every session needs.
- B. Add more detail to the release procedure inside CLAUDE.md, so it is complete.
- C. Paste the release procedure into the prompt whenever a release happens.
- D. Delete the release procedure, since engineers can ask a colleague.

---

**29.** A team wants a repeatable multi-step workflow that engineers start by name, and that runs the same steps for everyone.

Which option is the LEAST appropriate?

- A. A custom slash command stored in the project.
- B. A shared subagent definition that carries the workflow's steps.
- C. A README section listing the steps for engineers to copy into the chat.
- D. A script the engineer runs manually, outside Claude Code.

---

**30.** Two tasks in one repository need to run at the same time. Both would edit files in the same directories, and the team wants to avoid one session overwriting the other's changes.

- A. Ask both sessions to avoid editing the same files.
- B. Give each task its own git worktree and branch.
- C. Run both tasks in one session, so they cannot conflict.
- D. Copy the repository once, and let both tasks share that copy.

---

**31.** A CI job runs Claude Code non-interactively to review each pull request. The job should be able to do its review without being given more access than it needs.

Which configuration is the LEAST appropriate?

- A. Run Claude Code in print mode with a fixed prompt file.
- B. Store the API key in the CI platform's secret store.
- C. Limit the job's permissions to the tools and paths the review step needs.
- D. Grant the job every tool permission, so it never stops for approval.

---

**32.** A developer wants to find every file that imports a deprecated function from the repository.

- A. Search the repository for the function name.
- B. Use a file-name pattern search for *.ts.
- C. Read every file one at a time.
- D. Read the package.json file.

---

**33.** Select TWO.

A developer has a long session that has accumulated test logs and old design discussion, and now wants to move to an unrelated bug. The developer wants to keep the open decisions for the feature still in progress.

- A. Paste the whole repository into the prompt, so the agent has full context.
- B. Use /compact with instructions to keep the open decisions for the feature.
- C. Keep all tool output in the session, in case it becomes useful.
- D. Start a new session for the unrelated bug.
- E. Raise max_tokens so the session can hold more output.

---

**34.** Select TWO.

A team wants its MCP server available to every engineer working in the repository. The server needs a credential, and each engineer uses a different account.

- A. Commit a personal API token into the project's MCP configuration.
- B. Check in a project-scoped MCP configuration that contains no secret values.
- C. Have each engineer set their own credential through environment variables on their machine.
- D. Put one shared production key in CLAUDE.md so every session can use it.
- E. Have each engineer add the server to their user-level configuration by hand.

---

**35.** A team needs one rule that every teammate's session follows: do not edit generated files. Which mechanism is the most reliable way to enforce this for everyone?

- A. A line in CLAUDE.md saying not to edit generated files.
- B. A deny rule for edits to generated files, in the committed project settings.
- C. A note in the README that the agent is asked to follow.
- D. A personal user-level setting that each developer configures.

---

**36.** A developer asks a question that requires reading about 40 files across the codebase: where authentication tokens are refreshed. The developer wants the main session to stay focused on the feature it is building.

- A. Delegate the question to an exploration subagent that returns a short answer with file references.
- B. Read all 40 files into the main session, then answer.
- C. Paste the codebase into the prompt before asking.
- D. Answer from memory, without searching the codebase.

---

**37.** A session has finished one feature. The developer now wants to start an unrelated documentation task, and does not want any of the feature's history to influence the new work.

- A. Run /compact to keep the old history in a summary.
- B. Keep working in the same session, since the history is harmless.
- C. Start a fresh session for the documentation task.
- D. Disable all tools so the session stops using context.

---

**38.** Select TWO.

A team has a migrations folder that must never be edited by an agent. Reviewers have found agent edits there in the past, despite a note in CLAUDE.md saying not to make them. The team wants the block to hold in every session.

- A. Add a PreToolUse hook in the project settings that blocks edits to the migrations folder.
- B. Add a sentence to CLAUDE.md asking the agent not to edit migrations.
- C. Ask reviewers to revert any agent edits they find.
- D. Ask engineers to watch for agent edits during their reviews.
- E. Add a permission deny rule for edits to the migrations folder in the project settings.

---

**39.** A team wants a security reviewer that other engineers can invoke by name. The reviewer should check only for security issues, with its own instructions.

- A. Define a subagent in .claude/agents with a focused description and instructions for the security checks.
- B. Add the security checks to CLAUDE.md, so every session reviews for security.
- C. Run a general review, and ignore any output that is not about security.
- D. Paste the security checklist before every review request.

---

**40.** A support-routing classifier must return exactly one of five queue names, and a confidence number from 0 to 1. The downstream router rejects any other value. The model must be given a structured way to return both fields.

- A. A free-text reply with the queue name on the first line.
- B. A string field where the model writes the queue name in any format.
- C. A tool input schema with an enum of the five queue names, and a number field for confidence.
- D. A JSON list of all five queues, each with a score.

---

**41.** Which schema design is the LEAST appropriate for a confidence field when the model cannot estimate confidence?

- A. Make the field nullable, and return null when the model cannot estimate.
- B. Make the field required, and default it to 0.5 when the model cannot estimate.
- C. Allow an "unknown" value in the enum of queue names.
- D. Put the source of the estimate in a separate string field.

---

**42.** An extraction prompt returns "N/A" for missing fields in some records, and omits the field entirely in others. The downstream system needs one consistent way to represent an absent field.

- A. Include an example in the prompt showing an absent field as null, and state that rule.
- B. Tell the model to skip any field it cannot find.
- C. Tell the model to write "N/A" for every absent field.
- D. Add more examples that show only present values.

---

**43.** A downstream ledger requires every amount as an integer count of minor currency units. The source documents show amounts like "$12.50".

- A. Ask the model to return amounts as decimal strings.
- B. Name the field amount_minor_units, with an integer type and a description of the unit.
- C. Ask the model to round every amount to the nearest dollar.
- D. Accept the amount exactly as the document displays it.

---

**44.** A 180-page regulatory filing is passed to the extraction model in one request. The output misses fields that appear near the end of the document.

- A. Paste the filing into the prompt twice, so the model reads it twice.
- B. Raise max_tokens so the model can write a longer output.
- C. Ask the model for a shorter answer.
- D. Split the filing into sections, extract each section with the same schema, and merge the results in code.

---

**45.** A contract extraction schema has a list of amendments. Some contracts have no amendments, and some documents are too unclear to tell. The downstream system must distinguish "none" from "unknown".

- A. Use null for both none and unknown.
- B. Omit the amendments field when there are no amendments.
- C. Use an empty array when the document confirms there are none, and null when the document is unclear.
- D. Use the string "none" in place of the array when there are no amendments.

---

**46.** Select TWO.

A classifier assigns one of four risk labels to insurance claims. Reviewers find that two annotators assign different labels to borderline claims, and the model's labels drift between runs.

- A. Give a decision rule for each label, including examples of borderline cases.
- B. Raise the temperature so the model explores more labels.
- C. Open the prompt with a persona description of an experienced underwriter.
- D. Have the model quote the sentence in the claim that supports its label.
- E. Add more adjectives to the instructions to make them stronger.

---

**47.** A single extraction tool is defined. In some requests the model replies with plain text and never calls it. The product needs the extraction call every time.

- A. Set tool_choice to the named extraction tool.
- B. Set tool_choice to none.
- C. Add more instructions to the prompt.
- D. Remove the extraction tool.

---

**48.** A batch job submits documents and receives results back. The team matches each result to its document by its row position in the output file.

Which approach is the LEAST appropriate?

- A. Match each result to its document by custom_id.
- B. Match each result to its document by its row position in the output file.
- C. Record any result that cannot be matched, for review.
- D. Resubmit an unmatched document by its custom_id.

---

**49.** A prompt contains two instructions. Section 1 says the source dates are in day-month order. Section 3 says all output dates must be ISO 8601. The model sometimes writes the source format into the output.

- A. Keep both instructions, and let the model decide which applies.
- B. Split the prompt into two calls, one for parsing and one for formatting.
- C. State the output rule once, and say separately that the source dates are day-month order.
- D. Delete Section 1, since the output rule is enough.

---

**50.** Two source documents give different due dates for the same invoice. Company policy names the accounting system as the authoritative source for due dates.

Which handling is the LEAST appropriate?

- A. Keep the newer document's date, and do not mention the conflict.
- B. Keep both dates, and flag the conflict for review.
- C. Ask a reviewer to decide between the two dates.
- D. Use the accounting system's date, as policy names it the authoritative source.

---

**51.** A contract's optional guarantor section includes several subfields. The downstream system requires every top-level key to be present in every record. When a contract has no guarantor, the team wants no partial object.

- A. Always fill the guarantor object with empty strings.
- B. Make the guarantor object optional, and leave it out when there is no guarantor.
- C. Make each subfield nullable, and keep all of them present even when the section is absent.
- D. Make the guarantor object nullable, with null when no guarantor section exists and all subfields required when it is present.

---

**52.** An agent calls create_invoice, which times out, and then calls a read-only lookup_invoice_status, which also times out. The invoice system does not support duplicate detection, and the team wants to avoid billing a customer twice.

- A. Retry both calls.
- B. Retry the lookup, and retry the create only with an idempotency key.
- C. Retry neither call, and report the failures.
- D. Retry the create without any check, since the lookup will catch duplicates later.

---

**53.** Select TWO.

A support agent's prompt budget is 60,000 tokens. Each turn, the static policy text of about 30,000 tokens is resent. Tool outputs also return complete records, most of which the agent never uses. The team wants to stay within the budget and keep the answers accurate.

- A. Place the static policy in a prefix that can be cached, and keep the varying content after it.
- B. Include the entire conversation history on every turn.
- C. Remove the system prompt to save tokens.
- D. Paste the full policy into every tool result.
- E. Keep only the fields each tool output needs for the current request.

---

**54.** A session is at 95% of its context window. Requests now fail with a "prompt is too long" error.

- A. Raise max_tokens.
- B. Repeat the key instructions at the top of each message.
- C. Compact the session, or split the work into smaller sessions so the input fits.
- D. Disable prompt caching.

---

**55.** A team updates its model version and sees the summaries change in ways users notice. The team wants to avoid this in future upgrades.

- A. Pin the model version, run a fixed evaluation set against the old and new versions, and compare before switching.
- B. Switch to the newest model immediately, and wait for user complaints.
- C. Test the new version on a few examples that the team already likes.
- D. Raise the temperature so the model's outputs vary more.

---

**56.** A batch job receives four kinds of errors. Which retry decision is the LEAST appropriate?

- A. Retry a 429 rate-limit response with backoff.
- B. Retry a 500 server error with backoff.
- C. Retry a timeout on a read-only request.
- D. Retry a 400 invalid-request response with the identical payload.

---

**57.** A log-search tool returns about 5,000 lines per call. The agent only needs the count of matching errors and a few example lines.

- A. Send all 5,000 lines to the model on each call.
- B. Ask the model to read all lines and count the errors.
- C. Raise the context window so the lines fit.
- D. Run the search in code, and return only the count and a few matching lines.

---

**58.** A team made a decision in one session about which database to use. The decision needs to hold in sessions next week.

Which approach is the LEAST appropriate?

- A. Rely on the conversation history to carry the decision into next week's sessions.
- B. Record the decision in CLAUDE.md or a committed project file.
- C. Store the decision in the team's shared database of decisions.
- D. Note the decision in the team's ticket for the work.

---

**59.** Select TWO.

A team is choosing between the Message Batches API and real-time requests for a nightly job of 20,000 extraction requests. Which two statements about the Message Batches API are true?

- A. It processes requests asynchronously, and results are retrieved by custom_id.
- B. It streams tokens to the client as each response is generated.
- C. It may return results in a different order from the order of submission.
- D. It returns results in the same order as they were submitted.
- E. It suits an interactive chat where a user is waiting for each reply.

---

**60.** A 400-page product manual is included in every request of a question-answering app. Answers have become less accurate as the sessions grow longer, and the team wants to keep the manual available for every question.

- A. Raise max_tokens so the model can use more of the manual.
- B. Put the whole manual in the system prompt, and shorten the other instructions.
- C. Retrieve only the excerpts relevant to each question, and cite them in the answer.
- D. Keep one long session that answers every question.

---

*End of set.*
