# Deliverables — Agent & Contributor Instructions

All deliverables produced by the **Governance, Risk & Regulatory Alignment Working Group (GRRA WG)** — including regulatory gap analyses, best practice guides, incubating specifications, and reference guides — live in this `deliverables/` directory.

## Adding a New Deliverable

1. Start from [`_TEMPLATE-deliverable.md`](_TEMPLATE-deliverable.md) so every deliverable includes consistent YAML frontmatter (`status`, `route`, `version`, `editors`, `working_group`, `last_updated`, `description`, `endorsement`, `feedback`).
2. Every new deliverable starts with **Draft** status (`status: draft`). Name the file with a `DRAFT-` prefix followed by a kebab-case title (e.g., `DRAFT-legal-context-schema.md`).
3. Add a row to the table in [`README.md`](README.md) in **alphabetical order by name** with Status set to **Draft** (or **Incubating** for specifications) and Last Modified set to `YYYY-MM-DD`.
4. Open a GitHub Pull Request and link the tracking Issue for WG review.

## Editing a Deliverable

- Use standard CommonMark syntax with ATX-style headings (`#`, `##`) and `YYYY-MM-DD` dates.
- Update `last_updated` in YAML frontmatter and **Last Modified** in `deliverables/README.md` whenever content changes.
- Keep the table in `deliverables/README.md` sorted alphabetically by name.
- Clearly distinguish **binding statutory obligations** from **voluntary best-practice guidance** by citing the governing statute or provision. Reserve uppercase RFC 2119 keywords (`MUST`, `SHALL`, `SHOULD`, `MAY`) exclusively for normative conformance requirements in technical specifications.
- Maintain vendor neutrality: do not endorse specific member companies or commercial products, and do not provide legal advice (per `../charter.md`).

## Moving a Deliverable from Draft to Final

A deliverable **must not** be moved to **Final** status without **WG consensus / Chair sign-off** recorded in WG meeting notes.

When finalizing:

1. Remove the `DRAFT-` prefix from the filename.
2. Update `deliverables/README.md`: change Status to **Final**, update the link, and set Last Modified to `YYYY-MM-DD`.
3. Add an approval note at the top of the deliverable (`> Approved by the GRRA WG on YYYY-MM-DD.`).
4. If publishing externally or graduating an incubating specification, follow the active AAIF publication and TC review track.

## Moving a Deliverable to Another Workstream

When a deliverable moves to a cross-WG workstream or another repository, retain its filename as a short redirect note pointing to the new home and set Status in `deliverables/README.md` to **Moved**.

## Status Values

| Status | YAML `status` | File Prefix | Meaning |
|--------|---------------|-------------|---------|
| Draft | `draft` | `DRAFT-` | Work in progress; open for WG review and RFCs |
| Incubating | `incubating` | `DRAFT-` | Incubating specification building multi-org adoption |
| Final | `final` | *(none)* | Approved by WG consensus / Chair sign-off |
| Moved | `moved` | *(retained)* | Handed off to another workstream or repository; file remains as redirect |
