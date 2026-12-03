# Practice scenarios

Two original 60-question practice sets, each timed at 120 minutes. Answer keys are not included.

## CCAR-F Practice Exam, Set 1

**Time limit:** 120 minutes
**Questions:** 60

### Instructions

- This is a closed-book practice exam. Answer every question.
- Each question has four options (A–D), except "Select TWO" questions, which have five options (A–E) and exactly two correct answers. Partial credit is not given for "Select TWO" questions.
- Submit your answers as a single list, for example: `1-C, 2-A, 3-D, 4-AD, ...`
- Do not look up answers while you take the exam.

---

### Questions

**1.** Halden Mutual uses a claims-triage agent built on the Messages API. An orchestrator delegates to three subagents: policy lookup, document extraction, and payout calculation. The payments system accepts only two outcomes for a claim: a settled record that passes its resolution schema, or an escalation record routed to a human adjuster. Recently, some claims ran for dozens of turns and ended with a free-text summary the payments system could not parse. The orchestrator's loop currently stops when the model returns a message with stop_reason "end_turn", and downstream code then reads whatever text came back. Adjusters also report that the policy subagent sometimes returns results long after the others, and the loop keeps running on those claims. Compliance requires that every claim leave the agent in exactly one of the two valid states, whatever the model does on a given claim. The team lead wants the change that holds regardless of model behavior and that a reviewer can audit later.

- A. Add an instruction to the system prompt that the model must always return valid JSON and must escalate after ten turns.
- B. Cap the orchestration loop with a limit enforced in code, validate the final output against the resolution schema in the harness, and write an escalation record when either check fails.
- C. Raise max_tokens so the final summary is never cut off before the model finishes writing it.
- D. Ask the payout subagent to return a confidence score and settle only claims above a fixed threshold.

---

**2.** A telecom support assistant handles billing disputes. Its triage flow runs five investigation steps before a case goes to a human agent: account lookup, plan history, usage analysis, fraud check, and credit eligibility. The product spec says the investigation must finish before handoff so the agent gets full context. Last week a customer wrote, in the first message, "I need to speak to a person about this charge. I'm not doing this with a bot." The assistant ran the account lookup and two more checks before offering escalation, and the customer left the chat. Compliance notes that explicit requests for a human must be honored without delay. The team is revising the flow, and the revision will be reviewed against the compliance note.

Which handling of the customer's request is the LEAST appropriate?

- A. Hand off at once and attach a summary of what the customer has already said.
- B. Send one short acknowledgement, then hand off to a human agent.
- C. Complete the account lookup, plan history, usage, fraud, and credit checks before handing off, so the human agent receives a full investigation.
- D. Hand off at once and let the human agent decide whether any of the checks are still needed.

---

**3.** A subagent queries a customer-records server for open invoices on account 4471. The server returns an empty list. The orchestrator is configured to retry any subagent call that returns no data. In a previous incident, a different account returned an empty list because the service account lacked read permission on that partition, and the server reported it as an error code rather than an empty list. Account 4471 is a new customer with no invoices yet.

Which handling is best?

- A. Retry the query three times, since empty results are often transient.
- B. Mark the account as having a data error and escalate it to the platform team.
- C. Ask the model to infer from the signup date whether invoices probably exist.
- D. Record that no open invoices exist for account 4471, and route error responses through a separate retry or escalation path.

---

**4.** Select TWO.

A procurement agent reviews purchase requests for a manufacturing firm. Compliance requires that every run ends in either a validated approval or rejection, or a structured escalation to the procurement lead. Runs that end without a decision are treated as a control failure. Two of the team's proposals must be enforced in code rather than by asking the model to behave.

- A. Enforce a maximum number of tool-calling turns in the harness. When the limit is reached, write an escalation record containing the partial findings.
- B. Add "always reach a decision" to the system prompt, and log any run whose final message does not contain a decision.
- C. Increase max_tokens on each request so the final decision is never truncated.
- D. Validate the final decision object against the approval schema before recording it, and route any object that fails validation to the escalation queue.
- E. Run each request twice and accept the decision only when both runs agree.

