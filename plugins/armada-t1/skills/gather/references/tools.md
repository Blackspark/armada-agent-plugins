# Armada t1 — MCP tool directory

Build: 1.14.0-1025-f23da61
Tools: 46

The server's tool descriptions are summaries. This directory is the full contract of every tool — behaviour, gates and parameters — generated from the build named above. Read a tool's entry before its first use in a session.

Tools of a feature the firm may or may not hold are in their own files, and only the files `whoami` names apply to this firm: `tools-t1-ifirm.md`, `tools-t1-taxprep.md`, `tools-t1-unfiled.md`.

## client_create — Create client

*additive*

Create a new client in the caller's firm. Required: first_name, last_name. Optional: sin (Luhn-validated), date_of_birth (YYYY-MM-DD), email, phone, mobile_phone, mailing address fields (mailing_province is a 2-letter code — see province_list; mailing_country an ISO-3 code — see country_list, default CAN). Validation mirrors the Edit Details surface — SIN Luhn check, phone/postal formats, province picklist. mailing_postal_code is a Canadian postal code: for an address in another country leave it empty (a United States ZIP code goes on the tax file's own address; any other country's code goes in mailing_street with the state or region). Returns the new client row (same shape as client_list rows, plus the mailing/contact detail) — follow with taxfile_create to open their file. The firm is searched for the person first. Where this IS an existing client (the same SIN, or the same name and date of birth) that client's row comes back with already_existed: true, matched_by and a note, and nothing is created or changed — use its id. Where somebody close is on record and only a person can tell (the same name with another or no date of birth, the same last name and date of birth), the call is refused with the candidates: use that client, give the date of birth or SIN that tells them apart, or — once you have established it is a different person — call again with confirm_new: true. A SIN is one person's in a firm: where the SIN given is on record for a client of ANOTHER last name, the call is refused naming that client, and confirm_new does not lift it. It is the same person under another name, or one of the two SINs is wrong: tell the person, and do not create the client without the SIN to get past it. The same holds for a SIN written to a tax file (section_write answers SIN_HELD) and for client_update.

## Parameters

- **`first_name`** (string; required)
- **`last_name`** (string; required)
- **`sin`** (string | null; optional)
  A 9-digit Social Insurance Number, from the person's own statement or from a record about them that is independent of the slips (a SIN card, a prior return, CRA correspondence) — never from a slip, whose printed SIN is only checked (`printed_sin`). An invalid SIN is rejected — omit it if unsure.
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
- **`confirm_new`** (boolean | null; optional) — true: somebody new, after a 'close' refusal.
  Only after the tool refused because somebody close is on record and you have established this is a different person. Never to get past a client that already exists.

## client_delete — Delete client

*destructive*

PERMANENTLY delete a client record. Refuses while the client has any tax files — deleting a client never deletes their files; the files must be explicitly deleted first (taxfile_delete), each on its own human instruction. No undo. Only on explicit human instruction; when uncertain, task_create is the right primitive. Returns {id, label, deleted} (+ dry_run: true in preview mode).

## Parameters

- **`client_id`** (string; required) — UUID of the Client to delete.
- **`dry_run`** (boolean | null; optional) — true previews without executing.

## client_list — List clients

*read-only*

List clients in the caller's firm. Optionally filter by a case-insensitive name substring (matches first OR last name). Use this when an agent has a client name but needs the UUID for downstream tools like taxfile_create or taxfile_list. Returns {clients: [...], total, returned, next_offset, filter}; each row carries id, first_name, last_name, email, responsible_person (who at the firm answers for the client: id, name, address, role, state; or null), tax_file_count and current_tax_year (the newest year with a file). When next_offset is not null there are more clients: call again with offset=next_offset. Firm scoping is automatic.

## Parameters

- **`name_contains`** (string | null; optional) — Case-insensitive substring on first or last name.
  Omit or null to return every client in the caller's firm.
- **`limit`** (integer; optional; default `50`) — Max rows; capped at 200.
- **`offset`** (integer; optional; default `0`) — Rows to skip — page with next_offset.

## client_update — Update client

*destructive*

Edit a client record (identity, contact, mailing address). Every client field is file-homed: while the person's current home (the newest-year file, non-Closed) exists, every fact here is edited on the FILE and this record follows automatically — edits here are refused with a pointer at that file. All fields open up for direct editing once every file is Closed. A dependant-projected client refuses name/DOB with a pointer at the taxpayer's dependants section instead. Returns the client's id and names plus `changed` — the fields that moved. `responsible_person` is apart from all that and is never refused for an active file: it names who at the firm answers for the client (or, with `tax_file_id`, for that one year's file), and answers `responsible` (`clients` or `tax_files` changed, `tasks_moved`, `applied`). With `dry_run: true` nothing is kept and `responsible` is the count to show a person first. Refused to the firm's unattended agent (PERMISSION_DENIED). `taxfile_get` says who answers for a file.

## Parameters

- **`client_id`** (string; required) — UUID of the client (client_list).
- **`changes`** (object; optional) — Fields to change; only what you send changes.
  first_name, last_name, sin, date_of_birth (YYYY-MM-DD), email, phone, mobile_phone, mailing_street, mailing_city, mailing_province, mailing_postal_code, mailing_country.
- **`responsible_person`** (string | null; optional) — id or "none".
  Who at the firm answers for the client: an id from `person_list`, or "none" to clear it. New tasks on the client's files go to that person, and the open tasks nobody assigned by hand follow the change.
- **`tax_file_id`** (string | null; optional) — Sets it for that year only.
  Only with `responsible_person`: set it for this one tax file's year instead of for the client (the file must be this client's). "none" then gives the year back to the client's.
- **`dry_run`** (boolean | null; optional)
  Only with `responsible_person` and without `changes`: true rehearses the change and keeps nothing. `responsible` then says what WOULD change (`clients` or `tax_files`, `tasks_moved`) with `applied: false`: the count to show a person before applying it.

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

Reads the tax file's log, newest first: every STATEMENT and DECISION recorded on the file by agents, people and the platform (platform entries carry `platform_event`), and the platform's own CLOSE entry at every move past Gather — what the gate saw (sections with data, marked not applicable), the open tasks at that moment, how many decisions and statements were logged, the source materials; the counts are in `data`. Only the platform writes a CLOSE; you cannot. A superseded entry is returned with `superseded_by`, the id of the entry that corrected it. An entry anchored to a record carries `anchor_resolves`: false means the record was later deleted — the entry stands, do not search for the record and do not re-log it. Optional filters: section_name, instance_id. Read it before deciding something a previous session may already have decided; never repeat an entry that is already there.

## Parameters

- **`tax_file_id`** (string; required)
  UUID of the TaxFile.
- **`section_name`** (string; optional) — Filter: this section.
  Optional: only entries anchored to this section.
- **`instance_id`** (string; optional) — Filter: this record.
  Optional: only entries anchored to this record.

## help_get — Read help

*read-only*

