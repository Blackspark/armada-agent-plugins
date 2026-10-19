# Armada t1 — MCP tool directory

Build: 1.11.0-590-a010ef9
Tools: 41

The server's tool descriptions are summaries. This directory is the full contract of every tool — behaviour, gates and parameters — generated from the build named above. Read a tool's entry before its first use in a session.

## client_create — Create client

*additive*

Create a new client in the caller's firm. Required: first_name, last_name. Optional: sin (Luhn-validated), date_of_birth (YYYY-MM-DD), email, phone, mobile_phone, mailing address fields (mailing_province is a 2-letter code — see province_list; mailing_country an ISO-3 code — see country_list, default CAN). Validation mirrors the Edit Details surface — SIN Luhn check, phone/postal formats, province picklist. Returns the new client row (same shape as client_list rows, plus the mailing/contact detail) — follow with taxfile_create to open their file.

## Parameters

- **`first_name`** (string; required)
- **`last_name`** (string; required)
- **`sin`** (string | null; optional)
  A 9-digit Social Insurance Number. An invalid SIN is rejected — omit it if unsure.
- **`date_of_birth`** (string | null; optional)
  ISO date, YYYY-MM-DD.
- **`email`** (string | null; optional)
- **`phone`** (string | null; optional)
- **`mobile_phone`** (string | null; optional)
- **`mailing_street`** (string | null; optional)
- **`mailing_city`** (string | null; optional)
- **`mailing_province`** (string | null; optional)
  2-letter province code — see province_list.
- **`mailing_postal_code`** (string | null; optional)
- **`mailing_country`** (string | null; optional)
  ISO-3 country code — see country_list; defaults to CAN.

## client_delete — Delete client

*destructive*

PERMANENTLY delete a client record. Refuses while the client has any tax files — deleting a client never deletes their files; the files must be explicitly deleted first (taxfile_delete), each on its own human instruction. No undo. Only on explicit human instruction; when uncertain, task_create is the right primitive. Returns {id, label, deleted} (+ dry_run: true in preview mode).

## Parameters

- **`client_id`** (string; required) — UUID of the Client to delete.
- **`dry_run`** (boolean | null; optional) — true previews without executing.

## client_list — List clients

*read-only*

List clients in the caller's firm. Optionally filter by a case-insensitive name substring (matches first OR last name). Use this when an agent has a client name but needs the UUID for downstream tools like taxfile_create or taxfile_list. Returns {clients: [...], total, returned, next_offset, filter}; each row carries id, first_name, last_name, email, tax_file_count and current_tax_year (the newest year with a file). When next_offset is not null there are more clients: call again with offset=next_offset. Firm scoping is automatic.

## Parameters

- **`name_contains`** (string | null; optional) — Case-insensitive substring on first or last name.
  Omit or null to return every client in the caller's firm.
- **`limit`** (integer; optional; default `50`) — Max rows; capped at 200.
- **`offset`** (integer; optional; default `0`) — Rows to skip — page with next_offset.

## client_update — Update client

*destructive*

Edit a client record (identity, contact, mailing address). Every client field is file-homed: while the person's current home (the newest-year file, non-Closed) exists, every fact here is edited on the FILE and this record follows automatically — edits here are refused with a pointer at that file. All fields open up for direct editing once every file is Closed. A dependant-projected client refuses name/DOB with a pointer at the taxpayer's dependants section instead. Returns the client's id and names plus `changed` — the fields that moved.

## Parameters

- **`client_id`** (string; required) — UUID of the client (client_list).
- **`changes`** (object; required) — Fields to change; only what you send changes.
  first_name, last_name, sin, date_of_birth (YYYY-MM-DD), email, phone, mobile_phone, mailing_street, mailing_city, mailing_province, mailing_postal_code, mailing_country.

## country_list — List countries

*read-only*

List ISO 3-letter country codes — the picklist behind TaxFile.country_code, and the code every country lookup field (T5/T3/T4 foreign income country, alimony payer country) accepts on a write. The optional name_contains substring filter narrows the ~250-entry list when the agent has a partial name (e.g. "kingdom" → United Kingdom). Returns {countries: [{code, name}], total, filter}.

## Parameters

- **`name_contains`** (string | null; optional) — Case-insensitive substring on the country name.

## dependant_file_create — Create dependant's tax file

*additive, idempotent*

Create a dependant's own TaxFile (or return the existing one — idempotent). Pass the Dependant row's instance id from the taxpayer's Information_about_your_dependants section. Allowed when the row asserts something to hold: tax_return_preparation_required = Yes (a full T1), or any collection flag — child care, tuition transfer, DTC/impairment, medical expenses (a collection-only file, scoped to exactly the flagged sections plus identity) — AND dependent_for_support = Yes on the row (a file is opened only for a person the taxpayer supports; blank means not yet asked, and the tool says so). The file is seeded once from the row (identity, flags) and the primary's address/residency; afterwards the row stays the one home for those facts — edit them there, the file's copies are read-only. The SIN is never copied — enter it on the new file first-person. Returns the file's id, client_id, tax_year, status, family_role, family_id and `created`.

## Parameters

- **`dependant_id`** (string; required) — UUID of the Dependant row on the taxpayer's file.
  An instance of the Information_about_your_dependants section — from section_read / instance_list on the taxpayer's file.

## filelog_append — Append to the file log

*additive*

Log a DECISION, not an action. Write an entry only when someone reading the fields alone, later, could not answer WHY — why a stated figure is not there, why something the taxpayer provided is not on the file, why a person or an amount was left out.