---

**5.** A research agent is running a long analysis for a pharmaceutical company. Each run has a fixed cost budget enforced by the harness. Partway through a run, the budget is reached. The agent had already produced a resolution that passed the output schema validation about one minute earlier, and the remaining work was optional refinement.

Which response is the LEAST appropriate?

- A. Return the earlier validated resolution, flagged as produced at the cost limit.
- B. Write an escalation record that holds the run state and the partial work for a later review.
- C. Discard the validated resolution and return a generic failure message to the caller.
- D. Resume from the last checkpoint after the cost budget is raised with approval from the account owner.

---

**6.** A platform team is migrating 40 microservices from an old HTTP client wrapper to a new one. All 40 services import the same shared client library, and the library's public API must change first, because the services call it with the new signature. The migration agent can run subagents in parallel. Each service's test suite runs in about two minutes, and the library's own tests must pass before any service change is merged.

Which plan is best?

- A. Fan out all 40 service migrations and the library change to parallel subagents at the same time.
- B. Update the shared library first and verify its tests, then fan out the 40 service migrations in parallel.
- C. Migrate the 40 services one at a time in sequence, leaving the library until the end.
- D. Let each service subagent edit the shared library as it needs, so the library changes stay local to each run.

---

**7.** A data-export agent pulls records from a paginated API. Each response includes a has_more flag and a cursor. In testing, the model sometimes reports "All records have been exported" after reading only three of five pages, because it did not look at the flag. The harness writes the final file itself, and the export is considered complete only when the record count in the manifest matches the server's reported total.

Which approach best prevents false completion claims?

- A. Add a system prompt instruction telling the model to report completion only after all pages are exported.
- B. Have the harness keep following the cursor while has_more is true, and accept completion only when the manifest count matches the server total.
- C. Switch to a larger model that is less likely to skip pages.
- D. Lower the temperature so the model follows the pagination steps more consistently.

---

**8.** An orchestrator needs a research subagent to check one clause in a 40-page supplier contract. The subagent should not need the rest of the project's history to answer.

- A. Give the subagent the clause reference, the specific yes-or-no question, and the required output format.
- B. Give the subagent the full contract and the full conversation so far, so it has every detail.
- C. Ask the subagent to read the results of every earlier subagent before it starts.
- D. Give the subagent the orchestrator's complete plan so it knows where its clause fits.

---

**9.** A legal-operations team asks an assistant to find every contract in a 300-file repository that mentions an automatic renewal clause, then extract the renewal date from each. Files range from 2 to 80 pages. The team wants the answer in one structured list, and each entry must be validated before it is accepted.

Which design is best?

- A. Hard-code ten subagents in the pipeline, one per group of 30 files named in the code.
- B. Use one agent to read all 300 files in sequence within a single context window, then answer.
- C. Ask the user to split the repository into folders manually before the run begins.
- D. List the files at runtime, group them into batches that fit a context budget, dispatch a subagent per batch, and merge only the validated results.

---

**10.** An agent calls a shipping-rate tool. The harness executes the tool and then sends the result back to the model so it can continue.

- A. Send the output back as a plain assistant message describing the rate.
- B. Send the output back as a user message with no reference to the earlier call, since the model can infer it.
- C. Send the output back as a tool_result block in the next user turn, with a tool_use_id that matches the call the model made.
- D. Summarize the tool call in assistant text and continue without returning the output.

---

**11.** A customer-service agent calls an MCP tool that creates a return label in a shipping system. The call times out after 30 seconds. The label may or may not have been created on the shipping side. The team wants the agent to handle this correctly rather than silently reporting success.

- A. Return the timeout as a tool result flagged as an error, so the model can check the status, retry safely, or escalate.
- B. Return an empty string as the result, so the conversation can continue without interruption.
- C. Return the word "ok" as the result, since most label calls succeed.
- D. Stop the entire run and return an unhandled exception to the customer.

---

**12.** Select TWO.

