# K-DOCE | Document Creation, Editing & Metadata Governance Protocol

**Version:** 1.5.0  
**Date:** 2026-12-14  
**Status:** Approved and published  
**Scope:** All ChatGPT conversations and projects

## 1. Purpose

Ensure documents are presented for user review and editing, while automatically maintaining accurate metadata, version history, and document consistency.

The user controls substantive content and approval decisions. ChatGPT manages document preparation, metadata consistency, and authorized publication.

## 2. Activation

Apply automatically whenever a document is created, retrieved for editing, revised, reviewed, approved, or prepared for publication.

No special command is required.

### Incremental preservation and verification (2026-11-28)

On the first invocation of this protocol in any chat, activate incremental capture for its authorized scope for the remainder of that chat, unless the user pauses or narrows it. After each substantive exchange or completed work unit, while source content is accessible, save an append-only, uniquely identified Markdown/JSON increment in the authorized private topic folder; preserve exact user questions and assistant content where accessible, decisions, evidence, provenance, and unresolved issues. Save accessible visual sources/assets alongside the increment, label reconstructions and missing originals, and never claim exact rendering without validation. Verify each write by readback and report failures promptly; retry idempotently without overwriting unrelated records. Skip trivial exchanges and minimize sensitive information. Incremental working records are not approved publications or formal checkpoints; consolidate them through existing checkpoint/index/Evernote rules when a formal checkpoint is created. Do not defer capture until context compaction. This applies to protocol-managed extended memory, not native ChatGPT Memory settings or background hooks. If access fails, report the gap and preserve portable artifacts when feasible.

Draft increments remain private working records; existing approval and publication requirements remain unchanged.

### Video production integration

For video production, apply [K-VIDEO](k-video-protocol.md) alongside K-DOCE. The versioned storyboard, individually readable slide previews and editable scene wording are the mandatory review artifacts; explicit storyboard approval precedes final rendering. Preserve unaffected artwork and archive the approved source assets, revisions and QA evidence under K-VIDEO. K-DOCE approval controls continue to apply to controlled documentation.

## 3. Editable Document Requirement

1. Present the complete document in an **editable ChatGPT writing block** before requesting approval or publication.
2. Preserve its headings, tables, formatting, and substantive content as accurately as the editing interface supports.
3. Allow the user to review and make edits before finalization.
4. After edits, review the current document and update affected metadata automatically.
5. Present the revised document for final review when changes are material.
6. Do not publish, overwrite, or replace controlled documents without explicit authorization.
7. If the editing interface cannot adequately represent the document, explain the limitation and offer an appropriate editable file or supported alternative.

For revisions, preserve the existing writing-block identity so the user can continue editing the same document.

### K-DOC rendering section
Every new or revised substantive K-DOC Evernote note shall include one H1 `Rendering` section reserved for user-authored format-specific specifications (Word, PPT, PDF and others). Preserve existing specifications; if absent use an empty/reserved placeholder. Treat the section as rendering instructions, not deliverable body, unless explicitly requested. Preserve source content, metadata, and approval gates. Retrofit existing notes non-destructively on next substantive edit; bulk migration requires a separately reviewed inventory and change plan.

### Individual rendering profiles — reciprocal GitHub/Evernote storage (2026-12-14)

For each individual K-DOC Evernote note, maintain a **versioned, note-specific rendering record in GitHub**, linked both ways. The original Evernote note remains the content and user-authored-instruction authority; GitHub stores the machine-readable rendering specification and revision history. Neither endpoint may silently overwrite user edits or approval status.

**Canonical storage:** [Rendering Registry](../rendering/README.md), using `docs/rendering/notes/<evernote-guid>/index.md` as the human-readable index and one separate `<format>.json` profile for each applicable format: `enml`, `docx`, `pdf`, `pptx`, `xlsx`, `html`, `md`, etc. Follow [Rendering JSON Schema](../rendering/schema/rendering-profile.schema.json). JSON is authoritative for structured rendering properties and nested provenance; Markdown indexes provide readable navigation, qualification, and differences. Use CSV only for optional cross-document inventories, never as the sole rendering specification.

**Mandatory reciprocal links:** Under each Evernote note's single H1 `Rendering`, link the corresponding GitHub `index.md` and individual relevant format profiles (if any). Each GitHub index/profile must include that exact Evernote note GUID and canonical Evernote URL. The workflow navigation note must link the registry as well. A shared/template rendering profile is allowed for inheritance, but each note still gets its own identifier, overrides and backlinks; avoid duplicating already approved style properties without a reason.

**Evernote → GitHub:** On importing/revising note or source file, read the latest Evernote note and existing GitHub profiles. Extract source-observed format features and user-authored Rendering instructions; preserve text faithfully and mark their provenance. Store exact vs inferred vs unavailable attributes explicitly, including dimensions, margins, font families/sizes, named styles, headings, colors, list numbering, tables, images, section/page boundaries, slide masters, spreadsheet formulas, charts, links and validation rules where relevant. Unknown values remain null; do not guess. Include timestamps, source filename/version and hash if available; distinguish data from original binary files versus inferred ENML presentation. Preserve source files/links according to access and confidentiality.

**GitHub → Evernote:** Upon authorized profile change, update only the note's `Rendering` H1 index/backlinks and clearly approved user-facing format guidance, via targeted, non-destructive edits. Do **not** paste entire JSON into Evernote or rewrite the substantive document body. GitHub profile edits must never silently supersede user-authored Evernote requirements or publish a new Word/PDF/slide/spreadsheet artifact. If two sides disagree, mark `conflict` and seek resolution, preserving both; never silently choose a winner.

