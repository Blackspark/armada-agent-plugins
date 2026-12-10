# Armada t1 — MCP tool directory: feature `t1-taxprep`

Build: 1.14.0-1025-f23da61
Tools: 2
Feature: t1-taxprep

These tools exist only for a firm granted the `t1-taxprep` feature at Armada ID. A tool listed here that is not on your tools/list is not yours in this session: the firm has not enabled the feature, and nothing in this file applies. `whoami` says which features the firm holds and which directory files to read.

## taxprep_export — Export to Taxprep

*additive*

Render a tax file as a Personal Taxprep import CSV and return a short-lived download link. The file's header path decides what Taxprep does on import: a path it resolves merges into the existing return; otherwise Save As creates a new one. Pass client_folder (the preparer's Taxprep Client folder) once — it is remembered per preparer and tax year — or client_path for one explicit file; the response's import_mode says which import Taxprep will offer. Returns a manifest of every field that did NOT make it into the file, with a reason for each; read it to the preparer, because a box that exported as nothing looks exactly like a box the taxpayer did not have. A line that names no cell and repeats across slips is one line with `instances`. A reason that begins 'not written by design' (a slip's own year, the recipient's name and address as printed, a box recorded as blank) or says Taxprep calculates the cell is not a miss and nothing is to be keyed for it: say so once, do not read each one out. Every export leaves one entry in the file log of each return it carries (who, the rows written, the fields held back); `filelog_list` shows it. `written_with_note` is the other list: values that DID reach the file with a caveat (a Taxprep calculation overridden, a date never round-tripped, a box's sub-amount detail left to the preparer) — mention them, never as missing. It also carries the PRE-FLIGHT lines (SR-035): Taxprep's own data rules the harvest captured — T4 box 42 over box 14, T4A 126+162 over 032, T3 31+35+46+47 over 26 — checked before the file is made; a failing one is written and the line says Taxprep will ask to confirm it on import. A Reject-class rule (Taxprep refuses the value outright) refuses the export instead, naming the slip and the rule; none is active today — the only one ever observed is Québec's enterprise number. Set include_family to write the spouse's return into the same file, the way a coupled Taxprep client file holds them; dependants live on the taxpayer's own return and export either way.