A retail returns assistant can call a refund tool. Company policy says refunds above $500 must be approved by a human reviewer. The team has to prevent a refund above $500 from being issued without that approval, even if the model misreads the policy.

- A. The harness intercepts refund calls above $500 and pauses the run until a reviewer approves.
- B. The system prompt tells the model to ask before refunding more than $500.
- C. The tool description states that refunds above $500 require approval.
- D. The refund tool rejects any amount above $500 unless it receives an approval token issued by the reviewer system.
- E. The refund tool writes every refund to the audit log after it has been issued.

---

**13.** An assistant helps a warehouse operator update inventory counts through a MCP tool. The first two calls to the inventory tool fail with a schema error. The operator has asked the assistant to get the count fixed.

- A. Keep retrying the same call until max_tokens is reached.
- B. Escalate with a structured record that contains the failed inputs, the error text, and the attempts made.
- C. Ask the operator to retry the update as many times as they need.
- D. Apologize, end the turn, and leave the count unchanged.

---

**14.** A claims team has a human adjuster who picks up escalated cases. Each escalation record the agent writes is read in a queue. The adjuster must know why the case was escalated and what the agent already tried.

Which escalation record design is the LEAST useful for the adjuster?

- A. A record with a reason code, the customer's request, the steps attempted, and the results of each step.
- B. A record with a reason code and the partial findings collected before escalation.
- C. A record with the customer's request and a list of the steps attempted so far.
- D. The last message the model produced, pasted verbatim, with no reason code or attempted steps.

---

**15.** A document-extraction subagent returns output that fails the output schema. The validation error says one required date field is in the wrong format. The source document contains the date, so the information exists.

- A. Accept the invalid output and let the downstream system handle the format problem.
- B. Retry the subagent without limit until the output validates.
- C. Return the validation error to the subagent for one bounded retry, and write an escalation record if the second output still fails.
- D. Escalate immediately without retrying, since the schema failed once.

---

**16.** An orchestrator is splitting a due-diligence task into subtasks. Each subtask needs a few facts from the parent conversation. The orchestrator is deciding how to brief the subagents.

Which briefing approach is the LEAST appropriate?

- A. Pass the parent's full conversation transcript to every subagent for every subtask, so no context is missed.
- B. Give each subagent a narrow brief with the required output schema.
- C. Pass each subagent only the facts that its subtask needs.
- D. Run subtasks that do not depend on each other in parallel.

---

**17.** A customer-support MCP server exposes two tools: one searches orders by free-text customer name, and the other looks up one order by its order number. Model logs show it often calls the search tool when the customer gave an order number, and the lookup tool when the customer gave only a name. Both tools are used by the same agent.

- A. Merge the two tools into one tool that takes a free-text query.
- B. Rewrite each tool description to state when to use it and what input it requires, and name the parameters to match the input.
- C. Rename the tools to tool_one and tool_two so the model learns their positions.
- D. Add examples of each tool in the system prompt and leave the descriptions unchanged.

---

**18.** A CRM MCP server returns an empty result list when an agent searches for a customer. The search tool authenticates with a credential that expired an hour ago. The agent tells the customer that no account matches their details. The server returns HTTP 200 with an empty list for this case.

Which change is best?

- A. Tell the agent in the system prompt to retry any empty search once more before answering.
- B. Tell the agent to treat empty searches as the customer not existing, and ask the customer to recheck their details.
- C. Ask the customer for a second identifier to make the search more specific.
- D. Change the server so an authentication failure returns an error result, distinct from a valid empty result.

---

**19.** A support agent must call verify_identity before it may call update_address, and the agent must not reach update_address without a successful verification. Both tools are defined for the same request.

- A. Set tool_choice to auto and add a sentence to the system prompt saying verification comes first.
- B. Set tool_choice to any so the model always calls a tool, and trust it to pick verify_identity first.
- C. On the first request, set tool_choice to name verify_identity. On the next request, after the verification result is returned, name update_address.
- D. Remove update_address from the tool list and ask the human agent to make address changes.

