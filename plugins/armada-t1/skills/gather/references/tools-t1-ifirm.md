# Armada t1 — MCP tool directory: feature `t1-ifirm`

Build: 1.12.0-910-294e60f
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
- **`search`** (string; optional) — Client code or name (a SIN also matches).

## taxfile_pull — Pull from iFirm

*destructive, idempotent*

Take what changed in the file's linked CCH iFirm return into Armada. ALWAYS dry_run=true first and tell the preparer what will be taken and held back.

Each cell is compared with the last sync: changed only in iFirm → `taken` (with `by`, the iFirm user who changed it); changed only in Armada → left for the next push (`armada_newer`); changed on both sides → `held_back` with both values, nothing overwritten — the preparer decides. iFirm's own calculations are never taken. A slip a preparer added in iFirm arrives as a new record (`instances_created`). `skipped` lists cells Armada could not take, with the reason (a retired field, a value the field cannot hold, a Prepare-gate refusal). The file must be editable and already linked (push it, or ifirm_return_link).

A couple is pulled together, whichever file is named: the spouse's return comes into the spouse's file (`spouse` in the result). When iFirm holds a coupled spouse and Armada has no spouse file for the household, the pull creates one through the usual gate — recording that the firm is preparing the partner's return, as the couple in iFirm says — and takes the spouse's return whole (`spouse_file_created`); `notes` say what happened or why it could not.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`dry_run`** (boolean; optional) — Report what would change; write nothing.

## taxfile_push — Push to iFirm

*destructive, idempotent*

Send a tax file's values into the firm's CCH iFirm Taxprep return, cell by cell, over iFirm's Web API — the same values the Taxprep CSV export carries, without a file. Needs the firm's iFirm connection (an admin adds it in Armada's Settings; if the result says it is missing, tell the preparer that, do not ask for a key).

The first push finds the client's return by SIN; else creates this year's return for the client's iFirm contact (its code remembered from an earlier year, or found on last year's return); then links the file to it. Later pushes use the link. A client iFirm does not hold at all is created only when the firm's iFirm setting allows it — by default it is link-only, and the result says to add the client in iFirm (or give their client_code); tell the preparer exactly that.

Values iFirm carried forward from last year that nobody edited there give way to Armada's current answers.

**Nothing a person did in iFirm is overwritten.** Each cell is compared with what the last push left there: a value a preparer entered or changed in iFirm, or built from a breakdown, comes back in `held_back` with both values and is left alone — read those to the preparer; they decide, in iFirm or here. A cell Taxprep computes from other entries (T4 boxes 24/26 from box 14, the partner-self-employed box) is never written over its calculation — it comes back in `held_back` as calculated, because a write there would be an override only iFirm can lift; on a new slip such a cell is checked after the slip's other boxes are written and taken only where Taxprep left it (a dry run says so).

**A return this push creates is pre-filled by iFirm from the contact** (name, SIN, date of birth, address, marital status…): cells that already agree with Armada come back in `prefilled_from_contact`, not `written` or `unchanged`; a differing one is in `held_back` with both values. A dry run before the return exists counts those cells as writes and says which will be pre-filled instead.

Report every list: `written` (the count; the cells themselves — cell, section, field, box, cleared — are under `written_cells`, the first 150 with `not_listed` for the rest), `prefilled_from_contact`, `held_back`, `refused` (cells iFirm rejected, with iFirm's reason), `not_taken` (cells iFirm accepted but reads back differently — Taxprep recalculated them; say so, the value is not in iFirm), `omitted` (what Armada holds that has no iFirm cell — the same manifest as the CSV export; never imply those reached iFirm), `written_with_note`, and `notes` (a slip deleted here leaves an empty copy in iFirm the preparer must delete; slips added after copies a preparer keyed in iFirm may be duplicates).

**A couple is pushed together**, whichever file is named: the taxpayer's file as the iFirm document's main return and the spouse's file as the coupled spouse on THAT document (the result's `spouse` carries the spouse's own report; `notes` say when the spouse's return was coupled). The first push couples the spouse's existing iFirm return by SIN, or creates one to couple from (same rules as the taxpayer's — `spouse_title` / `spouse_client_code` when asked); a couple the preparer already made in iFirm is used as found, and a couple made the other way round there is followed. The spouse's separate return is moved to iFirm's recycle bin once copied, unless the firm's iFirm setting keeps it (the notes say which) — iFirm itself leaves that original beside the couple; never uncouple in iFirm, that moves the spouse's return into a document of its own. Repeating a push with nothing changed changes nothing.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID.
- **`dry_run`** (boolean; optional) — Report what would change; write nothing.
  ALWAYS push with dry_run=true first and tell the preparer what will be written, held back and omitted before the real call. A dry run reads iFirm but changes nothing there or here; when the client has no return yet it says one would be created.
- **`title`** (string; optional; one of `Mr`, `Mrs`, `Ms`) — Only to create a new iFirm client.
  Needed only when iFirm has no client with this SIN, the firm allows creating iFirm clients, and the push must create one (the error says so). Armada does not record a title: ASK the preparer — never infer it from a name.
- **`client_code`** (string; optional) — The client's iFirm code, when asked for.
  The client's code in iFirm. Needed when iFirm already has a contact with this SIN but no return for this year or last (the error says so), or when creating a client in an iFirm that does not number new clients itself.
- **`spouse_title`** (string; optional; one of `Mr`, `Mrs`, `Ms`) — Only to create the spouse's iFirm client.
  As `title`, for the spouse's iFirm client — the error names which is needed.
- **`spouse_client_code`** (string; optional) — The spouse's iFirm code, when asked for.
  As `client_code`, for the spouse.