The file is not the whole return. The registry binds the slip sections, identification and the three STATEMENTS (T2125, T776, T777 — their lines, identification blocks, home-office and vehicle charts, and the CCA grid: each CCA row under a statement is one class container in Taxprep, its cost and acquisition date written only for a new acquisition); anything outside it is reported in the manifest rather than quietly omitted: a section the registry does not bind that holds values is one manifest line, 'not written: this form is not in the Taxprep registry', and the preparer enters it in Taxprep. A slip whose boxes are lines (the T5013's box entries) is written box by box onto its slip's cells; a line whose box has no Taxprep cell, two lines for one box, or a line's country/province code is a manifest line naming the box. Tell the preparer to run File > Import on the downloaded file.

**The header path decides what that import does**, so `import_mode` in the result is not a detail — say which one they are getting:

- 'merge' — the file names a real client file. Taxprep creates it if it is absent, and if it exists offers "Add data to the existing file", which updates in place: returns not in the file survive, slips update rather than duplicate. This is the only route to updating an existing return.
- 'save_as' — we hold no Client folder for this preparer, so the header is a bare label Taxprep cannot resolve. The import can only create a new file or replace one wholesale, and prompts every time. When you see this, ask them for their Client folder and pass it as client_folder; we remember it and every later export merges.

Do not tell a preparer to open the return first. An import writes the client file and opens nothing — but a return left OPEN silently changes the import to a single segment, which on a coupled file is a run that looks like it worked and did not.

With include_family, the spouse's return rides in the same file under its own header tag. `members` says which returns went in and how many cells each contributed — name them to the preparer, because that file carries every one of those SINs. Dependants are not on that list and are not missing: Taxprep keeps the family on the taxpayer's own return, so a dependant exports as part of it whether or not include_family is set.

**The number format must match the preparer's Taxprep.** Column breaks and the decimal separator are a setting of their install, asked once per tax year (column_breaks + decimal_separator) and remembered — there is no default. `format_check` in the result says what the file was written in and what a mismatch leaves behind; read it to the preparer with the download: an 'Invalid file' import still creates the client file the header names, empty, and that file must be deleted before the next import.

Not a read: the CSV carries a cleartext SIN, so the export is a write-class call the user confirms. It changes nothing on the file (audit event only).

## Parameters

- **`tax_file_id`** (string; required)
- **`client_folder`** (string; optional) — Taxprep Client folder.
  The preparer's Taxprep Client folder, as a full Windows path (typically C:\Users\<them>\Documents\Wolters Kluwer\T1 Taxprep <year>\Client). We remember it per preparer AND tax year (Taxprep keeps one Client folder per year), so ask for it ONCE per year: omit this argument, and if the result comes back with import_mode 'save_as' and an empty client_folder, we hold none for them — then ask, and pass it here. The filename is composed; only the folder is theirs to give.
- **`client_path`** (string; optional) — Overrides client_folder.
  Escape hatch: the entire header string, folder and filename both. Prefer client_folder. Do not construct one by hand.
- **`language`** (string; optional; one of `en`, `fr`) — Taxprep language.
  The language of the return's header in Taxprep (en or fr). Defaults to en. It does NOT decide the number format any more — see column_breaks.
- **`column_breaks`** (string; optional; one of `comma`, `semicolon`)
  With decimal_separator: the preparer's Taxprep Import/Export > Editing options (Column breaks: comma or semicolon; Decimal separator: period or comma). A per-install setting — Taxprep refuses a file written in the other format as 'Invalid file'. There is NO default: the first export of a tax year without them is refused (INVALID_INPUT, saying what to ask). Ask the preparer to read both off that screen — never guess them from the language or the year — and pass both; we remember them per preparer and tax year, so omit them after that. Pass them again when an import came back 'Invalid file'.
- **`decimal_separator`** (string; optional; one of `period`, `comma`)
  See column_breaks — always given together.
- **`include_family`** (boolean; optional) — Spouse's return in the same file.
  Write the spouse's return into the same file, the way Taxprep holds a coupled return. Default false. The file then carries the spouse's SIN as well, so only set it when the preparer has said the client file is a coupled one — and tell them whose returns it covers. This is NOT how dependants travel: Taxprep keeps them on the taxpayer's own return, so they export either way and need no flag.

## taxprep_import — Import from Taxprep

*destructive, idempotent*

Read a stored Personal Taxprep CSV into a return: the CSV is always an upload stored on the named tax file (source_material_request_upload). ALWAYS call with dry_run=true first and show the human the counts: `fields_written` is what would change, `fields_unchanged` what the return already holds (an unchanged file is all unchanged). Never overwrites a value the return already holds — differing values come back as conflicts and change nothing unless a human explicitly says the file wins (overwrite=true). Cells with no mapping and rows for another person's return are reported in `skipped`; an unmapped value is a question for the preparer, never a value to fill in by hand.

Why conflicts are left alone: a preparer's correction replaced by a stale figure from a CSV is invisible afterwards. `skipped` is the other half of the report: cells with no mapping, rows belonging to a different person's return in the same file, and codes the registry cannot translate. NEVER fill a skipped value in by hand from what the cell looked like — an unmapped code is a question, not a guess.

Import reads ONE return out of a file, the one this tax file is. A coupled file's other returns are skipped, and so is any return tagged 1000+: Taxprep writes those for dependants it numbers in an order that corresponds to nothing on our side, so placing them would risk landing one child's figures on another. Import each spouse against their own tax file. A dependant's OWN file imports normally — it holds a single return and there is no ordinal to confuse. What a dependant cannot be given is a file holding several returns: there the untagged return is the taxpayer, not them, and every row comes back skipped. Export the dependant's own file and import that.

A registry section or field the platform has retired is REPORTED (MANIFEST_RETIRED_SECTION on export; SKIP_RETIRED_SECTION / SKIP_RETIRED_FIELD on import) rather than refusing the slip.

## Parameters

- **`tax_file_id`** (string; required) — TaxFile UUID the CSV is stored on.
  The file to import into; the CSV must be stored on it.
- **`source_material_id`** (string; required) — Stored upload on tax_file_id.
  UUID of the SourceMaterial holding the Taxprep CSV. Upload it first with source_material_create + source_material_request_upload; it must belong to tax_file_id.
- **`overwrite`** (boolean; optional) — Replace held values; default false.
  Replace values the return already holds. Default false, which reports them as conflicts and changes nothing — only set this on an explicit human instruction that the file wins.
- **`dry_run`** (boolean; optional) — Report only; run first.
  Report what the import would do and write nothing. Run this first and show the human the counts.