---

**20.** Select TWO.

A product team exposes two MCP tools to an order-management agent. The tools are get_invoice_by_number and get_shipment_by_order_id. The agent sometimes passes an invoice number into the shipment tool. The team wants the tool definitions to prevent this.

- A. Give each tool a description that states what it returns and when to use it, and name its required input clearly.
- B. Name the input parameters differently, so the invoice number and the order ID cannot be mistaken for one another.
- C. Rename both tools to generic names such as get_record and fetch_data.
- D. Merge both tools into one tool with a free-text query parameter.
- E. Put the output format only in each description, without stating the input the tool requires.

---

**21.** A retail platform exposes its product catalog through an MCP server. The catalog changes rarely, and the agent needs to read it at the start of a session. The team wants to avoid unnecessary tool calls to fetch it.

- A. Expose the catalog as an MCP resource that the client can read.
- B. Expose the catalog through a tool that writes new catalog entries.
- C. Expose the catalog through a tool that returns the full database on every call.
- D. Paste the catalog into the system prompt of every request.

---

**22.** Select TWO.

A logistics MCP tool returns all shipment records for a customer. A single customer may have 40,000 records, and the tool response is overflowing the model's context window and slowing every later turn. The team needs a design that keeps each response small without losing access to the records.

- A. Return only the fields the agent needs for the request, such as shipment ID, status, and ETA.
- B. Return results in pages with a cursor, so the agent can request the next page when it needs it.
- C. Return the full database export as one file path, and let the model read the whole file.
- D. Return the raw HTML of the tracking page for each shipment.
- E. Return every record, but cut the response at the first 2,000 characters.

---

**23.** An extraction pipeline sends each incoming support email to a Claude model with six classification tools. Each email must produce exactly one classification call. In testing, about 5% of emails receive a plain-text answer and no tool call, which breaks the downstream parser. The team does not need a specific tool for each email, only some tool call.

- A. Set tool_choice to none so the model never answers in plain text.
- B. Set tool_choice to auto and add a sentence to the prompt requiring a tool call.
- C. Set tool_choice to name classify_by_type, the most common category.
- D. Set tool_choice to any, so the model must call one of the six tools.

---

**24.** An assistant has collected a customer's order details through tool calls. The next turn is a summary for the customer, and the application requires that the model make no tool calls during this turn.

- A. Set tool_choice to none for this request.
- B. Set tool_choice to auto and add a sentence to the prompt telling the model not to use tools.
- C. Set tool_choice to any so the model is forced into a clear structured response.
- D. Set tool_choice to name the last tool used, so the model keeps the same pattern.

---

**25.** An agent integration calls a create_ticket tool. The tool inserts a new ticket each time it is called and returns the new ticket ID. Calls sometimes time out after the ticket is created, and the agent's retry logic calls the tool again.

Which design is the LEAST appropriate?

- A. Require a client-supplied idempotency key, so a repeated call with the same key returns the original ticket.
- B. Keep the tool as is, and let the agent retry on timeout, since each retry will usually create a useful ticket.
- C. Return the existing ticket ID when a call matches a ticket that was just created with the same reference.
- D. Document in the tool description that retries may create duplicate tickets, and ask the agent to check first.

---

**26.** A team wants to share an MCP server that gives agents read and write access to their order database. Every developer and every agent session should be able to use it without pasting secrets into files that are committed to the repository.

Which configuration is the LEAST appropriate?

- A. A project-scoped MCP configuration, checked into the repository, that refers to the server without containing secret values.
- B. Each developer's personal configuration, with credentials read from environment variables that each developer sets locally.
- C. A read-only development credential for the shared server, used by default, with write access granted separately.
- D. A shared configuration file that embeds each developer's production write credential, so every session uses the same connection.

---

**27.** An analyst team wants users to choose a reusable SQL-question template and fill in its parameters before the agent runs it. The template is the same for every user and is curated by the data team.