Write an entry when: a stated figure was split or reclassified, so the figure as stated exists nowhere in the fields (6,000 → 5,124 + 876 private health plan premium); something offered was declined or excluded and so left no record (the 32 km one-way trip; the adult who is not a dependant); a question was asked and its answer leaves no trace in the fields (each spouse's payer-scope answer; 'stayed with her sister' behind a blank accommodation amount); an earlier entry is wrong — a new entry that supersedes it. Do NOT write one when: the fields already say it (never restate a value that was written, never log that a record was created, updated or deleted); it is routine intake (a record entered from a document is its own record, and the source material is its provenance); work is owed or something is awaited (that is a Task); it is something the platform can see in the data (a Notice says it — never repeat one); it is narration (what was done this session, what was discussed, a summary, a plan, a guess, an opinion about the return). One decision, one entry: a split is a single entry carrying every part in `data`, anchored to the section or record it concerns, one or two sentences. An entry NEVER carries a SIN (refused). A log entry is the record of a decision; if work is owed, that is a Task; what the platform notices it says itself, in a Notice — you never write one.

Appends one entry to the tax file's log — the file's chain of custody, read by the preparer and the reviewer, kept forever. Append-only: there is no edit or delete; to correct an entry, append a new one with `supersedes` set to its id. Returns the entry.

## Parameters

- **`tax_file_id`** (string; required)
  UUID of the TaxFile.
- **`kind`** (string; required; one of `STATEMENT`, `DECISION`)
  STATEMENT = what the taxpayer or a document said; DECISION = what was done with it (split, declined, excluded, confirmed). An entry that is neither is not for the log.
- **`body`** (string; required)
  The sentence a later reader needs — one or two sentences.
- **`data`** (object; optional) — Figures so amounts add up.
  Optional structured figures so amounts add back up, e.g. {"stated": 6000, "allocated": [{"record": "<id>", "amount": 876}]}.
- **`section_name`** (string; optional)
  Optional: the metadata section the decision concerns.
- **`instance_object_name`** (string; optional) — Record's object name, with instance_id.
  Optional, with instance_id: the record's object name (e.g. 'Medical_trip').
- **`instance_id`** (string; optional)
  Optional, with instance_object_name: the record's UUID — must be a row on this file.
- **`supersedes`** (string; optional) — Id of the entry this one corrects.
  Optional: the id of an earlier entry on this file that this one corrects. Both remain; the reader sees the chain.

## filelog_list — Read the file log

*read-only*

Reads the tax file's log, newest first: every STATEMENT and DECISION recorded on the file by agents, people and the platform (platform entries carry `platform_event`). A superseded entry is returned with `superseded_by`, the id of the entry that corrected it. An entry anchored to a record carries `anchor_resolves`: false means the record was later deleted — the entry stands, do not search for the record and do not re-log it. Optional filters: section_name, instance_id. Read it before deciding something a previous session may already have decided; never repeat an entry that is already there.

## Parameters

- **`tax_file_id`** (string; required)
  UUID of the TaxFile.
- **`section_name`** (string; optional) — Filter: this section.
  Optional: only entries anchored to this section.
- **`instance_id`** (string; optional) — Filter: this record.
  Optional: only entries anchored to this record.

## instance_create — Create section instance

*additive*

Create a new instance for a multi-instance section, with initial values.

Refuses empty payloads and runs field-bounds, value-type and restricted-picklist domain checks — those are structural and always enforced; an empty or unstorable row is never created (INVALID_VALUE: a phrase where a number or date belongs is refused, never silently blanked; INVALID_PICKLIST_VALUE lists the allowed values; `yes`/`true` on a Yes/No field canonicalise to `Yes`; INVALID_REFERENCE: a lookup value that names no row — a code the target table does not hold, a name, an id with no record — is refused the same way). Field keys follow the same contract as section_write: the field's external_id (from section_describe) or its Django field name — an unknown key raises UNKNOWN_FIELD rather than silently creating a row with less than you sent. Permissive by default (§23), exactly like section_write: required-field gaps are NOT enforced at create time, and validation rules do NOT block a create during intake — a partial row persists and any firing rules come back in the response's `warnings` as tracked debt, enforced at the verify boundary (section_verify, taxfile_completeness, the Prepare gate). Pass strict=true for full inline validation (required fields + rules — on a create every firing rule blocks). `dry_run=True` runs the same pipeline but skips the persist; the response carries id=null + dry_run=true.

NEVER invent or estimate values to satisfy validation or fill a gap: record only what the source document or the taxpayer actually shows. Because writes are permissive, a partial row always saves — a `warnings` entry means the gap is tracked, not that you must close it now. Missing information is a task_create or a question back to the taxpayer, never a guess.

`idempotency_key` lets agents safely retry after a transport failure: the first successful call records its result keyed by (organization, key, scope=tax_file+section); subsequent calls with the same key replay that result with `idempotent_replay: true`. Ignored when dry_run=true.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`section_name`** (string; required) — Multi-instance section name.
  Metadata section definition name for a multi-instance section (e.g., 'CA_T4', 'CA_Donation').
- **`data`** (object; required) — Initial values by field name.
  Initial field values for the new instance, keyed by Django field name (or the field's external_id from section_describe). Must contain at least one non-empty value — empty rows are rejected because the calculator cannot consume them.
- **`dry_run`** (boolean; optional) — Validate only; persist nothing.
  Default false. When true, run the full validation pipeline (empty-payload check, field bounds, object-level rules) and return what would be created without persisting. The agent gets id=null on the response; validation failures still surface as VALIDATION_FAILED.
- **`idempotency_key`** (string | null; optional) — Retry key; ignored with dry_run.
  Opaque client-supplied key for safe retries. The first successful call with this key in scope (tax_file + section) is recorded; subsequent calls with the same key replay the original result with `idempotent_replay: true` instead of double-creating. Failures are not cached — a real retry happens. Ignored when dry_run=true.
- **`strict`** (boolean; optional) — Enforce rules inline.
  Default false. When false, create the row as soon as it's structurally valid; required-field gaps and validation rules are not enforced so the row can be completed across later calls. When true, enforce the full CRA-parity validation inline. The empty-payload and field-bounds guards always run. Skipped checks surface at the verify boundary (section_verify, taxfile_completeness, status transition to Prepare+).

## instance_delete — Delete section instance

*destructive*

Delete a specific instance of a multi-instance section. The row must be reachable through the TaxFile (NOT_FOUND otherwise). Open user tasks pinned to the row are detached, not closed — the response's count tells you to go and close them with a reason. A dependant row whose person has their own tax file is refused with CONFLICT, in a dry run too: the row is that file's only source of identity. The person's file is deleted first — a human decision, never yours — and then the row.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`section_name`** (string; required) — Section name.
- **`instance_id`** (string; required) — Instance UUID.
- **`dry_run`** (boolean; optional) — Confirm only; delete nothing.
  Default false. When true, confirm the instance exists and is reachable through the TaxFile FK but skip the actual delete; the response is `{would_delete: {id, object_name}, dry_run: true}`.

## naics_search — Search NAICS codes

*read-only*

Search NAICS industry classification codes for T2125 business income. `q` matches the code as a prefix OR the English/French description as a case-insensitive substring — agents typically have either a partial code or a business description in either language. Each result row carries `id` (the row's UUID, what FK fields like T2125_Input.industry_code need), `code` (the NAICS code), and `description` + `description_fr`. Returns at most `limit` rows (capped at 100). NAICS data is firm-agnostic.

## Parameters

- **`q`** (string; required) — Code prefix, or a substring of the EN/FR description.
  Matches as a code prefix OR a case-insensitive substring against the English or French description.
- **`limit`** (integer; optional; default `25`) — Max rows; capped at 100.

## notice_list — List notices

*read-only*

A Notice is the platform's own observation and is INFORMATION, not an instruction: NEVER change or "fix" data to make a Notice go away, and never repeat one in a Task — the platform removes it itself when the condition no longer holds. What you yourself want on record is a Task (work owed), never a Notice.

Lists the Notices on a TaxFile, newest first — each with its type (INFO|WARNING), body (subject line, blank line, detail), and anchors (section_name, instance_object_name + instance_id). Optional filters: section_name, notice_type. Read them when section_read or taxfile_completeness reports a warnings count, so you know what the platform noticed before you go on; tell the preparer what they say if it bears on their decision. Notices refresh at taxfile_reconcile (and at the move to Prepare), not on every write.

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile.
- **`section_name`** (string; optional) — Only Notices anchored to this section.
  Metadata section name (e.g. 'Medical_travel').
- **`notice_type`** (string; optional; one of `INFO`, `WARNING`) — Only Notices of this type.

## province_list — List provinces

*read-only*

List Canadian province codes (the picklist behind TaxFile.tax_province / current_province_of_residence / mailing_province). Use before writing a province field so the value matches the schema. Returns {provinces: [{code, name}], total}.

## Parameters

None.

## section_describe — Describe section

*read-only*

Introspect a section's schema: every writable field with type, constraints, picklist values, help text, plus the active validation rules. Year-aware via the supplied tax_file_id. Use this BEFORE section_write / instance_create so the agent knows what fields the section accepts, which are required, and what picklist values are valid — no need to attempt a write and read the error. A picklist value may carry a `coverage_note`: the platform does not yet have complete sections for that value; choosing it is allowed, and the write echoes the note as a COVERAGE_NOTE warning.

`parked_fields` lists fields set aside from collection (each with the reason): do not ask for or populate them — they are parked, not deleted, and any historical value still shows in section_read.

Two shape rules keep the answer small. A key with no value is omitted: a field with no `picklist`, no `help`, no `max_length` or no `form_line` simply lacks the key (`required` and `sequence` are always present). A long picklist a reference tool serves comes BY REFERENCE: `picklist: {restricted, count, reference_tool}` with no `values` — call the named tool (`country_list`, `us_state_list`, `province_list`) for the codes; the write enforces the same domain the tool lists. Every other picklist is inline.

A conditional field carries `condition: "c3"`, naming an entry in the answer's `conditions` table — each distinct predicate once, as readable text in field names (`{t2200_received} in ("Yes") and ...`). When it holds, the field applies: ask it, and it is required where also flagged; when it does not, leave the field alone. A field with no `condition` always applies.

The answer's size picks its depth (`detail`). Every field carries `group`, the page-layout section it sits on, and `groups` lists them with counts. A section that fits one answer comes whole (`detail: "full"`). A wide one (the T777, T2125 and T776 forms; the T4, T4A, T3 and RL-15 slips) comes as an OVERVIEW — its table of contents: `fields` is empty, each group lists its field names, a field on no group is under `ungrouped`, and the rules, conditions and parked fields are there — and says so (`detail: "overview"` plus a `hint`). Then describe the group you are about to work on (`group=<label>`) or the fields you need (`fields=[...]`) and write from THOSE rows, which carry the types, picklists, help and conditions; `scope="full"` returns everything at once for a client that can take it.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
  Pins the tax year (and therefore the schema version) of the section being described.
- **`section_name`** (string; required) — Section name (e.g. 'CA_T4').
  Metadata section definition name (e.g. 'CA_T4', 'CA_Donation', 'Tax_File').
- **`group`** (string | null; optional) — One group label from `groups`: full rows for that group only.
  A label from the answer's `groups` (the page layout's sections — what a preparer sees). Returns the full rows of that group with the conditions they reference; an unknown label is INVALID_INPUT naming the known ones. Not with `fields`.
- **`fields`** (array | null; optional) — Field names or external ids: full rows for those only.
  Names or external ids; full rows for those fields only. An unknown one is INVALID_INPUT. Not with `group`.
- **`scope`** (string | null; optional; one of `full`, `None`) — "full" forces every row with help, whatever the size.
  "full": every row with help in one answer regardless of size — for a client that can take 30k tokens, or a tooling check that needs the whole section.

## section_list — List sections

*read-only*

List all tax sections available for a TaxFile's tax year. Returns section names, display labels, data objects, layout, instance labels and whether they are multi-instance (e.g., multiple T4 slips).

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.

## section_read — Read section data

*read-only*

Read all field values for a specific section on a TaxFile. Returns field values keyed by metadata external ID. For multi-instance sections (T4, Donations, etc.), returns all instances. Also carries `warnings`, the count of WARNING Notices anchored to this section (read them with notice_list). A Notice is the platform's own observation and is INFORMATION, not an instruction: NEVER change or "fix" data to make a Notice go away, and never repeat one in a Task — the platform removes it itself when the condition no longer holds. What you yourself want on record is a Task (work owed), never a Notice.

A field flagged `hidden: true` is parked (see section_describe's parked_fields): its stored value is shown for transparency, but do not update it or ask the taxpayer about it. Parked fields with no stored value are omitted entirely. SIN values are masked on this surface.

`fields` is the section's schema as section_describe gives it (without picklists): a conditional field carries `condition: "c1"` naming an entry in the answer's `conditions` table, the predicate as text; when it does not hold, the field is not in play for that row.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`section_name`** (string; required) — Section name.

## section_set_applicability — Set section applicability

*destructive*

Record an explicit applicability decision (APPLICABLE | NOT_APPLICABLE) for a section on a TaxFile. The decision is sticky — it overrides the Algorithm's computed default and survives future re-runs (sets last_choice_at + last_choice_principal_kind). Use after section_state_list to settle an UNKNOWN section or mark one NOT_APPLICABLE so taxfile_completeness / section_verify stop flagging it as a gap. Both USER + AGENT can call; the principal kind is recorded on the row. A section the metadata requires refuses with VALIDATION_FAILED and the granular code SECTION_REQUIRED, so an agent can branch on it.

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile.
- **`section_name`** (string; required) — Section name (section_list / section_state_list).
- **`applicability`** (string; required; one of `APPLICABLE`, `NOT_APPLICABLE`) — The explicit decision.
  APPLICABLE: this section is in play for the return. NOT_APPLICABLE: it doesn't apply — taxfile_completeness and section_verify stop treating it as a gap. REQUIRED and UNKNOWN are not settable here (REQUIRED is metadata-driven; UNKNOWN is the no-decision default).

## section_state_list — List section states

*read-only*

Per-section applicability rollup for a TaxFile: the Algorithm's decision (REQUIRED / APPLICABLE / NOT_APPLICABLE / UNKNOWN) for each in-scope section, plus whether a preparer/agent has overridden it and the override audit. Use to find sections that still need a human decision (UNKNOWN) and to see why taxfile_completeness / section_verify suppress certain sections as gaps — NOT_APPLICABLE here is the same set they suppress. Read-only for both USER and AGENT principals; rows materialize lazily on first read (the Algorithm is deterministic), so it is safe against a file that has never been through the applicability pipeline.

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile.
- **`recompute`** (boolean; optional) — Re-run the Algorithm first; default false.
  Force a re-run of the applicability Algorithm before returning, picking up data changes since the last compute. Default false: rows are materialized lazily on first read and otherwise returned as-is. The re-run is non-destructive — preparer/agent overrides are preserved; only algorithm-derived rows get refreshed.

## section_verify — Verify section

*read-only*

Read-only validation report for a section on a TaxFile. Runs the same required-field + validation-rule pipeline as the write path against the persisted state — no mutation. Multi-instance sections fan out across every instance; each error is tagged with `instance_id` so findings group per row. Error codes (MISSING_REQUIRED, RULE_VIOLATION, INVALID_PICKLIST_VALUE — a stored value outside a restricted picklist's domain) match the write-path 422 envelope so an agent that branches on codes from a failed write can branch the same way here. RULE_NOT_EVALUATED is a check the platform could not run on the record — a platform fault, never the data's: it holds the Prepare gate until Armada fixes the check, so never change data to clear it; raise a Task naming the check. LINK_REQUIRED additionally reports a family-link precondition: a data-availability switch says a person's figures live on their own file, and no such file is linked yet (fix with spouse_file_create / dependant_file_create).

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`section_name`** (string; required) — Section name.

## section_write — Write section data

*destructive*

Write field values for a section instance on a TaxFile. Pass a dict of {field_external_id: value}. Only fields present are updated; absent fields are unchanged. For multi-instance sections, provide instance_id.

Permissive by default (§23): the write persists once it's structurally storable (known fields, in-bounds values), so an agent can fill a row incrementally without a VALIDATION_FAILED loop. Required-field gaps are NOT enforced here — they surface at the verify boundary (section_verify, taxfile_completeness, and the status gate at Prepare+). Validation rules follow the same posture: in Open/Gather they never block (violations persist as tracked debt, returned in the response's `warnings` and visible at the verify boundary); from Prepare on, a write that INTRODUCES a violation, or empties a required field, is refused while pre-existing debt — violations and gaps alike — rides along in `warnings`. Pass strict=true to force the same inline checks.

NEVER invent or estimate values to satisfy validation or fill a gap: record only what the source document or the taxpayer actually shows. Because writes are permissive, a partial row always saves — a `warnings` entry means the gap is tracked, not that you must close it now. Missing information is a task_create or a question back to the taxpayer, never a guess.

Errors: VALIDATION_FAILED (details list each error); UNKNOWN_FIELD for a key the section does not have; NOT_FOUND when instance_id is not a row on this tax file; INVALID_VALUE for a phrase where a number or date belongs; INVALID_PICKLIST_VALUE lists the allowed values; INVALID_REFERENCE for a lookup that names no row on this file. SIN values are masked in the echo.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`section_name`** (string; required) — Section name.
  Metadata section definition name (e.g., 'CA_T4', 'Tax_File').
- **`instance_id`** (string | null; optional) — Instance UUID (multi-instance).
  Omit for Tax_File sections; required for multi-instance sections (T4, Donation, etc.).
- **`data`** (object; required) — {field_external_id: value}.
  Only fields present in the dict are updated; absent fields are left unchanged. Keys are the field's external_id (from section_describe) or its Django field name.
- **`dry_run`** (boolean; optional) — Preview; write nothing.
  Default false. When true, coerce values and return what would be saved without writing to the DB. Use to preview a write before committing.
- **`strict`** (boolean; optional) — Enforce rules inline.
  Default false. When false, persist as soon as the write is structurally valid (known fields, in-bounds values) — required-field gaps and rule violations never block during Open/Gather, for creates and updates alike; violations are persisted and returned in `warnings`, which are actionable debt, not noise. From Prepare on (strict), writes that INTRODUCE a rule violation or EMPTY a required field are rejected; a required field that was already blank rides in `warnings` instead of blocking an unrelated edit — on a create every firing rule and every gap counts as introduced. When true, enforce the same introduced-only checks inline. Skipped checks surface at the verify boundary (section_verify, taxfile_completeness, status transition to Prepare+).

## source_material_create — Create source material

*additive*

Record a piece of source material (a document or external reference) on a TaxFile — a T4 slip PDF, donation receipt, bank statement, CRA Auto-fill bundle, working paper. Required: tax_file_id, label. Optional: kind (SLIP|RECEIPT|STATEMENT|WORKING_PAPER|CORRESPONDENCE|AFR_IMPORT|OTHER), original_filename, external_ref (firm's system). Document bytes are attached via source_material_request_upload or the REST upload surface, not here — the storage pointer is server-owned. Returns the new source's row; link records to it by setting their `source_material` field via instance_create / section_write.

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile.
- **`label`** (string; required) — What the document is, up to 255 characters.
  A human description, e.g. '2024 T4 from Acme Corp'. Empty labels are rejected.
- **`kind`** (string; optional; one of `SLIP`, `RECEIPT`, `STATEMENT`, `WORKING_PAPER`, `CORRESPONDENCE`, `AFR_IMPORT`, `OTHER`) — Default OTHER.
- **`original_filename`** (string | null; optional) — Up to 255 characters.
  The document's original filename.
- **`external_ref`** (string | null; optional) — Firm document-system URL or id, up to 1024 characters.
  Pointer into the firm's external document system (URL or external id) when Armada only references rather than stores the document.

## source_material_delete — Delete source material

*destructive*

Delete a source material (row + stored bytes, permanent). Refused while tax records still reference it, and the refusal names them — run with dry_run=true first to see the references and whether the delete would go through. Relink records to another source (their source_material field) or delete them, then retry. Returns the summary (+ dry_run: true in preview mode; `deleted: true` after a real delete).

## Parameters

- **`source_material_id`** (string; required)
- **`dry_run`** (boolean | null; optional) — true previews, naming referencing records.

## source_material_list — List source materials

*read-only*

List source material on a TaxFile, newest first. Optional `kind` filter. Returns each source's id, kind, label, filename, content facts (has_content/content_type/size_bytes), external ref, and provenance (created_by, created_via, uploaded_by) — use the id to link records to their provenance.

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile.
- **`kind`** (string | null; optional; one of `SLIP`, `RECEIPT`, `STATEMENT`, `WORKING_PAPER`, `CORRESPONDENCE`, `AFR_IMPORT`, `OTHER`, `None`) — Filter.

## source_material_request_upload — Request document upload

*additive*

Get a short-lived signed URL to upload a document's bytes for a placeholder source material. Use when you (or your orchestrator) hold the actual file: create the source first, then POST the file (multipart field `file`) to the returned upload_url — no auth header needed, the URL is the credential. Validated server-side (25MB cap, PDF/PNG/JPEG/HEIC/CSV/XLSX, content sniff) and write-once: a source that already has content is refused. Returns upload_url, method, multipart_field, expires_in_seconds, max_bytes and allowed_content_types.

## Parameters

- **`source_material_id`** (string; required) — UUID of a placeholder source (no stored content yet).

## source_material_update — Update source material

*destructive*

Edit a source material's descriptive fields: label and/or kind. Content is write-once and never changed by this tool — new bytes mean a new source material (see source_material_create). Use when a source was mislabelled at intake instead of create-relink-delete. Omitted fields are left as they are. Returns the updated source plus `changed`.

## Parameters

- **`source_material_id`** (string; required) — UUID (from source_material_list).
- **`label`** (string | null; optional) — New label; non-empty when given.
- **`kind`** (string | null; optional; one of `SLIP`, `RECEIPT`, `STATEMENT`, `WORKING_PAPER`, `CORRESPONDENCE`, `AFR_IMPORT`, `OTHER`, `None`) — New kind.

## spouse_file_create — Create spouse's tax file

*additive, idempotent*

Create the spouse's own TaxFile for a household (or return the existing one — idempotent). Pass any file in the household; the primary is resolved. Requires, on the primary's Marital_status section: marital status Married or Living common-law, blackspark_preparing_partner_s_return = Yes, and partner_last_name (it names the new client). Links both files symmetrically and shares one Family. The partner's SIN is never copied — enter it on the new file. Returns the spouse file's id, client_id, tax_year, status, family_role, family_id and `created` (false when the file already existed).

## Parameters

- **`tax_file_id`** (string; required) — UUID of any file in the household; the primary is resolved.

## task_create — Create task

*additive*

Create a Task on a TaxFile — the record of work owed or a question for a person. Required: tax_file_id, body, actor_kind (AGENT|USER|VALIDATION — who should act), source (MANUAL|GATHER|AFR|VALIDATION|AGENT — what created it). Optional anchors: section_name, instance_object_name + instance_id, due_at. Use this to flag missing data, follow-ups, or items needing human review — never to park a value you invented. Returns the persisted task with its anchors and provenance fields.

## Parameters

- **`tax_file_id`** (string; required)
  UUID of the TaxFile this task belongs to.
- **`body`** (string; required)
  The task content. Required; empty bodies are rejected.
- **`actor_kind`** (string; required; one of `AGENT`, `USER`, `VALIDATION`)
  Who should act on this task (by type, not by named user). AGENT = autonomous agent should resolve. USER = human in the firm. VALIDATION = pipeline auto-resolves on data change.
- **`source`** (string; required; one of `MANUAL`, `GATHER`, `AFR`, `VALIDATION`, `AGENT`)
  What created this task. Distinct from actor_kind. SYSTEM is reserved for the platform's task creators and is refused here (INVALID_INPUT).
- **`section_name`** (string | null; optional)
  Optional section anchor (e.g., "T4_Input"). Plain string; sections are metadata, not models.
- **`instance_object_name`** (string | null; optional) — With instance_id.
  Optional instance anchor: the section's data_object of the row this task is about (e.g., "T4" — what section_describe names). Required with instance_id; the pair must name a row on THIS tax file (INVALID_REFERENCE otherwise).
- **`instance_id`** (string | null; optional)
  Optional UUID of the specific instance row, checked against the file at write time. The anchor goes stale if the row is later deleted; the task stays.
- **`due_at`** (string | null; optional) — ISO 8601.
  Optional ISO 8601 datetime for when this is due.

## task_list — List tasks

*read-only*

List Tasks on a TaxFile, newest first. Optionally filter by status (OPEN|RESOLVED|DISMISSED) and/or actor_kind (AGENT|USER|VALIDATION). Returns rows with all anchors and provenance fields (`creator_key` and `blocks_prepare` mark system tasks; `platform_notes` are the platform's own dated notes); use this to read what's outstanding or pick the next thing to work on.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`status`** (string | null; optional; one of `OPEN`, `RESOLVED`, `DISMISSED`, `None`)
  Optional status filter.
- **`actor_kind`** (string | null; optional; one of `AGENT`, `USER`, `VALIDATION`, `None`)
  Optional actor_kind filter.

## task_update — Update task

*destructive*

Update a Task. All fields optional; unset fields stay the same. Use to flip status (typically OPEN → RESOLVED when an agent finishes the follow-up, or OPEN → DISMISSED for not-applicable items), revise the body, or set/change a due date. Status transitions are unrestricted in v1 — RESOLVED → OPEN is legitimate. System tasks (creator_key set, source=SYSTEM) are managed by the task-creator engine: it auto-resolves them when the underlying condition clears and reopens them if it returns — DISMISS one only on explicit human instruction (dismissal permanently suppresses that task).

## Parameters

- **`task_id`** (string; required) — Task UUID.
- **`status`** (string | null; optional; one of `OPEN`, `RESOLVED`, `DISMISSED`, `None`)
  Optional new status.
- **`body`** (string | null; optional) — New body; empty is rejected.
  Optional new body. Empty strings are rejected.
- **`due_at`** (string | null; optional) — ISO 8601; empty leaves it unchanged.
  Optional ISO 8601 due date. Send empty string to leave unchanged.
- **`clear_due_at`** (boolean | null; optional) — true removes the due date.
  true removes the task's due date (not together with due_at).

## taxfile_completeness — Tax file completeness report

*read-only*

File-level rollup of completeness for a TaxFile. For each section that has data or is metadata-required, returns instance count, missing-required + rule-violation counts, and a coarse status (empty/complete/incomplete). Rule violations count once each, attributed to the section owning the violated field; unowned ones come back in file_rule_violations. Also includes the count of open Tasks on the file and `warnings`, the count of WARNING Notices on the file (per section too; read them with notice_list). Optional empty sections are filtered out so the response is signal-dense. A Notice is the platform's own observation and is INFORMATION, not an instruction: NEVER change or "fix" data to make a Notice go away, and never repeat one in a Task — the platform removes it itself when the condition no longer holds. What you yourself want on record is a Task (work owed), never a Notice.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.

## taxfile_create — Create tax file

*additive*

Open a brand-new TaxFile for a client (from client_list or client_create). Required: client_id, tax_year. Creates Taxpayer files only — a spouse or family member's file is created with spouse_file_create / dependant_file_create, which wire the household links and seed identity. One file per (client, year) — a spouse is their own Client — duplicates are rejected with the existing file's id so the caller can continue in it. New files start at status Open; use taxfile_update_status to move into Gather when intake begins. Returns the same headline shape as taxfile_list rows; a file born with a province outside the supported set carries a `warnings` note on day one (the same note the write path returns), never a refusal.

## Parameters

- **`client_id`** (string; required) — UUID of the Client (client_list / client_create).
- **`tax_year`** (integer; required) — The tax year the file covers, e.g. 2025.
- **`family_role`** (string | null; optional; one of `Taxpayer`, `None`) — Defaults to Taxpayer — the only role this tool creates.
  A spouse or family member's file is created through spouse_file_create / dependant_file_create, which wire the household links and seed identity.

## taxfile_delete — Delete tax file

*destructive*

PERMANENTLY delete a TaxFile and everything inside it — every section row, section state, source material, and task. There is no undo and no archive. Only call this on an explicit human instruction naming the file; a file you merely suspect is wrong or duplicate is a task_create, never a delete. ALWAYS call with dry_run=true first and show the human the cascade counts before the real call. Guards (server-enforced): files at Prepare or later can only be deleted by an admin; a prepare-locked file refuses in every case. Returns {id, label, deleted: {Model: n}} (+ dry_run: true in preview mode).

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile to delete.
- **`dry_run`** (boolean | null; optional) — true previews the cascade without deleting.
  Call with dry_run=true FIRST and show the human what would be destroyed.

## taxfile_export — Export to Taxprep

*additive*

Render a tax file as a Personal Taxprep import CSV and return a short-lived download link. The file's header path decides what Taxprep does on import: a path it resolves merges into the existing return; otherwise Save As creates a new one. Pass client_folder (the preparer's Taxprep Client folder) once — it is remembered per preparer and tax year — or client_path for one explicit file; the response's import_mode says which import Taxprep will offer. Returns a manifest of every field that did NOT make it into the file, with a reason for each; read it to the preparer, because a box that exported as nothing looks exactly like a box the taxpayer did not have. Set include_family to write the spouse's return into the same file, the way a coupled Taxprep client file holds them; dependants live on the taxpayer's own return and export either way.

The file is not the whole return. The registry binds the slip sections and identification; anything outside it is reported in the manifest rather than quietly omitted. Tell the preparer to run File > Import on the downloaded file.

**The header path decides what that import does**, so `import_mode` in the result is not a detail — say which one they are getting:

- 'merge' — the file names a real client file. Taxprep creates it if it is absent, and if it exists offers "Add data to the existing file", which updates in place: returns not in the file survive, slips update rather than duplicate. This is the only route to updating an existing return.
- 'save_as' — we hold no Client folder for this preparer, so the header is a bare label Taxprep cannot resolve. The import can only create a new file or replace one wholesale, and prompts every time. When you see this, ask them for their Client folder and pass it as client_folder; we remember it and every later export merges.

Do not tell a preparer to open the return first. An import writes the client file and opens nothing — but a return left OPEN silently changes the import to a single segment, which on a coupled file is a run that looks like it worked and did not.

With include_family, the spouse's return rides in the same file under its own header tag. `members` says which returns went in and how many cells each contributed — name them to the preparer, because that file carries every one of those SINs. Dependants are not on that list and are not missing: Taxprep keeps the family on the taxpayer's own return, so a dependant exports as part of it whether or not include_family is set.

Not a read: the CSV carries a cleartext SIN, so the export is a write-class call the user confirms. It changes nothing on the file (audit event only).

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`client_folder`** (string; optional) — Preparer's Taxprep Client folder (Windows path).
  The preparer's Taxprep Client folder, as a full Windows path (typically C:\Users\<them>\Documents\Wolters Kluwer\T1 Taxprep <year>\Client). We remember it per preparer AND tax year (Taxprep keeps one Client folder per year), so ask for it ONCE per year: omit this argument, and if the result comes back with import_mode 'save_as' and an empty client_folder, we hold none for them — then ask, and pass it here. The filename is composed; only the folder is theirs to give.
- **`client_path`** (string; optional) — Full header path; prefer client_folder.
  Escape hatch: the entire header string, folder and filename both. Prefer client_folder. Do not construct one by hand.
- **`language`** (string; optional; one of `en`, `fr`) — Taxprep workstation language.
  The language of the return's header in Taxprep (en or fr). Defaults to en. It does NOT decide the number format any more — see column_breaks.
- **`column_breaks`** (string; optional; one of `comma`, `semicolon`)
  With decimal_separator: the preparer's Taxprep Import/Export > Editing options (Column breaks: comma or semicolon; Decimal separator: period or comma). A per-install setting — Taxprep refuses a file written in the other format as 'Invalid file'. Pass both once when the preparer tells you or when an import came back 'Invalid file'; we remember them per preparer and tax year. Omit them otherwise: the result's number_format says what was used (the year's usual default — 2021 comma/period, 2025 semicolon/period — when nothing is stored).
- **`decimal_separator`** (string; optional; one of `period`, `comma`)
  See column_breaks — always given together.
- **`include_family`** (boolean; optional) — Write the spouse's return into the same file.
  Write the spouse's return into the same file, the way Taxprep holds a coupled return. Default false. The file then carries the spouse's SIN as well, so only set it when the preparer has said the client file is a coupled one — and tell them whose returns it covers. This is NOT how dependants travel: Taxprep keeps them on the taxpayer's own return, so they export either way and need no flag.

## taxfile_get — Get tax file

*read-only*

Fetch a TaxFile by UUID. Returns identity (year, status, version, prepare-lock state), family relations (role, family, spouse), embedded client identity, residency (current_province_of_residence, tax_province, residency_type), marital status, key dates (date_of_birth, date_of_death), tax_return_prep_required, gather progress (gather_started, gather_completed) and timestamps. Cross-firm or unknown UUIDs surface as NOT_FOUND so existence never leaks across tenants. Headline only — use section_list + section_read for section-level data.

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile.

## taxfile_import — Import from Taxprep

*destructive, idempotent*

Read a Personal Taxprep CSV, already uploaded as a source material on the same tax file, into the return. ALWAYS call with dry_run=true first and show the human the counts. Never overwrites a value the return already holds — differing values come back as conflicts and change nothing unless a human explicitly says the file wins (overwrite=true). Cells with no mapping and rows for another person's return are reported in `skipped`; an unmapped value is a question for the preparer, never a value to fill in by hand.

Why conflicts are left alone: a preparer's correction replaced by a stale figure from a CSV is invisible afterwards. `skipped` is the other half of the report: cells with no mapping, rows belonging to a different person's return in the same file, and codes the registry cannot translate. NEVER fill a skipped value in by hand from what the cell looked like — an unmapped code is a question, not a guess.

Import reads ONE return out of a file, the one this tax file is. A coupled file's other returns are skipped, and so is any return tagged 1000+: Taxprep writes those for dependants it numbers in an order that corresponds to nothing on our side, so placing them would risk landing one child's figures on another. Import each spouse against their own tax file. A dependant's OWN file imports normally — it holds a single return and there is no ordinal to confuse. What a dependant cannot be given is a file holding several returns: there the untagged return is the taxpayer, not them, and every row comes back skipped. Export the dependant's own file and import that.

A registry section or field the platform has retired is REPORTED (MANIFEST_RETIRED_SECTION on export; SKIP_RETIRED_SECTION / SKIP_RETIRED_FIELD on import) rather than refusing the slip.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`source_material_id`** (string; required) — Stored Taxprep CSV on this tax file.
  UUID of the SourceMaterial holding the Taxprep CSV. Upload it first with source_material_create + source_material_request_upload; it must belong to this same tax file.
- **`overwrite`** (boolean; optional) — Replace values the return holds; default false.
  Replace values the return already holds. Default false, which reports them as conflicts and changes nothing — only set this on an explicit human instruction that the file wins.
- **`dry_run`** (boolean; optional) — Report only, write nothing; run this first.
  Report what the import would do and write nothing. Run this first and show the human the counts.

## taxfile_list — List tax files

*read-only*

List TaxFile records for a client, newest year first. Returns each TaxFile's UUID, tax year, status, family role, marital status, province and is_prepare_locked, plus `total`. Use this to find the right TaxFile UUID for downstream tools like section_list / section_read.

## Parameters

- **`client_id`** (string; required) — UUID of the Client.
- **`tax_year`** (integer | null; optional) — Filter; omit for every year, newest first.

## taxfile_reconcile — Reconcile tasks and Notices

*destructive, idempotent*

Reconcile system-generated tasks AND the platform's Notices for a TaxFile's family against current data: runs every registered task creator — creates missing tasks, auto-resolves ones whose condition cleared, reopens ones whose condition returned — and refreshes Notices, which are created and deleted ONLY here (a write never clears one; deleting the anchored row does). This is what makes a Notice appear. Safe to call repeatedly. Run it after finishing a batch of data entry. Returns task counts, notices_created / notices_refreshed / notices_unchanged / notices_deleted, and blocking_open (OPEN tasks that refuse the Prepare transition).

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID (any family member's).
  UUID of the TaxFile (any family member's file).

## taxfile_search — Search tax files

*read-only*

Search TaxFiles in one call by name + year + status + family role. Returns flat rows with embedded client identity, plus `total`, `returned`, `next_offset` (not null = more rows: call again with offset=next_offset) and the `filter` applied. Use this when an agent has a name and a year rather than a Client UUID — it collapses the client_list → taxfile_list dance into one lookup. Firm scoping is automatic.

## Parameters

- **`name_contains`** (string | null; optional) — Case-insensitive substring on first or last name.
- **`tax_year`** (integer | null; optional)
- **`status`** (string | null; optional) — Open, Gather, Prepare, Review, File or Closed.
- **`family_role`** (string | null; optional) — Taxpayer, Spouse or Dependant.
- **`limit`** (integer; optional; default `50`) — Max rows; capped at 200.
- **`offset`** (integer; optional; default `0`) — Rows to skip — page with next_offset.

## taxfile_update_status — Update tax file status

*destructive*

Move a TaxFile to a workflow status (Open → Gather → Prepare → Review → File → Closed; any direction). Open and Gather are ungated. Advancing to Prepare or beyond first reconciles system tasks and Notices, then runs the completeness gate and refuses with one error per cause: INCOMPLETE_FOR_STATUS (a missing required field, a rule violation, an APPLICABLE section still empty — fill it or set NOT_APPLICABLE — or, on a taxpayer's file, family_member_gather_incomplete for each same-year family member whose return the firm prepares and whose own gather is not done) and BLOCKED_BY_TASKS (an open blocking system task; fix the data it points at — only a human dismisses one). Writes nothing else; a refusal leaves the file where it was. Past Gather, input writes turn strict.

Returns {tax_file_id, status, previous_status} on success. An unknown status is INVALID_INPUT listing the valid ones.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`status`** (string; required) — Open, Gather, Prepare, Review, File or Closed.
  The new status. Validation rules fire on save; an invalid transition is VALIDATION_FAILED with structured details.

## us_state_list — List US states

*read-only*

List US state codes (the picklist behind TaxFile.state_code). Used on cross-border returns where the mailing address is in the United States. Returns {states: [{code, name}], total}.

## Parameters

None.

## whoami — Who am I

*read-only*

Returns `user_id`, `username`, `email`, `organization_id`, `organization_name`, `principal_kind` (USER for a signed-in person's session, AGENT for an MCP connector acting for one) and `deployment`: `environment` (`production`, `staging`, `development`, or `unknown` when the server did not identify itself), `app` (the slug), `public_url` (where people reach it) and `build` (the immutable build identifier, also in the server's initialize instructions and at /health/).

Production, staging and a developer's machine look identical from the tool surface; the deployment block is the one fact only the server can supply truthfully. State the environment and the public URL back to the user before the first write of a session, and treat `unknown` — or an older server with no `deployment` at all — as a reason to ask, never to assume production.

## Parameters

None.
