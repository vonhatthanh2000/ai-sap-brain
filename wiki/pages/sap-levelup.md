# SAP LevelUp

## Purpose

An active learning system for SAP RAP (Restful ABAP Programming) that captures daily
notes, extracts reviewable insights and syntax examples, and resurfaces knowledge with
spaced repetition. Source: [project profile](../../projects/SAP-LevelUp.md).

## Learning Model

- Daily SAP RAP notes are the project’s primary learning input.
- Highlights, insights, and possible syntax examples are extracted for faster review.
- Revision uses spaced repetition rather than repeating all material daily.

Source: [project profile](../../projects/SAP-LevelUp.md).

## Lessons

### 2026-08-04 — List Reports and Object Pages with UI Annotations

- A RAP Fiori application progresses from CDS data definition, to service definition,
  to service binding; an OData V2 binding can be previewed with Fiori elements in ADT.
- `@UI` annotations describe presentation independently of the front end. Metadata
  extensions keep this UI logic separate from CDS data logic.
- A List Report uses `@UI.headerInfo`, `@UI.lineItem`, and `@UI.selectionField` for
  object naming, table columns, and filter-bar fields.
- An Object Page uses `@UI.facet` to organize sections and `@UI.identification` to
  select the fields displayed in those sections.
- Fiori elements can provide automatic filter-area hiding, Excel/PDF export, and
  variant management once the annotations are defined.

Source: [raw lesson](../raw/sap-levelup/2026-08-04-list-reports-object-pages.md).

### 2026-08-05 — Multiple Entities and Textual Descriptions

- Additional read-only CDS interface views can expand a RAP application beyond a
  single table; currency and quantity fields require explicit semantics annotations.
- Associations model entity relationships: `1..*` supports a connection with many
  flights, while `1..1` supports a carrier with one description. `$projection` refers
  to fields already exposed by the current view, and associations must be exposed in
  the field list for use by later layers.
- Each new CDS entity must be added to the service definition, then the service binding
  must be reactivated before the entity is available through OData and Fiori.
- A `LINEITEM_REFERENCE` facet with a `targetElement` association renders related
  records as a nested table on an Object Page.
- `@ObjectModel.text.association` associates a code with its descriptive text; the
  target descriptive field must use `@Semantics.text: true`.

Source: [raw lesson](../raw/sap-levelup/2026-08-05-multiple-entities-textual-descriptions.md).

### 2026-08-05 — Search, Value Help, and Global Labeling

- `@Search.searchable: true` enables the List Report search bar at the entity level;
  `@Search.defaultSearchElement: true` designates the fields searched by it.
- Search can span associated data when the relevant association and target fields are
  configured as search elements. `@Search.fuzzinessThreshold` allows partial or
  typo-tolerant matches.
- `@Consumption.valueHelpDefinition` links a field to a value-help CDS entity and its
  mapped element. The value-help entity does not need to be listed explicitly in the
  service definition.
- `@EndUserText.label` applies a field label consistently across List Report columns,
  selection fields, and Object Page details; it avoids repeated local UI labels and is
  required to override a selection-field label without changing its data element.

Source: [raw lesson](../raw/sap-levelup/2026-08-05-search-value-help-global-labeling.md).

### 2026-08-05 — Managed vs. Unmanaged RAP and the Travel Provider Project

- A RAP business object consists of its data model, behavior definition (BDEF), and
  behavior implementation classes. Its implementation type determines who owns the
  transactional logic.
- Managed RAP is suited to greenfield applications: the framework provides standard
  CRUD behavior, transactional buffering, and the save sequence; actions, validations,
  and determinations add custom behavior.
- Unmanaged RAP is suited to brownfield integration: the developer implements standard
  operations and can reuse existing function modules, BAPIs, and authorization logic.
- The proposed Travel Provider practice application has a composition hierarchy:
  Travel (root) → Booking → Booking Supplement. A child cannot exist without its
  parent.
- The project practices persistence tables, interface and projection CDS views,
  master-data associations, managed BDEF operations, semantic annotations, value help,
  and ranked/fuzzy search.

Source: [raw lesson](../raw/sap-levelup/2026-08-05-managed-unmanaged-travel-provider.md).

### 2026-08-05 — Managed RAP Interface Views and BO Hierarchies

- Association `ON` conditions must include every field of a composite target key. For
  example, Booking-to-Connection requires both Carrier ID and Connection ID; a Booking
  Supplement-to-Booking association requires both Travel ID and Booking ID.
- Currency amounts in CDS view entities must be linked to their currency code with
  `@Semantics.amount.currencyCode` to avoid activation errors.
- A supplement-to-text association uses `1..*` cardinality because a supplement can
  have one text record per language. This differs from typical `1..1` master-data
  associations.
- A composition parent and its child’s association-to-parent form a circular activation
  dependency. Create both first, then activate the hierarchy together with multiple
  object activation.
- Associations needed by Fiori must be exposed in the CDS view selection list; merely
  defining them is insufficient for frontend use of descriptive values.

Source: [raw lesson](../raw/sap-levelup/2026-08-05-managed-rap-interface-views-bo-hierarchy.md).

## Reusable References

- [SAP Semantics Annotations](sap-semantics.md) — field semantics for CDS/RAP,
  including currency, unit, timestamp, user, text, contact, and ETag use cases.

## Open Questions

- Where daily notes should be stored and in what format.
- How spaced-repetition scheduling should be implemented.
- What extraction format should define highlights, insights, and syntax examples.

Source: [project profile](../../projects/SAP-LevelUp.md).