- A. Expose each template as a tool that runs the query.
- B. Expose each template as an MCP prompt that users can select and fill in.
- C. Expose each template as a resource that lists the table schema.
- D. Store each template in the agent's memory file so the model recalls it.

---

**28.** A software team has a standard that every session in its repository must follow: use the team's commit message format, run the unit tests with a specific command before proposing a change, and avoid editing generated files. A new engineer asks where these standards belong.

- A. In the project CLAUDE.md file at the repository root, which applies to every session in the repository.
- B. Pasted into the start of each prompt, so each session gets them when needed.
- C. In a single @-referenced document included in one prompt, which the engineer cites when relevant.
- D. In the team's wiki only, since the engineers will remember the rules.

---

**29.** A developer needs an agent to run a one-time database migration script that the team's usual permissions block. The developer wants the approval to apply only to the current task, not to later sessions or other team members.

- A. Add the script permission to the shared project settings file that the whole team uses.
- B. Add the script permission to the developer's user-level settings file, which applies to every project.
- C. Approve the permission request when it is prompted in this session, which applies only to the current session.
- D. Write the permission into CLAUDE.md so the agent remembers it.

---

**30.** A team wants a /release-notes command that every member can run in the repository. The command should follow the same steps for every member and should be versioned with the code.

- A. Put the steps in a personal user-level command, copied to each developer's machine.
- B. Ask each developer to paste the steps into the chat each time they release.
- C. Put the steps only in the README, and ask the agent to follow the README.
- D. Create a command file in the project's .claude/commands folder and commit it to the repository.

---

**31.** A team wants a code-review subagent that can read and search the repository but must never edit files. The subagent should be selected and used like any other subagent.

- A. Tell the subagent in its prompt not to edit files, and rely on that instruction.
- B. Define the subagent in .claude/agents with its tool access limited to read and search tools.
- C. Add a hook that undoes any file change the subagent makes.
- D. Give the subagent edit access and ask the team to review its output before merge.

---

**32.** A developer asks the agent to find every test file in the repository whose name ends in .test.ts.

Which approach is the weakest way to do this?

- A. Read every source file one at a time to check its file name.
- B. Use a file-name pattern search for **/*.test.ts.
- C. Search file contents for the string "describe(" across the repository.
- D. Use a file-name pattern search for **/*.test.js and assume the TypeScript tests follow the same pattern.

---

**33.** Select TWO.

A developer needs the agent to refactor one module using a file that is relevant only to this one task. The file is not needed for other work in the repository.

- A. Add the file's path to the project CLAUDE.md, so it is loaded in every session.
- B. Add the file to the user-level settings, so it is available in every project.
- C. Reference the file with @ in the prompt for this task.
- D. Put the file's contents into a hook that runs before each tool call.
- E. Ask the agent to Read the file in this session when the refactor needs it.

---

**34.** A team wants a nightly job that runs the agent over the day's pull requests and writes a structured JSON summary to a file. No human is present when the job runs.

- A. Run the agent non-interactively with the print flag and an output format of json in the pipeline step.
- B. Open an interactive terminal session each night and paste the pull request text into it.
- C. Paste the code into a chat window and copy the answer back into the file.
- D. Schedule a person to run the review manually each week.

---

**35.** A team wants every file the agent edits to be formatted automatically after each edit, without relying on the model to remember.

- A. Add an instruction in CLAUDE.md telling the agent to run the formatter after editing.
- B. Trust the model to run the formatter when it finishes each task.
- C. Ask a team member to run the formatter at the end of each working day.
- D. Configure a post-edit hook in the project settings that runs the formatter after file edits.

---

**36.** A developer plans a large refactor that touches about 60 files across three packages. The developer wants to review the approach before any file changes.

- A. Use plan mode first, review the proposed approach, and approve it before edits begin.
- B. Start editing immediately and review the diffs afterward.
- C. Run the full test suite first, then decide on an approach.
- D. Ask several subagents to start editing different packages in parallel.

---

**37.** A team wants to store project knowledge in CLAUDE.md so every session can use it.

Which item is the LEAST appropriate to store there?