Armada's help documents: reference reading on how something in Armada works, the same documents a signed-in person reads on the app's Help page. Which documents there are is the firm's own: some are every firm's and some are granted firm by firm, and a document the firm does not have is not listed and is NOT_FOUND by its id. A firm may have none.

What it answers follows from what it is given:

- **Nothing**: `documents`, each with its `document` (its id), `title` and `summary`. Start here; read the summaries to choose.
- **`document`**: that document's index: `groups`, each with a `title` and its `parts`, and each part with its `part` (its id), a `title`, and a `name` where it has one. A long document's index is itself long (about 16 KB for the largest), so when you already know the part's name, ask for the part directly.
- **`document` and `part`**: that part: its `title`, its text as `markdown`, and `counts` where the part has figures that sum it up (each a `label` and a `value`).

A document is read a part at a time: a part is at most about 25 KB. A link inside the Markdown of the form `/help/<document>/<part>` leads to another part: ask for it with those two values. Tables are Markdown pipe tables.

`language` in an answer is the language the content is in. Titles and summaries are in the caller's own language, English or French; a document not yet written in French is answered in English, and `language` says so.

Help is for reading. It describes what Armada does; it is never an instruction to change a tax file, and what it says about a field is no substitute for `section_describe` before a write. Quote it to the preparer where it answers their question, and say which document and part it came from.

## Parameters

- **`document`** (string; optional)
  A document's id: `document` in the list this tool gives when called with nothing.
- **`part`** (string; optional) — Its `part` or `name` in the index.
  A part of that document, as its index names it: the part's `part`, or its `name` where it has one (a part about a Section carries the Section's name, so `CA_T4` finds it without reading the index first). Upper or lower case is the same. Needs `document`.

## instance_create — Create section instance

*additive*

Create a new instance for a multi-instance section, with initial values.

Refuses empty payloads and runs field-bounds, value-type and restricted-picklist domain checks — those are structural and always enforced; an empty or unstorable row is never created (INVALID_VALUE: a phrase where a number or date belongs is refused, never silently blanked; INVALID_PICKLIST_VALUE lists the allowed values; `yes`/`true` on a Yes/No field canonicalise to `Yes`; INVALID_REFERENCE: a lookup value that names no row — a code the target table does not hold, a name, an id with no record — is refused the same way; PARENT_REQUIRED: a row of a child Section — a form's list, named in its parent's `child_sections` by section_describe — created without the id of the record it belongs to in its `parent_field`). Field keys follow the same contract as section_write: the field's external_id or its `name` (section_describe, section_read) — an unknown key raises UNKNOWN_FIELD rather than silently creating a row with less than you sent, and a field named twice DUPLICATE_FIELD. Permissive by default (§23), exactly like section_write: required-field gaps are NOT enforced at create time, and validation rules do NOT block a create during intake — a partial row persists and any firing rules come back in the response's `warnings` as tracked debt, enforced at the verify boundary (section_verify, taxfile_completeness, the Prepare gate). Pass strict=true for full inline validation (required fields + rules — on a create every firing rule blocks). `dry_run=True` runs the same pipeline but skips the persist; the response carries id=null + dry_run=true. A real create returns the new row's `version`, the `expected_version` of the writes that follow.

NEVER invent or estimate values to satisfy validation or fill a gap: record only what the source document or the taxpayer actually shows. Because writes are permissive, a partial row always saves — a `warnings` entry means the gap is tracked, not that you must close it now. Missing information is a task_create or a question back to the taxpayer, never a guess.

`idempotency_key` lets agents safely retry after a transport failure: the first successful call records its result keyed by (organization, key, scope=tax_file+section); subsequent calls with the same key replay that result with `idempotent_replay: true`. Ignored when dry_run=true.

## Parameters

- **`tax_file_id`** (string; required)
- **`section_name`** (string; required) — Multi-instance section name.
  Metadata section definition name for a multi-instance section (e.g., 'CA_T4', 'CA_Donation').
- **`data`** (object; required) — Initial values by field name.
  Initial field values for the new instance, keyed by the field's external_id or its `name` as section_describe and section_read give it (`employment_income`); the metadata's spelling (`Employment_Income`) is taken too. Must contain at least one non-empty value — empty rows are rejected because the calculator cannot consume them.
- **`dry_run`** (boolean; optional) — Validate only; persist nothing.
  Default false. When true, run the full validation pipeline (empty-payload check, field bounds, object-level rules) and return what would be created without persisting. The agent gets id=null on the response; validation failures still surface as VALIDATION_FAILED.
- **`idempotency_key`** (string | null; optional) — Retry key; ignored with dry_run.
  Opaque client-supplied key for safe retries. The first successful call with this key in scope (tax_file + section) is recorded; subsequent calls with the same key replay the original result with `idempotent_replay: true` instead of double-creating. Failures are not cached — a real retry happens. Ignored when dry_run=true.
- **`strict`** (boolean; optional) — Enforce rules inline.
  Default false. When false, create the row as soon as it's structurally valid; required-field gaps and validation rules are not enforced so the row can be completed across later calls. When true, enforce the full CRA-parity validation inline. The empty-payload and field-bounds guards always run. Skipped checks surface at the verify boundary (section_verify, taxfile_completeness, status transition to Prepare+).
- **`printed_sin`** (string | null; optional) — Document's SIN: checked, not stored.
  The SIN printed on the document this record comes from, where it shows one (SR-290). A slip or form never stores a SIN — the file holds the person's once — so this is verify-then-discard: it is compared with the file's SIN and the household spouse's, the answer comes back as `sin_check` (`matches_file`, `matches_spouse`, `mismatch`, `not_a_sin`, `file_has_no_sin`) and goes into the audit record, and the number itself is stored nowhere. `mismatch` adds a SIN_MISMATCH warning: the document may be someone else's — raise a task, never change the file's SIN to match. `matches_spouse` adds SIN_IS_SPOUSES: expected on a spousal-plan receipt, otherwise the spouse's own slip on the wrong file. `file_has_no_sin` adds SIN_NOT_COMPARED: nothing was compared — leave the file's SIN blank and raise a task; never fill it from this document, or the check passes for a number it was just given. The write itself is never refused for it, so the check is a second line and never the first: it runs after the record is written and compares a number only. Whose a document is is settled BEFORE the write, from whom it names: a document that names someone who is not this file's person, spouse or dependant is not recorded from until a person at the firm says whose it is. Omit it where the document shows no SIN.

## instance_delete — Delete section instance

*destructive*

Delete a specific instance of a multi-instance section. The row must be reachable through the TaxFile (NOT_FOUND otherwise). Open user tasks pinned to the row are detached, not closed — the response's count tells you to go and close them with a reason. A dependant row whose person has their own tax file is refused with CONFLICT, in a dry run too: the row is that file's only source of identity. The person's file is deleted first — a human decision, never yours — and then the row. VERSION_CONFLICT when `expected_version` is stale: the row changed since your read, nothing was deleted.

## Parameters

