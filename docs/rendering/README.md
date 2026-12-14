# K-DOCE | Document Rendering Profile Registry

**Authority:** [K-DOCE Protocol](../governance/k-doce-protocol.md).  
**Scope:** One individual rendering profile per Evernote note and output format; retained in private GitHub.

## Storage convention
`docs/rendering/notes/<evernote-guid>/index.md` — human-readable document registry, Evernote reciprocal link, active formats, history and caveats.  
`docs/rendering/notes/<evernote-guid>/<format>.json` — individual, machine-readable specifications for `docx`, `pdf`, `pptx`, `xlsx`, `html`, `md`, `enml`, etc.  
`docs/rendering/schema/rendering-profile.schema.json` — format-neutral data contract.  
Use version-control commit history for diffs; avoid CSV unless producing cross-document inventories (CSV is lossy for nested styling, sections, formulas and relationships).

## Reading / writing / reciprocity
1. Fetch the latest authoritative Evernote note by GUID and its corresponding GitHub index/profile(s). Compare explicit version, revision date and provenance.
2. The note's single H1 **Rendering** contains a **GitHub rendering index** link and optionally separate H2 links for each profile; it is an index and may also include *user-authored* detailed instructions.
3. GitHub index and each JSON profile store the canonical Evernote note GUID and web URL; never substitute a display title as identity.
4. The `evernote_instruction_snapshot` section records user-authored Evernote rendering instructions faithfully, preserving ownership and attribution, not silently overwriting them.
5. For Evernote -> GitHub: record source notes, original source file(s), observed attributes, exact user instructions, uncertainties, and conflicts; create a new revision or propose changes if the profile is approved/locked.
6. For GitHub -> Evernote: on authorized sync, update only the linked Rendering index and relevant *approved* user-facing specifications, retaining existing content and approval gates. Avoid cloning machine JSON into the Evernote body.
7. Check both links and unique note IDs after each changed endpoint; record status (`synced`, `pending`, `conflict`, `readback_failed`) without claiming success before verifying both.
8. Preserve statuses: `observed`, `inferred`, `user_instruction`, `unknown` for every claim; store null for measurements not inspected. Separate working revisions from approved release versions.
9. Never infer exact layout fidelity from ENML alone. For DOCX/PDF/PPTX/XLSX inspect actual original source and render-check before claiming validated.
10. Do not bulk-migrate legacy documents without a separate inventory and approved plan; add individual profiles incrementally.

## Security and durability
GitHub repository must remain private for notes with personal or confidential content. Profile JSON should be limited to rendering rules, IDs, links and metadata, not full private document contents. Avoid credentials, embedded links with authentication tokens, and personal stories. Evernote links alone do not make a private GitHub file public.

## Initial implementation
- [Résumé (Qualified) — rendering index](notes/7dd5495a-15ba-ddf2-60fb-d6acc60b6c05/index.md)
