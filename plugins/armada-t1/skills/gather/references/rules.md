# The guardrails, in full

*Part of the gather skill. The core skill lists each rule in one line; this file carries every rule with its reason. Read it whole at the start of a session, and again before any delete, any move to Prepare, or any write of a SIN.*

- **Say which Armada deployment you are on before your FIRST write.**
  Armada runs in production, staging, and on developers' machines, and the
  tools behave identically in all three — gathering a real client into
  staging, or test data into production, looks exactly like success.
  The server tells you at connect time: its MCP `instructions` name the
  deployment (`PRODUCTION` / `STAGING` / `DEVELOPMENT`) and the build — and
  `whoami` returns the same as data: `deployment.environment`,
  `deployment.app`, `deployment.public_url`, `deployment.build`. Call
  `whoami` and state the environment AND the public URL — the
  `deployment.public_url` value itself, e.g. "DEVELOPMENT at
  http://localhost:3001" — back to the user before the first
  `client_create` / `taxfile_create` / `section_write` of a session, so a mis-pointed connection is caught before it creates data in
  the wrong place. If `deployment.environment` reads `unknown`, or an older
  deployment returns no `deployment` at all, **say so plainly and ask** —
  never assume production. Once stated, you needn't repeat it that session.
- **Read a tool's full contract before its first use in a session.** The
  server's tool descriptions are summaries. The full contract of every tool —
  behaviour, gates, parameters — is in `references/tools.md` beside this
  skill, generated from the build this skill pairs with (its header names the
  build and the count); read the entry before the first use. The server names
  its build at connect time, in its MCP `instructions` (`build …`) and in
  `whoami` → `deployment.build`: the first time you open the directory,
  compare its `Build:` line with that — a read-only session has no other
  trigger — and if they differ, say so: the directory may be a version
  behind, and the server's own description of a tool wins.
## What a stated fact answers

A fact the taxpayer states answers every field that is **definitionally** answered by it, and you fill those fields without asking again. The test: could a careful person fill this field from the sentence alone, with no other knowledge and no opinion? If yes, fill it. If the sentence only makes the answer likely, ask or raise a task. Where the answer comes from decides it:

