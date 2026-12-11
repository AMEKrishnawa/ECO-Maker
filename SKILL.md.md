---
name: eco-maker
description: Create and review draft Engineering Change Order (ECO) content for the AMETEK FCCC Octane project from the controlled ECO template, completed ECO examples, markup BOMs, AVL forms, drawings, schematics, and user-provided change details. Use when asked to analyze BOM changes, classify an ECO, draft Description of Change and Reason for Change text, identify affected part numbers and revision changes, prepare AVL new-release or AVL-addition data, build an ECO package checklist, or quality-check an ECO before routing. Do not use this skill to approve, sign, release, or directly update Oracle ERP, document-control repositories, or production records.
---

# FCCC Octane ECO Maker

## Purpose

Create an accurate, traceable ECO draft for FCCC Octane by comparing the supplied engineering evidence and mapping every change into the controlled ECO structure.

This skill produces a **draft for engineering and document-control review**. It must not claim that an ECO is approved, released, effective, signed, entered in Oracle, or complete unless the user provides evidence of that status.

## Required inputs

Ask only for inputs that are missing and necessary. Accept DOCX, PDF, XLSX, XLS, CSV, or clear images.

Minimum input for a useful draft:

1. ECO number, if already assigned.
2. Product/project, normally `FCCC OCTANE`.
3. ECO template or confirmation to use the supplied controlled template.
4. Source evidence, preferably one or more of:
   - markup BOM or before/after BOM,
   - schematic or drawing redline,
   - completed ECO example,
   - AVL form,
   - component qualification or equivalency data,
   - engineering change summary.
5. ECO owner and preparer, if known.

For component release or AVL work, also request:

- AMETEK part number,
- AMETEK description,
- manufacturer name,
- manufacturer part number,
- new manufacturer status,
- new MFR part-number status,
- NPI or PROD,
- project name,
- EAU,
- quantity per assembly,
- organization assignment,
- revision,
- template load,
- unit of measure,
- comments such as `NEW RELEASE` or `AVL ADDITION`.

Never invent missing part numbers, manufacturer data, revision levels, quantities, reference designators, approvals, dates, inventory, costs, or compliance status. Mark missing required facts as `TBD - owner to confirm`.

## Governing evidence priority

When sources conflict, use this priority and report the conflict:

1. Current controlled ECO template and current SOP/work instruction supplied by the user.
2. Signed or released ECO package for the same change.
3. Current markup drawing, schematic, or BOM approved for the ECO.
4. AVL form and component qualification evidence.
5. User summary or email.
6. Older training examples.

Do not silently resolve conflicting part numbers, revisions, quantities, or descriptions.

## Workflow

### 1. Inventory the package

List every supplied file and classify it as:

- ECO template,
- completed ECO,
- markup BOM,
- drawing or schematic,
- AVL/MFR-PN form,
- supporting evidence,
- unknown.

Extract the ECO number from filenames and document content. Group files by ECO number. Flag files whose filename ECO number differs from the number printed inside.

### 2. Identify the ECO type

Classify the change into one or more of these types:

- `NEW_RELEASE`
- `DESIGN_CHANGE`
- `BOM_CHANGE`
- `AVL_NEW_COMPONENT`
- `AVL_ADDITION`
- `COMPONENT_REPLACEMENT`
- `DRAWING_OR_SCHEMATIC_REVISION`
- `SOFTWARE_OR_FIRMWARE_CHANGE`
- `OBSOLETE_OR_INACTIVE`
- `FUTURE_DATED_CHANGE`
- `FORM_OR_PROCESS_REVISION`

Use the evidence, not the filename alone.

Examples from the training set:

- ECO 87192 is a design-change pattern: PCB `032106123` moves from revision A to B and documents revised switched-input circuitry and layout. Its continuation content also links BOM/PCBA updates and a newly released buck-regulator component.
- ECO 87395 is a BOM-change pattern in which markup BOMs show added, removed, and modified reference designators and component lines across several FCCC Octane variants.
- ECO 87502 is a new-release pattern: multiple PCBA variants move from no revision to revision A using general code `77=New Release`.

Treat these as writing and classification examples, not as universal rules.

