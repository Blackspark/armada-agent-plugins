# Armada t1 — MCP tool directory: feature `t1-ifirm`

Build: 1.14.0-1025-f23da61
Tools: 4
Feature: t1-ifirm

These tools exist only for a firm granted the `t1-ifirm` feature at Armada ID. A tool listed here that is not on your tools/list is not yours in this session: the firm has not enabled the feature, and nothing in this file applies. `whoami` says which features the firm holds and which directory files to read.

## ifirm_return_link — Link an iFirm return

*additive, idempotent*

Link a CCH iFirm return to Armada: finds the Armada client by the iFirm client code (or creates the client from iFirm's name, SIN and birth date), finds or creates its tax file for that year, and links them. Then run taxfile_pull (dry_run first) to bring the return's values in. Linking twice returns the existing link. A coupled spouse is not linked here: the pull creates the spouse's file and takes their return — the result's notes say so.

## Parameters

- **`document_id`** (string; required) — The iFirm return's document_id.

## ifirm_return_list — List iFirm returns

*read-only*

List the firm's T1 returns in CCH iFirm for a tax year: document_id, client code, name, iFirm status, whether a spouse is coupled, and `linked_tax_file_id` — the Armada file it is linked to, or null. Use it to start from iFirm: find the client's return, then ifirm_return_link it. No SIN is returned.

## Parameters

- **`year`** (integer; required) — Tax year.
- **`search`** (string; optional) — A WHOLE client code, or part of a name (a SIN also matches). iFirm does not match the start of a code: `A1042` finds its return, `A10` finds none.

## taxfile_pull — Pull from iFirm

*destructive, idempotent*

Take what changed in the file's linked CCH iFirm return into Armada. ALWAYS dry_run=true first and tell the preparer what will be taken and held back.

Each cell is compared with the last sync: changed only in iFirm → `taken` (with `by`, the iFirm user who changed it); changed only in Armada → left for the next push (`armada_newer`); changed on both sides → `held_back` with both values, nothing overwritten — the preparer decides. iFirm's own calculations are never taken. A slip a preparer added in iFirm arrives as a new record (`instances_created`). `skipped` lists cells Armada could not take, with the reason (a retired field, a value the field cannot hold, a Prepare-gate refusal). The file must be editable and already linked (push it, or ifirm_return_link).

A couple is pulled together, whichever file is named: the spouse's return comes into the spouse's file (`spouse` in the result). When iFirm holds a coupled spouse and Armada has no spouse file for the household, the pull creates one through the usual gate — recording that the firm is preparing the partner's return, as the couple in iFirm says — and takes the spouse's return whole (`spouse_file_created`); `notes` say what happened or why it could not. A dependant's own return that iFirm holds linked on the document comes into the dependant's own file (`dependants` in the result, one report each); the pull creates no file for a dependant. A medical row found on a dependant's own return is recorded on that file with `entered_on_own_return` Yes.

## Parameters

- **`tax_file_id`** (string; required)
- **`dry_run`** (boolean; optional) — Report what would change; write nothing.

## taxfile_push — Push to iFirm

*destructive, idempotent*

Send a tax file's values into the firm's CCH iFirm Taxprep return, cell by cell, over iFirm's Web API — the same values the Taxprep CSV export carries, without a file. Needs the firm's iFirm connection (an admin adds it in Armada's Settings; if the result says it is missing, tell the preparer that, do not ask for a key).

The first push finds the client's return by SIN, and checks it is the same person's before anything is linked or written: by the last name, and where that differs by the date of birth (a note then says both names). Where neither agrees the push is refused, a dry run too, naming whose return iFirm holds under that SIN: read that to the preparer, who corrects the SIN, the name or the date of birth on one side; never change one yourself to get past it. Where iFirm has no return for the SIN the push creates this year's return for the client's iFirm contact (its code remembered from an earlier year, or found on last year's return); then links the file to it. Later pushes use the link. A client iFirm does not hold at all is created only when the firm's iFirm setting allows it — by default it is link-only, and the result says to add the client in iFirm (or give their client_code); tell the preparer exactly that.

Values iFirm carried forward from last year that nobody edited there give way to Armada's current answers.

**Nothing a person did in iFirm is overwritten.** Each cell is compared with what the last push left there: a value a preparer entered or changed in iFirm, or built from a breakdown, comes back in `held_back` with both values and is left alone — read those to the preparer; they decide, in iFirm or here. A cell Taxprep computes from other entries (a line's total, a slip box Taxprep works out) is not written over its calculation — it comes back in `held_back` as calculated, because a write there would be an override only iFirm can lift; on a new slip such a cell is checked after the slip's other boxes are written and taken only where Taxprep left it (a dry run says so).

**The exceptions are the tax team's rulings, each said in the report with its reason.** A figure a slip PRINTS and Taxprep also computes (a T4's boxes 24 and 26) goes on the return as printed, and is written ONLY where it differs from Taxprep's own figure: there it is listed in `written_cells` with a note that the cell overrides a Taxprep calculation and why. Where the two agree nothing is written, since a write would mark the cell overridden; a box the slip leaves blank sends nothing. Where such a box is blank on the file and iFirm still holds a figure written over the calculation (an earlier push's, or a person's), it comes back in `held_back` saying so: nothing is sent, since an empty value would leave the box overridden at zero, and only a person can remove the override in iFirm. Never tell a preparer those boxes are held back, and never try to establish why a slip's figure differs from box 14: record what the slip prints.

**A return this push creates is pre-filled by iFirm from the contact** (name, SIN, date of birth, address, marital status…): cells that already agree with Armada come back in `prefilled_from_contact`, not `written` or `unchanged`; a differing one is in `held_back` with both values. A dry run before the return exists counts those cells as writes and says which will be pre-filled instead.

Report every list: `written` (the count; the cells themselves — cell, section, field, box, and the `value` sent, or `cleared` for a cell emptied — are under `written_cells`, the first 150 with `not_listed` for the rest; a SIN's value reads `(a SIN)`), `prefilled_from_contact`, `held_back`, `refused` (cells iFirm rejected, with iFirm's reason), `not_taken` (cells iFirm accepted but reads back differently — Taxprep recalculated them; say so, the value is not in iFirm), `omitted` (what Armada holds that has no iFirm cell — the same manifest as the CSV export; never imply those reached iFirm), `written_with_note`, and `notes` (a slip deleted here leaves an empty copy in iFirm the preparer must delete; slips added after copies a preparer keyed in iFirm may be duplicates).

**A couple is pushed together**, whichever file is named: the taxpayer's file as the iFirm document's main return and the spouse's file as the coupled spouse on THAT document (the result's `spouse` carries the spouse's own report; `notes` say when the spouse's return was coupled). The first push couples the spouse's existing iFirm return by SIN, or creates one to couple from (same rules as the taxpayer's — `spouse_title` / `spouse_client_code` when asked); a couple the preparer already made in iFirm is used as found, and a couple made the other way round there is followed. The spouse's separate return is moved to iFirm's recycle bin once copied, unless the firm's iFirm setting keeps it (the notes say which) — iFirm itself leaves that original beside the couple; never uncouple in iFirm, that moves the spouse's return into a document of its own. Repeating a push with nothing changed changes nothing.

**A dependant whose own return the firm prepares is pushed with the household** ("Tax return preparation required" is Yes on the dependant's row, and the dependant has a tax file): the return is linked on the taxpayer's iFirm document as a return of its own, as iFirm's "Add dependant" does, found by SIN or created (`dependants` when asked). The result's `dependants` carries each one's own report, in the shape of `spouse`. iFirm keeps that dependant's row of the Family Profile itself, so none of it is written. A dependant recorded as Married or Living common-law is not linked, iFirm does not process such a return, and one with no SIN is not either: `notes` say whose return was NOT sent and why, and the household's push goes on. A medical record on a dependant's file goes on the taxpayer's return with the dependant as the patient, unless the record's `entered_on_own_return` is Yes, and then on the dependant's own return only. That answer says where the firm's return holds the row: the pull sets it, a preparer changes it to move a record, and nobody is asked it at intake.

**Push one file at a time.** Every push of a firm shares one iFirm request limit, and pushes sent together run into it. A push the limit stops answers UPSTREAM_ERROR with how far it got (nothing written, or how many cells were sent) and makes no report; do as it says, wait and push the same file again: it carries on from what iFirm holds and doubles nothing. Read the second push's report to the preparer as the push's result.

**A file with a mailing address outside Canada** goes with no province, and one push is enough. iFirm gives a new client's record a province of its own, so where the push creates the iFirm client it makes the return a second time and moves the first, which holds nothing, to iFirm's recycle bin: the `notes` say so (a dry run says it will), and the Province is reported as cleared. Read that note to the preparer, who will find one return in the bin. Only where a note says the Province may appear when the return is first opened (a return made before this, never opened) does a second push clear it.

## Parameters

- **`tax_file_id`** (string; required)
- **`dry_run`** (boolean; optional) — Report only; write nothing.
  ALWAYS push with dry_run=true first and tell the preparer what will be written, held back and omitted before the real call. A dry run reads iFirm but changes nothing there or here; when the client has no return yet it says one would be created.
- **`title`** (string; optional; one of `Mr`, `Mrs`, `Ms`) — Only to create a new iFirm client.
  Needed only when iFirm has no client with this SIN, the firm allows creating iFirm clients, and the push must create one (the error says so). Armada does not record a title: ASK the preparer — never infer it from a name.
- **`client_code`** (string; optional) — iFirm client code, when asked.
  The client's code in iFirm. Needed when iFirm already has a contact with this SIN but no return for this year or last (the error says so), or when creating a client in an iFirm that does not number new clients itself.
- **`spouse_title`** (string; optional; one of `Mr`, `Mrs`, `Ms`) — To create the spouse's client.
  As `title`, for the spouse's iFirm client — the error names which is needed.
- **`spouse_client_code`** (string; optional) — The spouse's, when asked.
  As `client_code`, for the spouse.
- **`dependants`** (array of object; optional) — Per dependant, when asked: tax_file_id, title, client_code.
  As `title` and `client_code`, for a dependant whose own return is linked: one object a dependant, `{"tax_file_id": <the dependant's own tax file>, "title": "Mr" | "Mrs" | "Ms", "client_code": ...}`, the last two as asked. The error that asks for one names the dependant and carries that file's id; keep the objects already given when another dependant is asked for.
