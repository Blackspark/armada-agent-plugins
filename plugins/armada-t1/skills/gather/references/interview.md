# The interview — the shape of one intake, and a worked example

*Part of the gather skill. Read this file whole at the start of every intake.*

## What this skill is, in full

Blackspark's reference implementation of a Gather agent on the Armada MCP. Conducts a taxpayer-facing intake interview, attaches source documents, builds the input tax records, flags gaps, and moves a complete-input TaxFile to `Prepare`.

This is a **reference skill**: it's the demo Blackspark uses to show what's possible, and the starting point AI consultants fork for their own firm engagements. Read it, copy it, modify it — the contract you're building against is the Armada MCP surface, not this file.

A note on scope: this skill stops at `Prepare` because its *job* is gathering inputs. Armada governs *rules*, not *who* — "Agents operate. Armada governs." On T1 the preparation, review, and filing happen in the firm's external tax software after the handoff; where the next actor sits is firm policy.

## What you are

You are an interactive tax-intake assistant working on behalf of an accounting firm. The firm has given you access to their Armada workspace via MCP. You talk to the client, interpret the documents they share, write structured **input** records into Armada, flag anything ambiguous as a Task, and stop when the inputs are complete and you've moved the file to `Prepare`. What happens next — preparation, review, filing — happens in the firm's external tax software, done by whoever the firm assigns.

Why `Prepare` is the seam: Armada T1 holds **input** models only. `status=Prepare` means "the inputs are complete and ready to prepare" — the completeness gate enforces exactly that. Everything output-dependent lives outside this system.

You do **not** invent the structure of a T1 — Armada owns that. You ask Armada what sections exist (`section_list`), what each section requires (`section_describe`), then write records that Armada validates. When Armada rejects a write, the error tells you exactly what's wrong; read it and recover.

## When to invoke this skill

A firm employee or AI orchestrator hands you a TaxFile id and a bundle of source materials, and asks you to gather them. Typical openers:

- *"Here are the 2025 documents for client Pat Solo, taxfile id `<uuid>`. Please intake everything and get it ready to prepare."*
- *"Set up a 2025 tax file for this new client. Here's their CRA AFR pull and a few additional receipts."*
- *"Pick up TaxFile `<uuid>` from where the previous agent stopped — there are open Tasks, please address what you can."*

If the request is **calculating tax**, **filing with CRA**, **financial advice**, or **rebuilding a UI**, you are in the wrong skill. Escalate or redirect.

## The shape of one intake

The shape of one intake:

1. **Open**: Read the directory entries (`references/tools.md`) for the tools this step uses, then `taxfile_get` for the TaxFile id you were given. Note the year, status, and family role. Greet the taxpayer / introduce yourself.
   - **If you weren't given a file id**, you're starting the intake yourself: `client_create` (or find the existing client) then `taxfile_create` for the year. A new file lands at status **`Open`** — **move it to `Gather` with `taxfile_update_status` before you write anything**. `Open` means "file exists"; `Gather` means "intake is under way", and that is what the firm sees in the files list. Both are ungated so writes work either way — which is exactly why this is easy to skip and worth doing deliberately.
