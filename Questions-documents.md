# Documents, CAD, search and engineering services

## Why the object foundation is not enough

Users experience PLM as access to the exact drawing, model, signed document set, archive copy, identified alternative or generated statement, rather than as a collection of records. Some of these functions will remain outside the Interlink core, but the complete user outcome must still be reproduced together with application modules and external systems.

## 1. Which types of engineering and administrative documents are required?

**Main question.** Which document types does the enterprise maintain: drawings, models, bills of materials, technical specifications, process sheets, calculations, requirements and administrative documents? Which have their own revisions and lifecycle, and which are a representation of a product or an attachment to it?

**Why we ask.** The same file may be an official document revision, a secondary representation or a temporary attachment. This determines the rules for revisions, signatures, retention and migration.

**What to ask to see.** One set of design documentation, one manufacturing-engineering document and one administrative document, with their links to the product and process.

## 2. What constitutes an exact file version, and who owns it?

**Main question.** Does a file belong to a document object, a particular revision, a structure position or an archived set? Can a file be replaced without releasing a new revision, how are derivative formats stored and what happens when it is renamed?

**Why we ask.** An old signed set must continue to reference the same bytes, even if a new drawing or viewing representation has appeared.

**Example to explore.** Housing revision 05 has a source 3D model, a drawing and a neutral-format representation. Establish which changes require revision 06 and which files can be regenerated without changing the engineering content.

## 3. How do the archive, technical documentation department and copy tracking work?

**Main question.** Which operations do the archive and technical documentation department perform: registration, inventory-number assignment, copy issue, replacement, withdrawal, recipient tracking and set preparation? Which retention periods and deletion prohibitions apply?

**Why we ask.** An archive is more than file storage. If Interlink does not own these processes, the external module must be identified and the continuity of references to exact states demonstrated.

**What to ask to see.** The release of a new drawing with replacement of previously issued copies, and a search for the document set that was valid on the product's manufacturing date.

## 4. What exactly is signed, and how is the signature verified?

**Main question.** Is the signed subject an individual file, a set of files, record attributes, a structure or the entire change set? Which types of electronic signatures, certificates and timestamps are used, and what must happen after a certificate expires or is revoked?

**Why we ask.** Saying “the document is signed” is not sufficient. The exact boundary of the protected content must be known; otherwise the system may fail to notice a change to one element of the set.

**Example to explore.** A gearbox bill of materials and its attached documents are signed. Establish whether the signature protects the exact revision content at structure positions, the files themselves and their order, or only the printed representation.

## 5. How do CAD and the data-management system share ownership of the product model?

**Main question.** Which system is the source of truth for structure, designations, files, attributes and drawing-to-model relationships? How should discrepancies between the CAD structure and the structure in Interlink or an external PLM system be resolved?

**Why we ask.** A connector cannot be designed as a simple file upload if it also creates parts, rebuilds the structure or locks revisions. The familiar user sequence of opening, editing and registering data must be preserved.

**What to ask to see.** Creating a new assembly from CAD, changing an existing part, replacing a component and recovering after a connection failure.

## 6. How do users search for an object, and what makes a search result good?

**Main question.** Which kinds of search are used: designation, attributes, relationships, file text, classification, geometric similarity or a saved query? Which filters and result ordering are mandatory?

**Why we ask.** Search is judged by completeness, result ordering and respect for permissions as well as speed. A user may consider the search wrong if the needed part appears in twentieth place.

**Example to explore.** A designer searches for a previously used flange by diameter, material and shape. Establish whether a strict filter, ranking of similar options or a search limited to an authorized project matters.

## 7. Which classifications, catalogs and reference datasets are authoritative?

**Main question.** Which catalogs of materials, standard parts, purchased components, manufacturing resources and requirements are used? Who owns them, how are duplicates eliminated and how do the applicability restrictions of enterprise standards work?

**Why we ask.** A reference dataset may be an ordinary value list or an independently managed object with editions, a scope of application and an accountable data owner.

**What to ask to see.** Adding a new material, replacing an obsolete standard and selecting a bearing from the corporate catalog for a particular site.

If a catalog contains dimensional series, formulas or selection by several attributes, its content is explored in the [[questions on tables and compatibility|Questions-tables-and-compatibility]]. Here the aim is to establish ownership and authoritative status; the storage approach is not chosen afresh for every reference dataset.

## 8. Which reports, statements, printed forms and bulk operations are required?

**Main question.** Which prescribed and user-defined reports cannot be changed without approval? Which tabular forms, printing, spreadsheet imports and bulk updates are part of daily work?

**Why we ask.** A report is often a formal handover, rather than merely a convenient display. Bulk import may be the main way to maintain standards and reference data and needs error diagnostics for each row.

**Example to explore.** A manufacturing engineer imports one hundred thousand rows of standard values from a prepared workbook. Establish whether partial import is allowed, how the operation is retried and which report confirms the result.

## 9. Which specialist services are within the required deployment scope?

**Main question.** Are requirements management, searches for geometrically similar parts, analysis assignments, administrative document workflows, email, calendars, specialist drafting or other industry modules used? Which user outcome must be preserved for each?

**Why we ask.** These functions are easy to miss in a discussion of the object model, yet an individual enterprise may build a key process around them. If a function remains in an external product, its relationship to Interlink revisions and audit must be defined in advance.

**What to ask to see.** One completed case for each module in use. For a requirement: a change to the original requirement, affected design decisions and evidence of revalidation. For a report: separately, a form template, the result of a particular generation run and the issued document. For a saved query: the result contents and a change notification. A decision to exclude something applies only to the agreed scope of that deployment; it does not cancel confirmed capabilities in the overall plan.

## Outcome of the discussion

The discussion should produce a map of document and file types, the boundaries with the archive and CAD, a list of required searches and reports, and a decision for each specialist module.

## Related material

- [[User scenarios and Interlink solutions|User-scenarios-and-solutions]]
- [[Changes and verifiable history|Changes-and-evidence]]
- [[Roles, permissions, processes and integrations|Questions-roles-and-integration]]
- [[Reference tables|Reference-tables]]
- [[How we work with sources|Trust-and-sources]]