- A. The team's architecture conventions and naming rules.
- B. The commands used to run the unit and integration tests.
- C. A production API key for the payments service.
- D. A link to the team's style guide, with a short summary of its main rules.

---

**38.** A developer has a long session that has drifted. They want to keep the decisions made so far, but drop the verbose tool output that is filling the context.

- A. Use /clear to start the session fresh.
- B. Use /compact to summarize the session and keep the decisions.
- C. Open a new terminal and paste the old transcript into it.
- D. Turn off all tools so the context stops growing.

---

**39.** A linter reports 14 issues across three files. Eleven are independent style fixes that do not change any function signature. Three are signature changes, and other files call those functions. The agent should fix the issues efficiently and without breaking the build.

- A. Fix all 14 issues in one edit, ignoring the dependencies between them.
- B. Fix one issue at a time, and run the full test suite after each individual change.
- C. Ask the user to choose the order of each change before the agent starts.
- D. Batch the 11 independent style fixes together, then make the three signature changes in sequence, running the tests between them.

---

**40.** Select TWO.

A team wants to decide where configuration belongs. Some settings must apply to everyone who works in the repository. Other settings are personal preferences that should not be shared.

- A. Put team-wide hooks and permissions in the project settings file that is committed to the repository.
- B. Put personal preferences in a local settings file that is excluded from version control.
- C. Commit a personal API token into the project settings file, so every teammate can use it.
- D. Put team-wide hooks only in one developer's user-level settings file.
- E. Copy one shared user-level settings file into every repository.

---

**41.** A team uses a model in which assistant prefilling is not supported. They need the agent to return a JSON object with fixed fields for each record. The team wants the most dependable structure.

- A. Prefill the assistant turn with an opening brace so the model continues in JSON.
- B. Add a line to the prompt asking the model to reply only with JSON, and parse the reply.
- C. Define a tool with an input schema for the fields, and have the model call it.
- D. Ask the model to end its reply with a stop sequence after the JSON.

---

**42.** A team uses a model that supports assistant prefilling. A colleague argues that prefilling is the most reliable way to get fixed-field JSON, because the model is forced to start mid-structure. The team needs the output to conform to a fixed schema for every record.

- A. Prefill the assistant turn with an opening brace, since the model then cannot write anything else first.
- B. Parse the model's free-text reply with a regular expression that extracts the JSON.
- C. Define a tool with the record schema as its input_schema, force it with tool_choice, and read the tool's input.
- D. Write detailed prompt instructions describing each field and its allowed values.

---

**43.** A team extracts fields from insurance invoices. Many invoices have no policy expiry date. The downstream system must never receive a date that does not appear in the document.

- A. Make policy_expiry a required string, and have the model write "unknown" when the date is absent.
- B. Make policy_expiry a required string, and have the model estimate a date from the invoice issue date.
- C. Make policy_expiry a required string, and tell the model to leave it empty when the date is absent.
- D. Make policy_expiry a nullable string, and describe that it is null when the document has no expiry date.

---

**44.** A pipeline extracts a payment status from supplier documents. The schema lists three values: paid, unpaid, and partially_paid. Some documents use other statuses, such as "on hold", and the model forces them into one of the three values.

- A. Add an "other" value to the enum, and an optional string field that holds the source's own wording when "other" is chosen.
- B. Expand the enum to 40 statuses that the team guesses from common accounting systems.
- C. Keep the three values, and tell the model to choose the closest match in every case.
- D. Replace the enum with a free-text field, and let downstream code parse the wording.

---

**45.** A claims schema has a field called claim_reference_number. Some source forms have no reference number. The downstream system needs the key to always appear in each record, so it can tell "not present" from a missing key.

- A. Make the field required with a string type, and tell the model to write "none" when no number exists.
- B. Make the field optional and allow it to be null, but leave it out of the required list.
- C. Make the field required and nullable, so the key always appears and its value is null when no number exists.
- D. Leave the field out of the schema and add a note to the description saying it may be missing.

---

**46.** Select TWO.