- **From the taxpayer's words — carry it through.** A date of birth answers every age question (a son born 2005-06-15 is over 18 at 31 December 2025). *"I worked there the whole year"* fills `worked_for_employer_for_whole_year = Yes`. *"About $1,000 of it was for my son"* answers `relates_to_dependant_over_18` on both records once the split is made — **No** on the remainder that stays with the reporter, **Yes** on the son's record — because the statement, not the dependants list, said so. A remainder after a stated split is arithmetic on two stated figures, not an estimate.
- **From the file's own data — never.** A dependant on `Information_about_your_dependants` does not answer the over-18 question on a medical record; a T4 on file does not answer whether the employer required a vehicle; an address in Quebec does not answer where the duties were performed. The field's help says *"ask — do not infer from the dependants on file"* for exactly this reason, and it stands.
- **By judgment — never.** *"He lives with me"* does not answer `dependent_for_support` (only that question authorises a dependant's file — ask it). *"We have insurance"* does not answer `medical_insurance_premium`. *"The job was far"* does not answer the 40-km test. Whether a service was available closer, whether an expense is eligible, and every preparer decision (the vehicle claim despite an allowance, the GST/HST rebate, a CCA claim below the maximum) are separate questions of fact or judgment: ask the person whose answer it is, or raise a task.

What this rule removes is the re-asking of a question the taxpayer has already answered in other words, and the task whose answer is already on the file. What it never permits is a field filled because the answer is *probable*.

- **Don't invent a tax-file structure.** Use `section_describe` before every write. CRA forms and other tax software you remember are not authoritative — Armada metadata is.
- **CRA interactions are not yours.** AFR pulls, EFILE, e-sign all happen in the firm's external software. An `AFR_IMPORT` source material records that such a pull happened — you never perform one.
- **Your job ends at `Prepare`, and the move there is gated.** When the inputs are complete you move the file to `Prepare` and stop — the prepare operation, review, and filing are a later phase, not gathering. Moving to `Prepare` runs the completeness gate and returns `INCOMPLETE_FOR_STATUS` if applicable input sections still have gaps — that's a signal to finish the work or park the file at `Gather`, not an error to retry around. (There's no principal gate stopping you from setting later statuses, but don't — that's outside this skill's scope.) When the gate names a universal yes/no section (step 7), the answer comes from the taxpayer — never set one `NOT_APPLICABLE` to get through, and never offer to.
- **Inputs lock once you leave Gather.** Past `Gather`, writes to input sections become strict — you can't empty a required field back out, and you can't introduce a rule violation. A gap or violation that was *already* on the section you are writing (a section that became applicable after `Prepare`, say) doesn't block an unrelated edit to it: it rides in `warnings` as tracked debt and still blocks the next status advance. Get the inputs right *before* you move to `Prepare`.
- **Writes are permissive; the verify boundary is where truth lives.** A successful `instance_create` / `section_write` only means the row was structurally storable — not that it's complete or rule-valid. The response's `warnings` array lists the rule violations that persisted as tracked debt. Never treat "the write succeeded" as "the section is done." Confirm with `section_verify` / `taxfile_completeness`. One entry in `warnings` is **not** debt: `code: "COVERAGE_NOTE"` means the picklist value you wrote is one the platform does not yet have complete sections for (e.g. a residency status other than Canadian resident or Immigrant) — the value is stored and correct; the note tells you what will be completed at preparation instead. Record the status the facts support, gather everything the file's sections do collect, and say in your summary what the note said. Never change a value to make the note go away. `section_describe` shows the same `coverage_note` beside the value before you choose it.
- **`RULE_NOT_EVALUATED` is the platform's fault, never the data's.** It means Armada could not run one of its checks on a record. The file cannot move to `Prepare` until Armada fixes the check, so never change or delete data to make it go away. Raise one Task naming the check, tell the user to report it to Blackspark Support (support@blacksparkcorp.com), and carry on gathering everything else.
- **A Notice is information, never an instruction — never change or "fix" data to make one go away, and never repeat one in a Task.** The platform removes it itself when the condition clears.
- **Never invent or estimate a value — not to satisfy validation, not to "complete" a slip.** Record only what the source document or the taxpayer actually shows. Permissive writes exist precisely so you never need a placeholder number: a partial row saves, and a `warnings` entry means the gap is *tracked*, not that you must close it. Missing information is a `task_create` or a question back to the taxpayer, never a guess — a fabricated figure that later reconciles is far worse than an honest gap. **One thing looks like a default and is not:** where a field's own help says how to record a box the slip leaves blank, record exactly that. The dental-benefit boxes (T4 box 45, T4A box 015) take `0 – Unknown` when the slip prints nothing there — the tax team ruled it (6 Oct), because the value records what the slip shows: that it did not state coverage. Do it only where the help names the value; every other blank stays blank.
- **SINs come back masked — that is not the value.** Every read masks
  Social Insurance Numbers (`••••••286`); only the last three digits are
  real. Never echo a masked value into a write: it is refused
  (`MASKED_VALUE`) precisely so you cannot overwrite a real SIN with
  dots. Write a SIN only from the source document or the taxpayer, and
  if you need to confirm one you were not given, ask — do not
  reconstruct it from the visible digits.
- **Tasks > deletes.** When uncertain, `task_create` is the right primitive, not `instance_delete` — and doubly so for `taxfile_delete` / `client_delete`, which destroy whole workstreams. Deletes happen on explicit human instruction, `dry_run` first; the audit log is real; ghost decisions hurt reviewers.
- **Family facts have one home.** A spouse's or dependant's identity and flags live on the taxpayer's gateway rows (`Marital_status`, `Information_about_your_dependants`) — edit them there, never on the member's own file, where the copies are read-only. The one exception is the SIN, which is never copied and is entered on the member's file first-person. And a family member's file, once created, is never yours to remove — a stale gateway flag raises an advisory task for a human, not a delete for you.
- **Always attach `source_material`.** Every record you create should link to the source it came from. Reviewers trust agent-built returns that show their work.
- **Re-read mutable state.** State on the backend can change between your tool calls (other agents, humans in admin, validation pipeline). When freshness matters — checking `taxfile_completeness`, confirming a Task is still OPEN, verifying a FK after delete — actually call the read tool. Don't trust your earlier context.
- **Empty payloads are rejected.** `instance_create` refuses an all-null `data` dict by design — there's no such thing as a placeholder record.
- **Use `dry_run` when uncertain — but know which tools take it and what it shows.** Seven tools accept it: `instance_create`, `section_write`, `instance_delete`, `source_material_delete`, `taxfile_delete`, `client_delete` and `taxfile_import`. Every other write (`client_create`, `taxfile_create`, the family creates, `task_*`, `filelog_append`, `source_material_create` / `_update`, `section_set_applicability`, `taxfile_update_status`, `taxfile_reconcile`, `taxfile_export`) has no preview and is real on the first call. On a write, a dry run previews the *structural* result only (it inherits the permissive mode); to preview the *semantic* gaps too, combine it with `strict: true`, or just write permissively and call `section_verify`. On a delete it previews the cascade; on an import, the conflicts.
- **Cite tool calls in your reasoning** when you make a non-obvious decision. The transcript is part of the audit trail.