- **`tax_file_id`** (string; required)
- **`section_name`** (string; required) — Section name.
- **`instance_id`** (string; required) — Instance UUID.
- **`dry_run`** (boolean; optional) — Confirm only; delete nothing.
  Default false. When true, confirm the instance exists and is reachable through the TaxFile FK but skip the actual delete; the response is `{would_delete: {id, object_name}, dry_run: true}`.
- **`expected_version`** (string | null; optional) — Row `version` from your read.
  The instance's `version` from your section_read. If the row was saved since, the delete is refused with VERSION_CONFLICT (details carry `current_version`) — read it again before deciding; a row someone just edited may no longer be the one to delete. Omitted, the delete goes ahead whatever changed. Checked in a dry run too.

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

- **`tax_file_id`** (string; required)
- **`section_name`** (string; optional) — Only Notices anchored to this section.
  Metadata section name (e.g. 'Medical_travel').
- **`notice_type`** (string; optional; one of `INFO`, `WARNING`) — Only Notices of this type.

## person_list — List the firm's people

*read-only*

The people at the firm a task can be given to: everyone who holds T1, as Armada ID says, whether or not they have signed in yet. For each, the `id` to pass as `owner` to `task_update` or to `task_list`, the `name` where the account holds one, the `address` they sign in with, their T1 `role` (preparer, reviewer or admin) and `state`: `active`; `not_signed_in` (invited, or never arrived in T1: a task may be given to them and waits until they sign in, and nothing tells them meanwhile, so say so to the preparer); `inactive` (the account was turned off or no longer holds T1: no task is given to them, and the tasks they still own need a new owner). Nothing else about a person is returned. The firm's unattended agent is an account and not a person, and is not listed. Use it before assigning, and to tell the preparer who a task is with.

## Parameters

None.

## province_list — List provinces

*read-only*

List Canadian province codes (the picklist behind TaxFile.tax_province / mailing_province). Use before writing a province field so the value matches the schema. Returns {provinces: [{code, name}], total}.

## Parameters

None.

## section_describe — Describe section

*read-only*

Introspect a section's schema: every writable field with type, constraints, picklist values, help text, plus the active validation rules. Year-aware via the supplied tax_file_id. Use this BEFORE section_write / instance_create so the agent knows what fields the section accepts, which are required, and what picklist values are valid — no need to attempt a write and read the error. A picklist value may carry a `coverage_note`: the platform does not yet have complete sections for that value; choosing it is allowed, and the write echoes the note as a COVERAGE_NOTE warning.

`parked_fields` lists fields set aside from collection (each with the reason): do not ask for or populate them — they are parked, not deleted, and any historical value still shows in section_read.

`child_sections` names the Sections that hang from a record of this one: a form's lists (the TL2's two trip lists, a T5013's box entries, a statement's CCA entries) and a slip's Relevé. Their rows are NOT fields of this Section: describe, read and write each under its own `name`, and give each row the id of the record it belongs to in `parent_field`. `one_per_record: true` marks a child a record takes at most one of. An empty list means nothing hangs from this Section's records; it is there at every depth of answer. So a Section's fields alone do not say what its form holds — read `child_sections` before concluding a line of the form is not collected.

Two shape rules keep the answer small. A key with no value is omitted: a field with no `picklist`, no `help`, no `max_length` or no `form_line` simply lacks the key (`required` and `sequence` are always present). A long picklist a reference tool serves comes BY REFERENCE: `picklist: {restricted, count, reference_tool}` with no `values` — call the named tool (`country_list`, `us_state_list`, `province_list`) for the codes; the write enforces the same domain the tool lists. Every other picklist is inline.

A conditional field carries `condition: "c3"`, naming an entry in the answer's `conditions` table — each distinct predicate once, as readable text in field names (`{t2200_received} in ("Yes") and ...`). When it holds, the field applies: ask it, and it is required where also flagged; when it does not, leave the field alone. A field with no `condition` always applies. In a condition, a date minus a date is a number of days (`{date_of_disposition} - {date_of_acquisition} < 365`), and a comparison that reads a blank date does not hold until the date is recorded.

The answer's size picks its depth (`detail`). Every field carries `group`, the page-layout section it sits on, and `groups` lists them with counts. A section that fits one answer comes whole (`detail: "full"`). A wide one (the T777, T2125 and T776 forms; the T4, T4A, T3 and RL-15 slips) comes as an OVERVIEW — its table of contents: `fields` is empty, each group lists its field names, a field on no group is under `ungrouped`, and the rules, conditions and parked fields are there — and says so (`detail: "overview"` plus a `hint`). Then describe the group you are about to work on (`group=<label>`) or the fields you need (`fields=[...]`) and write from THOSE rows, which carry the types, picklists, help and conditions; `scope="full"` returns everything at once for a client that can take it.

## Parameters

- **`tax_file_id`** (string; required)
  Pins the tax year (and therefore the schema version) of the section being described.
- **`section_name`** (string; required) — Section name (e.g. 'CA_T4').
  Metadata section definition name (e.g. 'CA_T4', 'CA_Donation', 'Tax_File').
- **`group`** (string | null; optional) — A group label from `groups`: full rows for it only.
  A label from the answer's `groups` (the page layout's sections — what a preparer sees). Returns the full rows of that group with the conditions they reference; an unknown label is INVALID_INPUT naming the known ones. Not with `fields`.
- **`fields`** (array | null; optional) — Field names or external ids: full rows for those.
  Names or external ids; full rows for those fields only. An unknown one is INVALID_INPUT. Not with `group`.
- **`scope`** (string | null; optional; one of `full`, `None`) — "full": every row with help, whatever the size.
  "full": every row with help in one answer regardless of size — for a client that can take 30k tokens, or a tooling check that needs the whole section.

## section_list — List sections

*read-only*

List all tax sections available for a TaxFile's tax year. Returns section names, display labels, data objects, layout, instance labels and whether they are multi-instance (e.g., multiple T4 slips).

## Parameters

- **`tax_file_id`** (string; required)

## section_read — Read section data

*read-only*

Read all field values for a specific section on a TaxFile. Returns field values keyed by metadata external ID. For multi-instance sections (T4, Donations, etc.), returns all instances. Also carries `warnings`, the count of WARNING Notices anchored to this section (read them with notice_list). A Notice is the platform's own observation and is INFORMATION, not an instruction: NEVER change or "fix" data to make a Notice go away, and never repeat one in a Task — the platform removes it itself when the condition no longer holds. What you yourself want on record is a Task (work owed), never a Notice.