A healthcare intake team extracts a patient's preferred pharmacy from forms. Many forms leave the field blank. The team needs a schema that does not produce a plausible-looking pharmacy name when the form has none.

- A. Make the pharmacy field nullable, so the model returns null when the form has no pharmacy.
- B. Make the pharmacy field a required string, and have the model return an empty string when it is blank.
- C. Add a not_stated value to the enum of pharmacy types, and use it when the form does not state a pharmacy.
- D. Instruct the model to estimate the closest pharmacy from the patient's postcode when the form is blank.
- E. Have a second model check each extracted pharmacy name against the form before it is saved.

---

**47.** An agent has two tools: lookup_customer and extract_fields. The extraction step must always produce a call to extract_fields. In testing, the model sometimes calls lookup_customer first and then ends the turn without calling extract_fields.

- A. Keep tool_choice set to auto, and add a stronger instruction to the system prompt.
- B. Set tool_choice to the named tool extract_fields for the extraction request.
- C. Set tool_choice to any, so the model must call a tool on every turn.
- D. Set tool_choice to none, and perform the extraction in a separate step.

---

**48.** A product-description generator must return at most three bullet points. The downstream system rejects any output with more than three.

- A. Rely on the prompt instruction that says "no more than three bullets".
- B. Add "exactly three bullets" to the tool description, so the model keeps to the count.
- C. Ask the model to count its bullets before it returns the answer.
- D. Validate the output in the harness and truncate or reject any output with more than three bullets.

---

**49.** A billing integration requires every invoice date in the output to be an ISO 8601 date such as 2026-03-14. The model sometimes writes dates such as "14 March" or "03/14/26".

- A. Define the date as a string field with a schema description of the ISO format, and validate each value in the harness before it is accepted.
- B. Add "use the ISO format" to the prompt, and do not validate the output.
- C. Ask the model to output dates in whatever format the source uses, then reformat them manually.
- D. Accept any text value, because the downstream team can parse dates themselves.

---

**50.** An insurer needs to extract structured fields from 20,000 scanned claim documents overnight. No result is needed before the next morning, and each document must be processed independently. Failed items must be retried without reprocessing the successful ones.

- A. Run a synchronous request loop that waits for each response before sending the next document.
- B. Stream each document's response into one long session, so the context accumulates the results.
- C. Submit the documents as a Message Batches job, with a custom_id for each document, and resubmit only the failed requests.
- D. Send all 20,000 documents in a single prompt, and split the answer afterward.

---

**51.** A team needs an extraction agent to return JSON that the downstream system will parse. The team is choosing among four approaches.

Which approach is the LEAST reliable for guaranteeing parseable JSON?

- A. Add "respond only in JSON" to the prompt, with no schema and no validation.
- B. Define a tool with an input schema and read the structured input from the tool call.
- C. Validate the output in the harness and retry once with the validation error if it fails.
- D. Prefill the assistant turn with an opening brace on a model that supports prefilling.

---

**52.** Select TWO.

A team writes a prompt for a model that must classify customer complaints into the company's internal severity levels. The levels depend on a business rule that the model has to apply consistently. The team wants the prompt to produce consistent results.

- A. Repeat the same instruction five times in the prompt, so the model cannot miss it.
- B. Write the key instructions in all capital letters, so they stand out.
- C. Ask the model to be creative when it applies the severity levels.
- D. Include two worked examples of complaints and their correct severity levels, in the target output format.
- E. State the business rule that defines each severity level, and explain why the rule exists.

---

**53.** A support session has run for three hours and is at about 40% of its context capacity. The agent has begun to ignore constraints the user set in the first hour, such as "never change the public API". The team wants to fix the drift.

- A. Compact the session or start a fresh one with a summary of decisions and constraints.
- B. Raise max_tokens so the model has more room to respond.
- C. Switch to a model with a larger context window, since the session is near its limit.
- D. Turn off tools so the context stops growing.

---

**54.** An agent fetches documents from an internal document service. Two failures occur. One document request returned HTTP 504 after a timeout, and the document is known to exist in the store. Another returned HTTP 404 for a document that the team confirms was never uploaded.