**Atomicity and verification:** Treat paired writes as two individually verified steps, not a transaction. Confirm the GitHub file by readback, the Evernote note by readback, and test reciprocal URLs/IDs where supported. Record `synced`, `pending`, `conflict`, or `readback_failed`; if the second write fails, preserve the first and report partial status rather than claiming fully synced. Use GitHub's content SHA for optimistic concurrency. Do not create duplicate profiles for the same note GUID/format. Version every substantive change, preserve historical approvals, and leave approved/published specs intact until review and explicit authorization.

**Activation:** Do this for each new or substantively revised K-DOC note when rendering applies. Retrofit existing notes individually on next substantive edit. A bulk migration requires a separate approved inventory and change plan. Enforce an export exclusion boundary (for example `K-DETAILS | INTERNAL — EXCLUDE FROM RENDERING`) in every applicable profile and validate deliverables against it. For documents without an actual source binary, set format fidelity `not_tested`; a pasted Evernote appearance is not proof of ATS, Word/PDF, or layout equivalence.

### Reverse rendering: import existing document into K-DOC
On user instruction to add/import a Word (.docx/.doc), PowerPoint (.pptx/.ppt), PDF, HTML, Excel (.xlsx/.xls), or Markdown (.md) file to K-DOC, retrieve the actual source, preserve original file/link and fingerprint where feasible, and create or update the uniquely matched Evernote K-DOC note. Extract substantive content into the body; separate observed formatting and transformation specifications into the single H1 Rendering section, with H2 per format. Capture page/slide/sheet dimensions, margins, typography, colors, heading/list/table styles, headers/footers, numbering, layout, masters/themes, charts, formulas, number formats, validation, links, assets, CSS/layout and Markdown conventions as applicable. Distinguish observed, inferred and unavailable specifications; never invent exact values, recover hidden content or execute embedded scripts/macros. Preserve user-authored Rendering instructions and identify conflicts. Include source filename, version, extraction date, provenance, limitations and verification. For scanned PDFs perform OCR if available and flag uncertain text; for legacy/encrypted formats report unsupported fields. Retain original binary or authorized source link; note import is not proof of faithful round-trip. Validate a rendered sample against source when requested. Multiple formats may coexist as separate H2 profiles. Register using existing K-DOC registry process; no duplicate note. Default no destructive replacement.
 
## 4. Metadata Responsibilities

After substantive edits, review and update, where applicable:

- Title and document identifier
- Version and revision date
- Status and approval state
- Scope and applicability
- Author, owner, and approver fields
- Change log and revision history
- References, dependencies, and cross-document links

Preserve established naming conventions and versioning rules. Use semantic versioning where appropriate; do not increment versions unnecessarily.

## 5. Editing Rules

1. Treat user edits to the main body as authoritative.
2. Preserve substantive content, intent, and formatting unless changes are requested or necessary for consistency.
3. Detect metadata affected by the edits.
4. Update metadata to reflect the actual document state, not an assumed state.
5. Identify conflicts, broken references, and inconsistencies.
6. Ask for clarification only when a material decision cannot be inferred reliably.
7. Do not silently change approved policies, requirements, or decisions.

## 6. Approval and Publication

- Editing does not imply approval.
- Approval does not imply publication.
- Publication does not imply installation or operational verification.
- Require explicit authorization before publishing or replacing controlled documents.
- After publication, verify the saved content and report the destination and version.
- Never claim successful publication or verification without evidence.

## 7. Versioning

Use the document's existing versioning convention.

Where no convention exists, default to:

- **Major:** Breaking changes or material changes in purpose, scope, or requirements.
- **Minor:** Backward-compatible substantive additions or changes.
- **Patch:** Editorial corrections and metadata-only adjustments.

Record meaningful revisions in the change log. Do not invent historical versions or approval records.

## 8. Applicability

Apply to Markdown, Word, PDF, presentations, spreadsheets, policies, procedures, specifications, reports, and other controlled documents where metadata is relevant.

For documents without formal metadata, add only fields appropriate to the document type. Do not burden informal drafts with unnecessary governance.

## 9. Limitations

- Edit only content available in the conversation or through authorized connected tools.
- Preserve user edits when synchronizing document versions.
- Do not assume edits in ChatGPT automatically update external repositories.
- Do not claim access to edits that are not visible or retrievable.
- Follow more specific document-governance protocols when applicable.
- A writing block is an editing surface, not proof that a file has been saved externally.

## 10. Change Log

- **2026-12-14 — v1.5.0:** User-authorized individual GitHub JSON rendering profiles per Evernote note/format, human-readable Markdown indexes, bidirectional reciprocal links, provenance/validation fields and non-destructive two-way reconciliation.

- **2026-10-31 — v1.0.0:** Approved initial K-DOCE protocol, including mandatory editable document review, automatic metadata governance, and approval-controlled publication.

- **2026-11-28 — v1.1.0:** Incremental private draft capture and readback; retain approval gates.

- **2026-12-02 — v1.2.0:** User-authorized reciprocal integration with K-VIDEO v1.0.0; existing document approval rules unchanged.

- **2026-12-10 — v1.3.0:** Rendering section standard for K-DOC Evernote notes; preserve existing specifications and review legacy migration.

- **2026-12-10 — v1.4.0:** User-authorized reverse rendering/import of Word, PPT, PDF, HTML, Excel and Markdown into Evernote K-DOC.