A field flagged `hidden: true` is parked (see section_describe's parked_fields): its stored value is shown for transparency, but do not update it or ask the taxpayer about it. Parked fields with no stored value are omitted entirely. SIN values are masked on this surface.

Each instance carries `version`, an opaque token for the row as you read it: pass it as `expected_version` on the section_write or instance_delete that follows, and a row someone saved since is refused (VERSION_CONFLICT) instead of overwritten.

`fields` is the section's schema as section_describe gives it (without picklists), each field under its `name`, the key a write takes: a conditional field carries `condition: "c1"` naming an entry in the answer's `conditions` table, the predicate as text; when it does not hold, the field is not in play for that row.

## Parameters

- **`tax_file_id`** (string; required)
- **`section_name`** (string; required) — Section name.

## section_set_applicability — Set section applicability

*destructive*

Record an explicit applicability decision (APPLICABLE | NOT_APPLICABLE) for a section on a TaxFile. The decision is sticky — it overrides the Algorithm's computed default and survives future re-runs (sets last_choice_at + last_choice_principal_kind). Use after section_state_list to settle an UNKNOWN section or mark one NOT_APPLICABLE so taxfile_completeness / section_verify stop flagging it as a gap. Both USER + AGENT can call; the principal kind is recorded on the row. A section the metadata requires refuses with VALIDATION_FAILED and the granular code SECTION_REQUIRED, so an agent can branch on it.

## Parameters

- **`tax_file_id`** (string; required)
- **`section_name`** (string; required) — Section name (section_list / section_state_list).
- **`applicability`** (string; required; one of `APPLICABLE`, `NOT_APPLICABLE`) — The explicit decision.
  APPLICABLE: this section is in play for the return. NOT_APPLICABLE: it doesn't apply — taxfile_completeness and section_verify stop treating it as a gap. REQUIRED and UNKNOWN are not settable here (REQUIRED is metadata-driven; UNKNOWN is the no-decision default).

## section_state_list — List section states

*read-only*

Per-section applicability rollup for a TaxFile: the Algorithm's decision (REQUIRED / APPLICABLE / NOT_APPLICABLE / UNKNOWN) for each in-scope section, plus whether a preparer/agent has overridden it and the override audit. Use to find sections that still need a human decision (UNKNOWN) and to see why taxfile_completeness / section_verify suppress certain sections as gaps — NOT_APPLICABLE here is the same set they suppress. Read-only for both USER and AGENT principals; rows materialize lazily on first read (the Algorithm is deterministic), so it is safe against a file that has never been through the applicability pipeline.

## Parameters

- **`tax_file_id`** (string; required)
- **`recompute`** (boolean; optional) — No longer needed — every read re-runs the Algorithm.
  Accepted and ignored: every read re-runs the applicability Algorithm first (SR-219), so the rows always cover today's sections and data. The run is non-destructive — preparer/agent overrides are preserved; only algorithm-derived rows change. A section holding rows of its own reads APPLICABLE unless someone set it otherwise.

## section_verify — Verify section

*read-only*

Read-only validation report for a section on a TaxFile. Runs the same required-field + validation-rule pipeline as the write path against the persisted state — no mutation. Multi-instance sections fan out across every instance; each error is tagged with `instance_id` so findings group per row. Error codes (MISSING_REQUIRED, RULE_VIOLATION, INVALID_PICKLIST_VALUE — a stored value outside a restricted picklist's domain) match the write-path 422 envelope so an agent that branches on codes from a failed write can branch the same way here. RULE_NOT_EVALUATED is a check the platform could not run on the record — a platform fault, never the data's: it holds the Prepare gate until Armada fixes the check, so never change data to clear it; raise a Task naming the check. LINK_REQUIRED additionally reports a family-link precondition: a data-availability switch says a person's figures live on their own file, and no such file is linked yet (fix with spouse_file_create / dependant_file_create).

## Parameters

- **`tax_file_id`** (string; required)
- **`section_name`** (string; required) — Section name.

## section_write — Write section data

*destructive*

Write field values for a section instance on a TaxFile. Pass a dict of {field_external_id: value}. Only fields present are updated; absent fields are unchanged. For multi-instance sections, provide instance_id.

Permissive by default (§23): the write persists once it's structurally storable (known fields, in-bounds values), so an agent can fill a row incrementally without a VALIDATION_FAILED loop. Required-field gaps are NOT enforced here — they surface at the verify boundary (section_verify, taxfile_completeness, and the status gate at Prepare+). Validation rules follow the same posture: in Open/Gather they never block (violations persist as tracked debt, returned in the response's `warnings` and visible at the verify boundary); from Prepare on, a write that INTRODUCES a violation, or empties a required field, is refused while pre-existing debt — violations and gaps alike — rides along in `warnings`. Pass strict=true to force the same inline checks.

NEVER invent or estimate values to satisfy validation or fill a gap: record only what the source document or the taxpayer actually shows. Because writes are permissive, a partial row always saves — a `warnings` entry means the gap is tracked, not that you must close it now. Missing information is a task_create or a question back to the taxpayer, never a guess.

Errors: VALIDATION_FAILED (details list each error); UNKNOWN_FIELD for a key the section does not have; DUPLICATE_FIELD for a field named twice (by two of its spellings), nothing written; NOT_FOUND when instance_id is not a row on this tax file; INVALID_VALUE for a phrase where a number or date belongs; INVALID_PICKLIST_VALUE lists the allowed values; INVALID_REFERENCE for a lookup that names no row on this file; VERSION_CONFLICT when `expected_version` is stale — the row changed since your read, nothing was written. SIN values are masked in the echo.

The response carries the row's new `version`: the next write's `expected_version`, with no re-read.

## Parameters

- **`tax_file_id`** (string; required)
- **`section_name`** (string; required) — Section name.
  Metadata section definition name (e.g., 'CA_T4', 'Tax_File').
- **`instance_id`** (string | null; optional) — Instance UUID (multi-instance).
  Omit for Tax_File sections; required for multi-instance sections (T4, Donation, etc.).
- **`data`** (object; required) — {field_external_id: value}.
  Only fields present in the dict are updated; absent fields are left unchanged. Keys are the field's external_id or its `name` as section_describe and section_read give it (`employment_income`); the metadata's spelling (`Employment_Income`) is taken too.
- **`dry_run`** (boolean; optional) — Preview; write nothing.
  Default false. When true, coerce values and return what would be saved without writing to the DB. Use to preview a write before committing.
- **`strict`** (boolean; optional) — Enforce rules inline.
  Default false. When false, persist as soon as the write is structurally valid (known fields, in-bounds values) — required-field gaps and rule violations never block during Open/Gather, for creates and updates alike; violations are persisted and returned in `warnings`, which are actionable debt, not noise. From Prepare on (strict), writes that INTRODUCE a rule violation or EMPTY a required field are rejected; a required field that was already blank rides in `warnings` instead of blocking an unrelated edit — on a create every firing rule and every gap counts as introduced. When true, enforce the same introduced-only checks inline. Skipped checks surface at the verify boundary (section_verify, taxfile_completeness, status transition to Prepare+).
- **`expected_version`** (string | null; optional) — Row `version` from your read.
  Pass the instance's `version` from your section_read (or the `version` a previous write or instance_create returned). If anyone — a preparer in the app, another agent — saved the row since, the write is refused with VERSION_CONFLICT and nothing is written; the error's details carry the row's `current_version`. Read the section again, see what changed, and re-apply your change only if it still holds — never re-send the same write with the new token to get past the refusal. Omitted, the write overwrites whatever is stored (last write wins). Checked in a dry run too.
- **`printed_sin`** (string | null; optional) — Document's SIN: checked, not stored.
  The SIN printed on the document this record comes from, where it shows one (SR-290). A slip or form never stores a SIN — the file holds the person's once — so this is verify-then-discard: it is compared with the file's SIN and the household spouse's, the answer comes back as `sin_check` (`matches_file`, `matches_spouse`, `mismatch`, `not_a_sin`, `file_has_no_sin`) and goes into the audit record, and the number itself is stored nowhere. `mismatch` adds a SIN_MISMATCH warning: the document may be someone else's — raise a task, never change the file's SIN to match. `matches_spouse` adds SIN_IS_SPOUSES: expected on a spousal-plan receipt, otherwise the spouse's own slip on the wrong file. `file_has_no_sin` adds SIN_NOT_COMPARED: nothing was compared — leave the file's SIN blank and raise a task; never fill it from this document, or the check passes for a number it was just given. The write itself is never refused for it, so the check is a second line and never the first: it runs after the record is written and compares a number only. Whose a document is is settled BEFORE the write, from whom it names: a document that names someone who is not this file's person, spouse or dependant is not recorded from until a person at the firm says whose it is. Omit it where the document shows no SIN.

## source_material_create — Create source material

*additive*

Record a piece of source material (a document or external reference) on a TaxFile — a T4 slip PDF, donation receipt, bank statement, CRA Auto-fill bundle, working paper. Required: tax_file_id, label. Optional: kind (SLIP|RECEIPT|STATEMENT|WORKING_PAPER|CORRESPONDENCE|AFR_IMPORT|OTHER), original_filename, external_ref (firm's system). Document bytes are attached via source_material_request_upload or the REST upload surface, not here — the storage pointer is server-owned. Returns the new source's row; link records to it by setting their `source_material` field via instance_create / section_write.

## Parameters

- **`tax_file_id`** (string; required)
- **`label`** (string; required) — What the document is (max 255).
  A human description, e.g. '2024 T4 from Acme Corp'. Empty labels are rejected.
- **`kind`** (string; optional; one of `SLIP`, `RECEIPT`, `STATEMENT`, `WORKING_PAPER`, `CORRESPONDENCE`, `AFR_IMPORT`, `OTHER`) — Default OTHER.
- **`original_filename`** (string | null; optional) — Max 255.
  The document's original filename.
- **`external_ref`** (string | null; optional) — Firm document-system URL or id (max 1024).
  Pointer into the firm's external document system (URL or external id) when Armada only references rather than stores the document.

## source_material_delete — Delete source material

*destructive*

Delete a source material (row + stored bytes, permanent). Refused while tax records still reference it, and the refusal names them — run with dry_run=true first to see the references and whether the delete would go through. Relink records to another source (their source_material field) or delete them, then retry. Returns the summary (+ dry_run: true in preview mode; `deleted: true` after a real delete). A document that is on the WRONG tax file is not deleted: where the firm has the Unfiled documents list, a person sends it back to that list from the file's Sources tab ('Send back to Unfiled') and files it for the right client there; tell the preparer so.

## Parameters

- **`source_material_id`** (string; required)
- **`dry_run`** (boolean | null; optional) — true previews, naming referencing records.

## source_material_list — List source materials

*read-only*

List source material on a TaxFile, newest first. Optional `kind` filter. Returns each source's id, kind, label, filename, content facts (has_content/content_type/size_bytes), external ref, and provenance (created_by, created_via, uploaded_by) — use the id to link records to their provenance. A document whose contents changed at its source is stored again as a new source that replaces the earlier one, and nothing is overwritten: `replaces` is the id of the earlier copy and `replaced_by` the id of the newer one. Read and link records to the CURRENT copy, the one whose `replaced_by` is null; an earlier copy stays as the record of what was first relied on.

## Parameters

- **`tax_file_id`** (string; required)
- **`kind`** (string | null; optional; one of `SLIP`, `RECEIPT`, `STATEMENT`, `WORKING_PAPER`, `CORRESPONDENCE`, `AFR_IMPORT`, `OTHER`, `None`) — Filter.

## source_material_request_upload — Request document upload

*additive*

Get a short-lived signed URL to upload a document's bytes for a placeholder source material. Use when you (or your orchestrator) hold the actual file: create the source first, then POST the file (multipart field `file`) to the returned upload_url — no auth header needed, the URL is the credential. Validated server-side (25MB cap, PDF/PNG/JPEG/HEIC/CSV/XLSX, and JSON for an Armada T1 file — content sniff) and write-once: a source that already has content is refused. Returns upload_url, method, multipart_field, expires_in_seconds, max_bytes and allowed_content_types.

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

Create the spouse's own TaxFile for a household (or return the existing one — idempotent). Pass any file in the household; the primary is resolved. Requires, on the primary's Marital_status section: marital status Married or Living common-law, blackspark_preparing_partner_s_return = Yes, and partner_last_name (it names the new client). Links both files symmetrically and shares one Family. The partner's SIN is never copied — enter it on the new file. Returns the spouse file's id, client_id, tax_year, status, family_role, family_id and `created` (false when the file already existed). The partner may be a client of the firm already (from an earlier year, or with a file of their own): where a client of the partner's name is on record the call is refused with the candidates. Ask the taxpayer or the preparer, then call again with use_client_id (that client is the partner — the file opens on it, no second client) or confirm_new: true (the partner is somebody else). Never guess between them.

## Parameters

- **`tax_file_id`** (string; required) — UUID of any file in the household; the primary is resolved.
- **`use_client_id`** (string | null; optional) — Open the file on this existing client: the partner.
- **`confirm_new`** (boolean | null; optional) — true: the partner is not the close client.

## task_create — Create task

*additive*

Create a Task on a TaxFile — the record of work owed or a question for a person. Required: tax_file_id, body, actor_kind (AGENT|USER|VALIDATION — who should act). Optional anchors: section_name, instance_object_name + instance_id, due_at. Use this to flag missing data, follow-ups, or items needing human review — never to park a value you invented. **You do not say who raised a task: Armada does, from who is calling.** A task made through this tool is an agent's (`raised_by: agent`), whichever agent it is: a person's own assistant or the firm's. The tool takes no `source`. **A question for the taxpayer or the firm is `actor_kind: USER`**: a person acts on it. The firm's unattended agent's task is always stored as USER (it never raises one for itself), whatever it sends. Returns the persisted task with its anchors and provenance fields.

## Parameters

- **`tax_file_id`** (string; required)
  UUID of the TaxFile this task belongs to.
- **`body`** (string; required) — Short subject line, blank line, details (Markdown).
  The task content. Required; empty bodies are rejected. Write it as a person would file it: the FIRST LINE is the subject, short enough to read in a list (under 80 characters, one thing, no trailing detail); then a blank line; then the details, which may use Markdown (lists, bold, links). A list shows the subject alone, so never put the whole task on one line.
- **`actor_kind`** (string; required; one of `AGENT`, `USER`, `VALIDATION`)
  Who should act on this task (by type, not by named user). AGENT = autonomous agent should resolve. USER = human in the firm. VALIDATION = pipeline auto-resolves on data change.
- **`section_name`** (string | null; optional)
  Optional section anchor (e.g., "T4_Input"). Plain string; sections are metadata, not models.
- **`instance_object_name`** (string | null; optional) — With instance_id.
  Optional instance anchor: the section's data_object of the row this task is about (e.g., "T4" — what section_describe names). Required with instance_id; the pair must name a row on THIS tax file (INVALID_REFERENCE otherwise).
- **`instance_id`** (string | null; optional)
  Optional UUID of the specific instance row, checked against the file at write time. The anchor goes stale if the row is later deleted; the task stays.
- **`due_at`** (string | null; optional) — ISO 8601.
  Optional ISO 8601 datetime for when this is due.

## task_get — Get task

*read-only*

One Task with its thread. The task as `task_list` gives it, and `thread`: every entry oldest first, each with `at`, `by` (a person's name or address, the firm's agent by its name, null for Armada's own lines such as why the task was routed), `channel` (app | assistant | agent | system), `text` and `attachments` (source materials on the task's tax file: id, label, original_filename; read one with the source material tools). Read the thread before acting on a task: a person's reply to a question is there, not in the body. `agent_run` is the visit of the firm's agent this task brought, if any: `state` waiting (owed, not asked for yet), queued, running, finished, failed or stopped. `task_list` carries no thread.

## Parameters

- **`task_id`** (string; required)
  The task's UUID.

## task_list — List tasks

*read-only*

List Tasks on a TaxFile, or with no `tax_file_id` across the whole firm. On a tax file: newest first, every status unless one is given. Across the firm: the OPEN tasks unless another status is given, most recently changed first, 50 a page (`total`, `returned`, `next_offset`; page with `offset`). Filter by status (OPEN|RESOLVED|DISMISSED), actor_kind (AGENT|USER|VALIDATION), `owner` (a person's id from `person_list`, "me" for the signed-in person, "none" for tasks nobody owns), `waiting_on` (client: a person said the firm waits on the client's answer | agent | person | system: a system task is one Armada raises and closes itself) and `q` (the taxpayer's name, the client's code, the task's text or its Section). Each row names its `owner` (id, name, address, role, state) or null, what it is `waiting_on`, who it was `raised_by` (system: Armada itself; person; agent), and its `client` and `tax_year`. Returns rows with all anchors and provenance fields (`creator_key` and `blocks_prepare` mark system tasks, `dismissal_answers` the ones whose question is answered by dismissing them; `platform_notes` are the platform's own dated notes); use this to read what's outstanding or pick the next thing to work on.

## Parameters

- **`tax_file_id`** (string | null; optional)
  A TaxFile's UUID for that file's tasks; leave it out for the firm's.
- **`status`** (string | null; optional; one of `OPEN`, `RESOLVED`, `DISMISSED`, `None`)
  Optional status filter. Across the firm, OPEN when omitted.
- **`actor_kind`** (string | null; optional; one of `AGENT`, `USER`, `VALIDATION`, `None`)
  Optional actor_kind filter.
- **`owner`** (string | null; optional) — id, "me" or "none".
  A person's id (`person_list`), "me", or "none" for unassigned tasks.
- **`waiting_on`** (string | null; optional; one of `client`, `agent`, `person`, `system`, `None`)
  client, agent, person or system.
- **`q`** (string | null; optional)
  Matches the taxpayer's name, the client's code, the task's text and its Section.
- **`offset`** (integer; optional)
  Rows to skip; page with `next_offset`.
- **`limit`** (integer; optional)
  Rows a page; 50 by default across the firm, capped at 200.

## task_note_create — Write a note on a task

*additive*

Write one entry in a Task's thread: a question for the firm, an answer, what was done. Entries are never edited or deleted, so write what should stay. A note needs `text`, an attachment or both; an attachment is a source material ALREADY on the task's own tax file (INVALID_INPUT otherwise). The thread is the conversation: a fact about the taxpayer that a note states and you act on also goes to the file log (`filelog_append`), which is the record of what was decided. A note does not change the task's status, owner or text. Returns the entry.

## Parameters

- **`task_id`** (string; required)
  The task's UUID.
- **`text`** (string | null; optional)
  The note. Plain text.
- **`source_material_ids`** (array | null; optional) — On the task's tax file.
  UUIDs from `source_material_list` of the task's tax file.

## task_update — Update task

*destructive*

Update a Task. All fields optional; unset fields stay the same. Use to flip status (typically OPEN → RESOLVED when an agent finishes the follow-up, or OPEN → DISMISSED for not-applicable items), revise the body, set/change a due date, or give the task to a person (`owner`: an id from `person_list`, or "none" for nobody; anyone at the firm may reassign any task, and the firm's unattended agent may not: it is answered PERMISSION_DENIED). A task a person assigned stays with whoever they chose. `waiting_on_client` says the firm has asked the client and the task waits on their answer (true), or no longer does (false): a person's to say, refused to the firm's unattended agent; the due date is then the day to follow up. `hand_to` says who the task waits on now: "agent" hands it back to the firm's agent (a person's act; it also ends waiting on the client), "person" hands it to the firm's people, which is how an agent that cannot finish asks: write the question with `task_note_create` FIRST, then hand it. Each writes a line in the task's thread, and so does a new owner (who gave it to whom). A task that already waits there is not changed and gains no line: the answer then carries `not_changed`, a sentence saying why (a task waiting on the client stays so when handed to "person"; `waiting_on_client: false` ends it, a person's to say). A system task is nobody's to hand (INVALID_INPUT). Handing a task starts nothing by itself. A changed body keeps the earlier wording as a dated note in `platform_notes`. Status transitions are unrestricted in v1 — RESOLVED → OPEN is legitimate. System tasks (creator_key set, source=SYSTEM) are managed by the task-creator engine: it auto-resolves them when the underlying condition clears and reopens them if it returns — DISMISS one only on explicit human instruction (dismissal permanently suppresses that task). A person's note in the task's own thread saying that what it flags is correct ("these are two separate slips, not duplicates") IS that instruction: log the ruling in the file log (`filelog_append`, a DECISION naming who said it), reply on the task, then DISMISS. Never RESOLVE a system task for that: Armada reopens it at its next check. ONE EXCEPTION, marked on the task: `dismissal_answers: true` means the task asks a question whose 'no' leaves nothing to record on the file (the moving-expenses question on a move between provinces). When the taxpayer has answered it so, write the answer to the file log (`filelog_append`, a DECISION entry) and DISMISS the task yourself: that is its answer, and leaving it open holds the file in Gather. Never dismiss one to pass the gate without the taxpayer's answer.

## Parameters

- **`task_id`** (string; required)
  The task's UUID.
- **`status`** (string | null; optional; one of `OPEN`, `RESOLVED`, `DISMISSED`, `None`)
  Optional new status.
- **`body`** (string | null; optional) — New body; empty is rejected.
  Optional new body. Empty strings are rejected.
- **`due_at`** (string | null; optional) — ISO 8601.
  Optional ISO 8601 due date. Send empty string to leave unchanged.
- **`clear_due_at`** (boolean | null; optional)
  true removes the task's due date (not together with due_at).
- **`owner`** (string | null; optional) — id or "none".
  Give the task to this person (an id from `person_list`), or "none" to leave it with nobody.
- **`waiting_on_client`** (boolean | null; optional)
  true: the task waits on the client's answer. false: it no longer does.
- **`hand_to`** (string | null; optional; one of `agent`, `person`, `None`)
  "agent" or "person": who the task waits on now.

## taxfile_completeness — Tax file completeness report

*read-only*

File-level rollup of completeness for a TaxFile. For each section that has data or is metadata-required, returns instance count, missing-required + rule-violation counts, and a coarse status (empty/complete/incomplete/not_applicable/to_confirm). `to_confirm`, and `carried_from` on a row, mean the Section holds answers carried from that year's return which nobody has confirmed for this year: ask the taxpayer and write this year's answer (the same value included), or a person confirms them in the app; never write a value back only to clear it. Such a Section holds the move to Prepare. Rule violations count once each, attributed to the section owning the violated field; unowned ones come back in file_rule_violations. Also includes the count of open Tasks on the file and `warnings`, the count of WARNING Notices on the file (per section too; read them with notice_list). Optional empty sections are filtered out so the response is signal-dense. A Notice is the platform's own observation and is INFORMATION, not an instruction: NEVER change or "fix" data to make a Notice go away, and never repeat one in a Task — the platform removes it itself when the condition no longer holds. What you yourself want on record is a Task (work owed), never a Notice.

## Parameters

- **`tax_file_id`** (string; required)

## taxfile_create — Create tax file

*additive*

Open a brand-new TaxFile for a client (from client_list or client_create). Required: client_id, tax_year. Creates Taxpayer files only — a spouse or family member's file is created with spouse_file_create / dependant_file_create, which wire the household links and seed identity. One file per (client, year) — a spouse is their own Client — duplicates are rejected with the existing file's id so the caller can continue in it. New files start at status Open; use taxfile_update_status to move into Gather when intake begins. Returns the same headline shape as taxfile_list rows; a file born with a province outside the supported set carries a `warnings` note on day one (the same note the write path returns), never a refusal.

## Parameters

- **`client_id`** (string; required) — Client UUID (client_list / client_create).
- **`tax_year`** (integer; required) — Tax year, e.g. 2025.
- **`family_role`** (string | null; optional; one of `Taxpayer`, `None`) — Taxpayer only (the default).
  A spouse or family member's file is created through spouse_file_create / dependant_file_create, which wire the household links and seed identity.

## taxfile_delete — Delete tax file

*destructive*

PERMANENTLY delete a TaxFile and everything inside it — every section row, section state, source material, and task. There is no undo and no archive. Only call this on an explicit human instruction naming the file; a file you merely suspect is wrong or duplicate is a task_create, never a delete. ALWAYS call with dry_run=true first and show the human the cascade counts before the real call. Guards (server-enforced): files at Prepare or later can only be deleted by an admin; a prepare-locked file refuses in every case; a TAXPAYER's file refuses (CONFLICT) while the spouse's or a dependant's file of the household exists — a family file is never deleted with the taxpayer's; the refusal names those files and their ids, each to be deleted first on its own instruction, under its own status tier. Returns {id, label, deleted: {Model: n}} (+ dry_run: true in preview mode).

## Parameters

- **`tax_file_id`** (string; required) — UUID of the TaxFile to delete.
- **`dry_run`** (boolean | null; optional) — true previews the cascade without deleting.
  Call with dry_run=true FIRST and show the human what would be destroyed.

## taxfile_export — Export an Armada T1 file

*additive*

Render a tax file as the Armada T1 file — one JSON document carrying the whole file: every section, instance and field in the names section_describe publishes, the section states, tasks, file log and source-material index — with nothing omitted. Its schema for the year is references/armada-t1-file-<year>.schema.json in this skill, and live at GET /api/tax/file-format/schema?tax_year=<year>. Returns a signed 15-minute download link; `members` lists each file the document carries. The document carries every SIN in clear, so the export is a write-class call the user confirms, never a silent read; it changes nothing on the file (one audit event per file it carries). `manifest` and `written_with_note` are always empty here: every value has a home in the native document.

## Parameters

- **`tax_file_id`** (string; required)
- **`scope`** (string; optional; one of `household`, `file`)
  'household' (default) writes the primary file with its spouse's and family members' files as one document; 'file' writes this file alone. Each file in the document imports against its own tax file.

## taxfile_get — Get tax file

*read-only*

Fetch a TaxFile by UUID. Returns identity (year, status, version, prepare-lock state), family relations (role, family, spouse), embedded client identity, residency (tax_province, residency_type), marital status, key dates (date_of_birth, date_of_death), tax_return_prep_required, gather progress (gather_completed) and timestamps. Cross-firm or unknown UUIDs surface as NOT_FOUND so existence never leaks across tenants. Headline only — use section_list + section_read for section-level data.

## Parameters

- **`tax_file_id`** (string; required)

## taxfile_import — Import an Armada T1 file

*destructive, idempotent*

Read an Armada T1 file into a return: a stored upload on the named tax file, or the document passed as `document` — and WITHOUT a tax_file_id, when the firm received it with no file in hand: the taxpayer's file is found (external id, SIN, or name and date of birth) or opened (create=true), see the tax_file_id note. ALWAYS call with dry_run=true first and show the human the counts: `fields_written` is what would change, `fields_unchanged` what the return already holds. Never overwrites a value the return already holds — differing values come back as conflicts and change nothing unless a human explicitly says the file wins (overwrite=true). A field this year's metadata lacks is in `skipped`, never written silently (`metadata_stamp_matches` false means the document was written against another metadata version). The document's file log and source-material index are never imported, its tasks not yet — each is reported in `not_imported` with the reason; a preparer's applicability decisions are imported.

A HOUSEHOLD document (scope household) imported against the taxpayer's file imports the household: the primary first, then the spouse's and each dependant's file — found, or opened through the family services and imported. Run dry_run=true first: it is the real run rehearsed and rolled back — it lists what a real run would open (`household[].action = would_create`, no id) with the counts each of those files would take, and leaves nothing behind. A member whose gate does not hold (marital status, the firm preparing the partner's return, dependent_for_support, a collection flag) is reported with the gate's own words — fix the taxpayer's answers on the file, then import again.

## Parameters

- **`tax_file_id`** (string; optional) — TaxFile UUID; omit with `document` to find/open it.
  The file to import into. With it, pass source_material_id (a stored upload on that file) or document (the content). WITHOUT it — an Armada T1 file received with no file in hand (SR-240) — pass document: the taxpayer the document names is looked up in the firm's files for its tax year by the client's external id, the SIN, or last name + first name + date of birth, and `target` in the answer says what was found: `matched` (import goes there), `matched_locked` (that file is in Review or later and takes no data — only a new file remains), `suggested` (a name alone; nothing confirms the person — import into it ONLY by naming it as tax_file_id, after the human agrees), `would_create` (no match; a real run opens the client and a Gather file when create=true, stores the document on it as source material, then imports the household). ALWAYS dry_run first and show the human the target; a real run with no decision to make is refused with INVALID_INPUT.
- **`source_material_id`** (string; optional) — Stored upload on tax_file_id.
  UUID of the SourceMaterial holding the Armada T1 file. Upload it first with source_material_create + source_material_request_upload; it must belong to tax_file_id. Either this or document, not both.
- **`document`** (string; optional) — Armada T1 file JSON, when not stored.
  The Armada T1 file's JSON, as text. Use it for a document that is not stored on a file yet — a received file, with no tax_file_id. On a real run the bytes become a source material on the file they were imported into, so provenance is kept. For a large household document already saved beside the file, prefer the upload route (source_material_request_upload) and source_material_id.
- **`create`** (boolean; optional) — Without tax_file_id: open a new client + file.
  Without tax_file_id, a real run opens a new client and a Gather file for the document's taxpayer when no file matches (or the match is locked) — only on the human's explicit instruction, never to get past a `suggested` match: that is a file to name or a client to confirm first. It never opens a second client for a person the firm already has: where the document's SIN is another client's, the import is refused whole, naming that client and their file. A file at Review or later is moved back to Gather and imported into; tell the person that.
- **`overwrite`** (boolean; optional) — Replace held values; default false.
  Replace values the return already holds. Default false, which reports them as conflicts and changes nothing — only set this on an explicit human instruction that the file wins.
- **`dry_run`** (boolean; optional) — Report only; run first.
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

## taxfile_separate — Separate household

*destructive*

Give a spouse's or a family member's file its own household (the inverse of spouse_file_create / dependant_file_create): a spouse separating, a dependant who files as a taxpayer now (18), or the repair of a file whose taxpayer's file is gone (the files list shows those with no taxpayer's file). The file gets a new Family for its year and the Taxpayer role; the spouse link is cleared on both files (the taxpayer's Marital_status answers are the human's to update — the platform sets nothing there); EVERY dependant row that opened this file is REMOVED from the household's files — no support claim survives on a file outside the family — so the one-way projection ends and the identity the row projected is the file's own now; section states recompute for the new role. One file-log entry on the file. Only on an explicit human instruction; ALWAYS dry_run=true first and show the human what would be removed and cleared — a dry run is the real run rehearsed and rolled back. Refused (CONFLICT): a taxpayer's file (it is its own household; the others separate from it), a prepare-locked file, the file or the taxpayer's linked to an iFirm return (a couple is one document — ifirm unlink first). Past Gather only an admin may separate (PERMISSION_DENIED). Returns {id, label, previous_role, previous_family_id, new_family_id (null on a dry run), primary_tax_file_id, spouse_link_cleared, dependant_rows_removed: [{id, on_tax_file_id, on}], section_states} (+ dry_run: true).

## Parameters

- **`tax_file_id`** (string; required) — The spouse's or member's TaxFile UUID.
- **`dry_run`** (boolean | null; optional) — Rehearse only; run first.
  Call with dry_run=true FIRST and show the human what the separation removes and clears.

## taxfile_update_status — Update tax file status

*destructive*

Move a TaxFile to a workflow status (Open → Gather → Prepare → Review → File → Closed; any direction). Open and Gather are ungated. Advancing to Prepare or beyond first reconciles system tasks and Notices, then runs the completeness gate and refuses with one error per cause: INCOMPLETE_FOR_STATUS (a missing required field, a rule violation, an APPLICABLE section still empty — fill it or set NOT_APPLICABLE — a Section still to confirm, rule `to_confirm_gate`: it holds last year's answers, cleared by this year's answer from the taxpayer written to it, by a person's Confirm in the app, or, where it is not Required, by NOT_APPLICABLE — or, on a taxpayer's file, family_member_gather_incomplete for each same-year family member whose return the firm prepares and whose own gather is not done) and BLOCKED_BY_TASKS (an open blocking system task; fix the data it points at — only a human dismisses one, except a task that reads `dismissal_answers: true`, which you dismiss once the taxpayer's 'no' is in the file log). Writes nothing else; a refusal leaves the file where it was. Past Gather, input writes turn strict.

Review, File and Closed freeze the return: every write to its data — section writes, instances, applicability, Taxprep import, spouse and dependant files — is refused with CONFLICT until the file is moved back to Prepare or Gather (moving back into Prepare passes the gate again). The file log, tasks and source materials stay open on a frozen file.

Returns {tax_file_id, status, previous_status} on success. An unknown status is INVALID_INPUT listing the valid ones.

## Parameters

- **`tax_file_id`** (string; required)
- **`status`** (string; required) — Open, Gather, Prepare, Review, File or Closed.
  The new status. Validation rules fire on save; an invalid transition is VALIDATION_FAILED with structured details.

## us_state_list — List US states

*read-only*

List US state codes (the picklist behind TaxFile.state_code). Used on cross-border returns where the mailing address is in the United States. Returns {states: [{code, name}], total}.

## Parameters

None.

## whoami — Who am I

*read-only*

Returns `user_id`, `username`, `email`, `organization_id`, `organization_name`, `principal_kind` (USER for a signed-in person's session, AGENT for an MCP connector acting for one), `unattended` (true only for the firm's own agent account, which works with nobody present: where a step says to ask a person, it raises a task instead) and `deployment`: `environment` (`production`, `staging`, `development`, or `unknown` when the server did not identify itself), `app` (the slug), `public_url` (where people reach it) and `build` (the immutable build identifier, also in the server's initialize instructions and at /health/).

Production, staging and a developer's machine look identical from the tool surface; the deployment block is the one fact only the server can supply truthfully. State the environment and the public URL back to the user before the first write of a session, and treat `unknown` — or an older server with no `deployment` at all — as a reason to ask, never to assume production.

`features` is the firm's map of this server: `granted` (the feature keys the firm holds here), `tools` (the tools each one opens), `directory` (the reference file of each, beside the core) and `parts`. A part is something a tool the firm holds checks inside itself — one kind of document it reads, one outlet it sends to: `what` it is, `enabled` true or false, and the `tools` that check it. Do not offer or attempt a part that is off: the call is refused, and the refusal says who enables it. A feature the firm does not hold is named nowhere in the map.

`attention` lists what at the firm is waiting on a person, as this app reports it: each item a `kind`, a `what` written to be said as it stands, and `since`. It is empty when nothing waits. Tell the user what it holds once, at the start of a session, before the work they asked for; do not act on an item unasked.

## Parameters

None.