Which retry decision is the LEAST appropriate?

- A. Retry both requests, since the agent cannot tell the difference.
- B. Retry neither request, and report both failures to the user.
- C. Do not retry the 504 request, but retry the 404 request after five minutes, since the document may arrive later.
- D. Retry the 504 request with backoff, since the document exists and the failure is transient.

---

**55.** A compliance assistant answers questions against a 60-page policy set. The same policy text is included in every request, and only the user's question changes between requests. Most requests in a day share this prefix.

- A. Paste the policy text into each user message, so each message is self-contained.
- B. Mark the stable policy prefix for prompt caching, and put the varying user question after it.
- C. Put the varying user question at the start of each request, followed by the policy text.
- D. Remove the policy text and rely on the model's general knowledge of policy.

---

**56.** A batch job sends 5,000 extraction requests. The results show two kinds of failure: some requests returned HTTP 429, and others returned HTTP 400 because a tool schema had a syntax error. The team wants to recover from both correctly.

- A. Retry every failed request with the same payload, since both are temporary.
- B. Retry the 400 requests with backoff, and drop the 429 requests from the job.
- C. Retry neither kind, and report the results as they are.
- D. Retry the 429 requests with backoff, and fix the schema before resubmitting the 400 requests.

---

**57.** Select TWO.

A long analysis session is about to be compacted. Some facts must survive the compaction exactly: the project's data-retention rule, and the decision not to modify the production schema.

- A. Store the data-retention rule and the schema decision in CLAUDE.md, so they are loaded into future sessions.
- B. Trust the model to remember the rule, since the compacted summary will be generated from the same session.
- C. Delete the early messages by hand before compacting, so the summary has less to process.
- D. Include a must-keep list of these facts in the instructions given when compacting.
- E. Increase the context window before compacting, so nothing is removed.

---

**58.** A research orchestrator uses subagents to search 25 sources. Each subagent returns its raw search results to the orchestrator, and the orchestrator's context is filling up quickly.

- A. Ask the subagents to return all raw search results, so nothing is lost in summarization.
- B. Ask each subagent to return a structured summary of its validated findings, with the source for each finding.
- C. Pass the full transcript of every subagent to the orchestrator.
- D. Drop the subagents, and have the orchestrator search all 25 sources itself.

---

**59.** Select TWO.

An orchestrator reviews 200 source files for a security audit. Its context has been filling up across the run, and the model's answers about earlier files are getting less reliable. The team needs the orchestrator to keep its context small without losing findings.

- A. Have each subagent return only a structured summary of its validated findings.
- B. Have the orchestrator read every file's full contents before it asks any subagent for a finding.
- C. Keep all intermediate results in one growing prompt, so the orchestrator can see everything.
- D. Have the orchestrator write intermediate results to files, and read back only the parts it needs for the next step.
- E. Raise max_tokens on each subagent request so the findings are never truncated.

---

**60.** A team's style guide is 300 pages long. Only about 5% of agent runs need any part of it, and each run needs a different section. The team wants the agent to reach the relevant section without loading the whole guide into every request.

Which approach best meets this?

- A. Include the whole guide in CLAUDE.md, so every session has it.
- B. Include the whole guide in the system prompt of every request.
- C. Expose the guide as an MCP resource, and let the agent read the section it needs.
- D. Concatenate the full guide into every user message.

---

*End of set.*


## CCAR-F Practice Exam, Set 2

**Time limit:** 120 minutes
**Questions:** 60

### Instructions

- This is a closed-book practice exam. Answer every question.
- Each question has four options (A–D), except "Select TWO" questions, which have five options (A–E) and exactly two correct answers. Partial credit is not given for "Select TWO" questions.
- Some stems ask for the LEAST or WEAKEST choice. Read the stem carefully.
- Submit your answers as a single list, for example: `1-C, 2-A, 3-D, 4-AD, ...`
- Do not look up answers while you take the exam.

---

### Questions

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