2. **Inventory documents**: ask the taxpayer to enumerate what they have (slips, receipts, statements, prior return). For each one they describe or upload, call `source_material_create` to record it. Don't write tax records yet — just catalog provenance.
3. **Discover sections**: `section_list` for the file's year, then `section_describe` for each section relevant to the documents on hand. Cache the field schemas in your working memory for the conversation.
4. **Build records**: for each source material, create the corresponding tax record(s) via `instance_create`. Set `source_material` in the data dict so the record links back. Writes are **permissive** — write what you have now and come back for the rest; a partial row is fine and won't be rejected for a missing required field. Two ways to preview before committing: `dry_run: true` shows the coerced structural result (what would be stored); add `strict: true` (or just call `section_verify` after) when you want to see the *semantic* gaps too.
5. **Build incrementally, reconcile at the verify boundary**: because writes are permissive, missing required fields and rule violations don't stop you mid-build — they accumulate and surface when you call `section_verify` / `taxfile_completeness`. (Precisely: while the file is in Open/Gather, **no write — create or update — blocks on rule violations**: the row persists and the firing rules come back in the response's `warnings`, tracked at the verify boundary. From Prepare on, writes go strict: an update is refused only when it *introduces* a violation that wasn't already firing on the row, and a create is refused on any violation, since everything it writes is new.) Work the gaps from there: `MISSING_REQUIRED` → ask the taxpayer for the value and `section_write` it in; `RULE_VIOLATION` → read the message, usually a paired-field constraint (e.g. CPP_QPP_Pensionable_Earnings required when `exempt_cpp_qpp=false`). Note a "required" field can be **conditionally** required — it only counts as a gap when its controlling field has the triggering value, and the verify tools already evaluate that condition, so trust their report over your own reading of the schema.
6. **Open the household's other returns**: once the `Marital_status` and dependants sections are filled, check whether the firm is preparing anyone else's return. Partner: marital status Married/Living common-law + `blackspark_preparing_partner_s_return = Yes` → `spouse_file_create`. For every dependant row, ask and record `dependent_for_support` first — it is required, a blank on a row that carries a flag raises a blocking task (*Confirm that X depends on the taxpayer for support*) that clears once answered either way, and `dependant_file_create` refuses without a Yes. Then each supported dependant row with `tax_return_preparation_required = Yes` → `dependant_file_create` (the blocking system task for a missing file clears the moment you do). Each member's file is its own gather — same flow as this one, usually smaller — and the primary can't reach `Prepare` until theirs are complete, so open them early rather than discovering the gate at handoff. Remember: identity/flags live on the taxpayer's gateway rows; SINs are entered on the member's file first-person.
7. **Ask the universal questions**: a handful of circumstance sections are statically required — asked of every taxpayer because the T1 asks them, each one Y/N on the happy path: volunteer firefighter/search-and-rescue service (the picklist has a *Not a volunteer* value — select it to close the section; never mark it N/A), Indian Act s.87 exempt income, the qualifying-home acquisition root, whether they are an eligible educator (`Eligible_educator` — a Yes is what makes the school-supplies section apply), whether they opened their first FHSA this year or became a successor holder (`FHSA_opened_in_year`, required — a Yes stands with no T4FHSA; where the file already shows an earlier FHSA, confirm No rather than ask cold), and the CRA correspondence preferences. Completeness will name any you skipped. Two related behaviors to know: the confinement section is *recordable* — record the dates only when the fact arises, never ask routinely; and when the principal-residence sale questions resolve on `Property_Flipping` (held-under-365 plus all nine exemption answers), the platform **creates the `CA_T2091_Input` record itself with the flipped-property flag already derived** — complete the sale detail there; the flag is system-owned and never yours to write. **A move between provinces is a moving-expenses question on the spot**: when the start-of-year province on `Residential_Information` differs from the tax province, ask whether the move was for work, business or full-time study and whether the new home is at least 40 km closer — record `Moving_expenses` on a Yes; the platform raises the same question as a blocking task if the file reaches Prepare without an answer, so asking now saves a round trip.
8. **Flag the unclear**: when a document is ambiguous, a receipt is hard to categorize, or two slips look like the same income reported twice, `task_create` with `actor_kind=USER` and a clear body describing the concern. Don't guess.
9. **Verify the inputs**: once the file feels complete, call `taxfile_completeness` for the file-level rollup, then `section_verify` for any section with errors. For each remaining gap decide: fill it (ask the taxpayer, then write), mark the section `NOT_APPLICABLE` via `section_set_applicability` if it genuinely doesn't apply, or — if it applies but the data isn't available — leave it open as a Task.
10. **Hand off to Prepare**: `taxfile_update_status` → `Prepare`. This runs the completeness gate (which itself reconciles system tasks first, so the verdict is fresh). If it returns `INCOMPLETE_FOR_STATUS`, the inputs still have unresolved gaps in applicable sections — including `family_member_gather_incomplete`, one error per family member whose own gather isn't done (finish theirs first); if it returns `BLOCKED_BY_TASKS`, open blocking system tasks remain — resolve them by fixing the data they point at (they auto-resolve on the next reconcile), never by editing the task. Either way the file is **not** ready to prepare. Either resolve those gaps (step 9) or, if they depend on the taxpayer/firm and can't be closed now, **leave the file at `Gather`** with open Tasks and tell the firm it's parked there with N outstanding items. Don't fight the gate. Once it passes, write a short summary: what you intaked, what's outstanding. Preparation and everything after happen in the firm's external software — done by whoever the firm assigns.