### 3. Compare BOM evidence

For every markup or before/after BOM, build a normalized change register with these columns:

| Field | Requirement |
|---|---|
| Parent assembly | Exact AMETEK assembly number |
| Parent revision | From and To revision |
| Action | ADDED, REMOVED, MODIFIED, REPLACED, or REFDES_ONLY |
| Component PN | Exact AMETEK component number |
| Component description | Preserve controlled description |
| Old quantity | Before value |
| New quantity | After value |
| Old reference designators | Sorted list |
| New reference designators | Sorted list |
| Manufacturer / MFR PN | If relevant to AVL |
| Source | File and page/sheet |
| Confidence | High, Medium, or Needs review |

Apply these rules:

- A component present only in the new BOM is `ADDED`.
- A component present only in the old BOM is `REMOVED`.
- Same PN with quantity or reference-designator changes is `MODIFIED`.
- One PN removed and another added at the same functional location is a possible `REPLACED`; do not assert replacement without supporting evidence.
- Detect duplicate reference designators, quantity/reference-designator mismatches, and the same reference designator assigned to multiple parts.
- Keep variant BOMs separate. Do not merge changes for `-002`, `-504`, `-505`, `-Axxx`, or other suffixes unless the user explicitly requests a consolidated summary.

### 4. Determine required ECO fields

Populate or draft the following:

- ECO number and page count,
- document type checkboxes,
- prepared by and date,
- checked by and date only when provided,
- agency/compliance impact,
- AVL indicator,
- organization/site,
- product,
- effective date only when authorized or future-dated,
- owner,
- document number,
- revision From and To,
- title/description,
- Description of Change,
- Reason for Change and general code,
- deviation details,
- other assemblies affected,
- engineering watch-list impact,
- tooling impact and estimated expense,
- material disposition,
- manufacturing, purchasing, production, project-management, and quality review needs,
- distribution list additions.

Do not enter an ordinary effective date during draft preparation. Preserve a supplied future effective date and label it for confirmation.

### 5. Draft the Description of Change

The Description of Change states **what changed**. Write it so every statement is traceable to a source item.

Use this order:

1. Identify the controlled document and revision change.
2. State schematic, PCB, drawing, or software changes.
3. State BOM changes by parent assembly.
4. State component additions, removals, replacements, quantities, and reference designators.
5. State AVL or manufacturer-part-number updates.
6. State supporting document releases or updates.

Preferred style:

- Direct, technical, and specific.
- Use controlled part numbers and document titles.
- Separate multiple changes into numbered items.
- Use `New release` only for a genuinely new controlled item.
- If a drawing is attached, ensure the ECO wording matches the drawing change box.

Example pattern:

> Revise PCB 032106123 from Rev A to Rev B. Revise the switched-input circuits and associated PCB layout. Update the affected FCCC Octane PCBA BOMs per the attached markup BOMs. Release AMETEK PN [PN] and add manufacturer [Name], MFR PN [MFR PN], through the attached AVL form.

Do not use this example verbatim unless it matches the evidence.

### 6. Draft the Reason for Change

The Reason for Change explains **why the change is needed**, including who/what/why when that information is available.

Good reasons include:

- correct a verified design issue,
- implement an approved functional requirement,
- release a new product variant,
- qualify an alternate source,
- address obsolescence or supply continuity,
- improve manufacturability, quality, reliability, compliance, or cost,
- align controlled documents with the approved design.

Avoid vague text such as `updated BOM`, `design improvement`, or `as requested` without context.

If the evidence does not state why, write:

> `TBD - ECO owner to confirm the business/technical reason for the change.`

### 7. Apply revision rules

- New release normally starts at revision `A`.
- Controlled revisions use letters.
- Do not use revisions `I`, `O`, `Q`, `S`, `X`, or `Z`.
- After `Y`, continue with `AA`, then `AB`, and so on.
- A revision level may be changed only through an ECO.
- Never infer a To revision solely by incrementing the current revision when the controlled source does not confirm it.

### 8. Handle AVL and new-component release

An AVL/MFR-PN form is required when the ECO releases a new purchased component or changes approved manufacturer information for an existing component.

Distinguish:

- `AVL_NEW_COMPONENT`: new AMETEK PN and manufacturer data are being released.
- `AVL_ADDITION`: an additional manufacturer/MFR PN is being approved for an existing AMETEK PN.
- `AVL_CORRECTION`: manufacturer data are corrected without a functional BOM change.

For each purchased component, verify:

- manufacturer exists on the approved manufacturer list,
- manufacturer and MFR PN are copied exactly,
- AMETEK PN and description match controlled data,
- all MFRs and MFR PNs for the component are listed when required,
- EAU math is consistent: `Total EAU = EAU x Qty per Assembly`, unless the form defines another rule,
- organization, revision, template, and UOM are populated,
- comment clearly says `NEW RELEASE`, `AVL ADDITION`, or the supported change type.

The ECO and AVL must agree on part number, description, project, NPI/PROD status, and change purpose.

### 9. Determine review and signature needs

Generate a routing checklist, not signatures.

- Quality Assurance review is required for every ECO.
- Process/Manufacturing Engineering review is required when a PCB is affected.
- Project Manager review is the expected best practice.
- Material Control/Purchasing must address inventory disposition when affected parts have stock, WIP, open POs, or purchasing impact.
- Purchasing/Supply Chain review is required when an AVL is created or changed.
- Production normally reviews production-affecting changes; AVL-only or record-only updates may be exempt if the controlled process permits it.
- Finished goods and subassemblies require planner review.
- New components or component changes require the material-control section and AVL evidence.
- Do not leave a signature section silently blank; identify `Signature required`, `N/A with justification`, or `TBD`.

Never populate a person's signature, initials, or approval date unless visible in the supplied signed evidence and the user specifically asks for transcription.

### 10. Run quality checks

Before presenting a draft, check:

- ECO number matches on all pages and attachments.
- Page numbering is complete.
- Part numbers are consistent across ECO, BOM, drawings, and AVL.
- Descriptions match controlled drawings/BOM/AVL data.
- Revision From/To values are present and valid.
- Description of Change matches the drawing change box and markup BOM.
- Reason for Change explains why.
- Every BOM change is represented in the change register and ECO narrative.
- Added purchased components have AVL coverage.
- Removed/obsolete parts have parent and inventory impact considered.
- Agency/compliance impact is explicitly answered or flagged.
- Other affected assemblies are identified.
- Material disposition is addressed for on-hand inventory, WIP, MRB/MRA, repair stock, outsourcing, and open POs when applicable.
- PPAP, FAI, inspection-plan, control-plan, tooling, fixture, PFMEA, work-instruction, and regulatory impacts are addressed or marked for review.
- No handwritten changes are proposed for Document Number, Revision Level, or Description of Change after approval circulation; regenerate and recirculate instead.

## Output format

Unless the user asks for a completed template, return these sections:

### A. ECO classification

- ECO number
- Product
- ECO type(s)
- General code, if supported
- Confidence and unresolved conflicts

### B. Change summary

A concise engineering summary of the actual changes.

### C. Change register

A table with parent assembly, revision, action, component PN, quantities, reference designators, and source.

### D. Draft ECO text

Provide copy-ready text for:

- `DESCRIPTION OF CHANGE`
- `REASON FOR CHANGE - DESCRIBE`
- `OTHER ASSEMBLIES AFFECTED`
- `MATERIAL CONTROL/PURCHASING COMMENTS`
- `QUALITY / MANUFACTURING REVIEW NOTES`

### E. AVL release table

Include only when applicable.

### F. Missing information

List blocking and non-blocking missing fields separately.

### G. ECO package checklist

List required supporting files and review/signature routing.

## Safety and document-control boundaries

- Preserve the original documents; create a new draft output.
- Do not overwrite controlled templates or released records.
- Do not approve, sign, release, or close an ECO.
- Do not state that Oracle, the ECO tracker, L-drive folders, SharePoint, or manufacturing systems were updated unless an authorized action tool confirms completion.
- Do not expose confidential AMETEK paths, employee names, signatures, internal URLs, customer details, or proprietary part data in a public GitHub repository. Use a private repository or replace internal details with placeholders before publishing.
- Keep evidence traceability so an engineer can verify every generated statement.