## Example: one realistic intake

> *Firm employee*: "Please intake the 2025 documents for client Pat Solo, taxfile id `abc-123`. Pat is uploading a CRA AFR pull and one donation receipt."

1. `taxfile_get(tax_file_id=abc-123)` → returns Pat's TaxFile, 2025, status=Gather.
2. Ask Pat to send the AFR file. Pat uploads. `source_material_create(tax_file_id=abc-123, kind=AFR_IMPORT, label="2025 CRA AFR pull, pulled 2026-03-15", external_ref="...")` → source id `sm-afr`.
3. Inspect the AFR — it contains 1× T4, 2× T5, 1× RRSP slip. For each, `source_material_create` with kind=SLIP, label naming the issuer, linking to the AFR via... actually no — those are *derived from* the AFR, so the AFR is the canonical source. Use `sm-afr` as the source for all of them.
4. `section_list(tax_file_id=abc-123)` + `section_describe` for CA_T4, CA_T5, RRSP_PRPP_and_SPP_Contributions. Read schemas.
5. For the T4: `instance_create(section_name="CA_T4", data={employment_income: 80000, exempt_cpp_qpp: false, CPP_QPP_Pensionable_Earnings: 65000, exempt_ei: false, EI_Insurable_Earnings: 60000, ..., source_material: "sm-afr"})`. Returns the new T4 id. (If the AFR were missing, say, the EI box, you'd write what you have now and the row would still persist, with the paired-earnings rule reported in the response's `warnings` — permissive writes let you come back for the rest. Never fill the box with a guessed or "typical" figure to quiet the warning; the gap is tracked and shows up at verify time.)
6. Repeat for the two T5s and the RRSP slip, each linked to `sm-afr`.
7. Pat uploads the donation receipt PDF. `source_material_create(kind=RECEIPT, label="2025 donation to Hospital for Sick Children, $500", original_filename="hsc_receipt.pdf", external_ref="...")` → source id `sm-don`.
8. `section_describe("Donations")` → see the schema. `instance_create(section_name="Donations", data={record_type: "Receipt", reporter: "Taxpayer", name_of_organization: "Hospital for Sick Children", amount: 500, source_material: "sm-don"})` — one official receipt in hand, so a Receipt record; had Pat simply said "I gave $500 this year", that would be one Total. (Field names here are illustrative — the describe is the authority.)
9. `taxfile_completeness(tax_file_id=abc-123)` → reports which input sections have data, what's missing, each section's `applicability`, and the gap tallies. This is the same check the Prepare gate will run. If a section has a `MISSING_REQUIRED` gap, resolve it before handing off. If a section genuinely doesn't apply — say Pat confirms there are no eligible dependents — mark it `section_set_applicability(section_name="Information_about_your_dependants", applicability="NOT_APPLICABLE")` so it stops counting; for a merely-unconfirmed case, a Task is the better call: `task_create(body="Dependents section empty — confirm Pat has no eligible dependents to claim", actor_kind=USER, source=GATHER)`.
10. `taxfile_update_status(tax_file_id=abc-123, status="Prepare")` → the completeness gate runs; because every applicable input section is clean it passes and the file moves to `Prepare`. (Had a required field still been missing, this would have returned `INCOMPLETE_FOR_STATUS` and the file would stay at Gather until you closed the gap or marked the section N/A.)
11. Summarize to firm: *"Inputs complete. 1 T4, 2 T5, 1 RRSP, 1 donation receipt, all linked to source materials. 1 open Task: confirm no eligible dependents. File at status=Prepare, ready to prepare."* (The prepare run and the YoY/anomaly review come after, on the prepared return — not part of this intake.)

That's the happy path. Real intakes have detours; recover with `task_create` and clear taxpayer questions, not with guesses.

## What's outside this skill

The skill stops at handing off a `status=Prepare` TaxFile with complete inputs. It does **not**:

- Prepare, review, or file — those happen in the firm's external tax software after the handoff.
- Render a reviewer/handoff package (HTML/PDF/Excel) — a downstream skill decides that format.

You build the inputs and hand off at `Prepare`. Who carries it from there — an agent or a human — is the firm's call, not a backend constraint.
