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

### 2026-08-06 — Projection CDS Views

- Projection CDS views are the service-specific top layer of a RAP business object.
  They can expose a role-specific subset of a reusable interface data model.
- Put UI annotations, value help, calculations, and defaults in the projection layer;
  it can also add read-only associations for display-only information.
- A root projection for a transactional RAP application declares `provider contract
  transactional_query`; child projections inherit the contract and a transactional
  projection cannot be used as a CDS data source.
- Base-view annotations generally propagate into a projection, but field aliases break
  that inheritance and require the annotations to be redefined.
- Redirect composition relationships to projection entities: parent-to-child uses
  `redirected to composition child`, and child-to-parent uses `redirected to parent`.
  Create all related projection shells and activate them together to resolve their
  circular dependency.

Source: [raw lesson](../raw/sap-levelup/2026-08-06-projection-cds-views.md).

### 2026-08-06 — Metadata Extensions (MDEs)

- A Metadata Extension is a separate `.ddlx` repository object for UI-specific CDS
  annotations. It keeps UI configuration separate from the underlying data model.
- MDEs improve CDS readability, allow independent UI transports, and support layered
  extensibility (`#CORE`, localization, industry, partner, and customer layers).
- The target projection/consumption CDS entity must declare
  `@Metadata.allowExtensions: true`; a custom app’s MDE commonly uses `#CORE` or
  `#CUSTOMER` as its layer.
- Put `@UI` annotations such as `lineItem`, `selectionField`, `facet`, `headerInfo`,
  and `identification` in the MDE. Keep backend annotations including `@Semantics` and
  `@ObjectModel.text.element` in the CDS entity.
- Use grouped, comma-separated annotation syntax in MDEs. Prefer
  `@EndUserText.label` in the CDS entity for labels that should propagate consistently
  across filters, list reports, and Object Pages.

Source: [raw lesson](../raw/sap-levelup/2026-08-06-metadata-extensions.md).

### 2026-08-06 — Travel Provider Navigation and Transactional UI

- The Travel Provider app uses three navigation levels: Travel List Report → Travel
  Object Page with Booking table → Booking Object Page with Booking Supplement details.
- Create an MDE for each entity and use `lineItemReference` facets aimed at `_Booking`
  and `_BookingSupplement` to render child-record tables and enable this navigation.
- `@UI.facet`, `@UI.headerInfo`, and relative positions organize Object Pages and list
  reports. Activate interdependent entities and MDEs together.
- `@UI.textArrangement: #TEXT_ONLY` shows descriptive text without its technical code.
  `@ObjectModel` text links and `localized` text handling make identifiers and
  language-dependent descriptions understandable to the user.
- Use searchable entities, default search elements, and
  `@Consumption.valueHelpDefinition` for search and F4 help. Additional binding makes
  a value help context-aware, such as filtering flights by the selected carrier.

Source: [raw lesson](../raw/sap-levelup/2026-08-06-travel-provider-navigation-ui.md).

### 2026-08-08 — Behavior Pools and Derived Data Types

- ABAP Behavior Pools (ABP) are the global implementation classes for RAP behavior
  definitions. The RAP runtime instantiates and calls them; names commonly start with
  `BP_` or `ZBP_`.
- Local handler classes implement interaction-phase operations and inherit from
  `CL_ABAP_BEHAVIOR_HANDLER`; saver classes run during the save sequence and inherit
  from `CL_ABAP_BEHAVIOR_SAVER`.
- Keep complex applications modular with separate pools for distinct entities, multiple
  local handlers where helpful, and auxiliary classes for shared logic.
- Derived data types are generated from CDS and BDL definitions. They carry entity data
  plus transactional metadata such as draft state, numbering, temporary IDs, and
  percent-prefixed components like `%cid` and `%pky`.
- Handler operations consume derived data through importing parameters and return
  transactional state through `mapped` (key mappings), `failed` (failed instances), and
  `reported` (messages).

Source: [raw lesson](../raw/sap-levelup/2026-08-08-behavior-pools-derived-data-types.md).

### 2026-08-09 — Persistent Mapping, ETags, and RAP Locking

- Managed RAP normally requires a persistent table so the framework can create, update,
  and delete records. An unmanaged save can instead persist through a BAPI or function
  module.
- When CDS field names differ from table fields, a BDEF `mapping for ...` block is
  required for correct persistence. UUID (`raw 16`) keys let the framework manage
  numbering; non-UUID keys need robust custom numbering.
- An ETag is commonly a last-change timestamp. Mark it with
  `@Semantics.systemDateTime.localInstanceLastChangeAt: true`, declare it as `etag
  master` in the BDEF, and expose it with `use etag` in the projection BDEF.
- ETag master entities own their timestamp; a child can use `etag dependent by
  _AssociationName` to rely on its parent’s ETag.
- ETags provide optimistic concurrency by detecting a conflict at save time. Lock
  master/dependent provides pessimistic concurrency by locking an entity when editing
  starts, preventing concurrent edits.

Source: [raw lesson](../raw/sap-levelup/2026-08-09-locking-etags-persistent-mapping.md).

### 2026-08-09 — Pessimistic Locking in a RAP Hierarchy

- Pessimistic locking records an instance in a global lock table. A concurrent update
  request is rejected until the current update completes and releases its lock.
- The root entity is the `lock master`. Child entities use `lock dependent by
  _AssociationName`, delegating their lock to that root.
- Locking any child locks the complete business-object instance: editing one Booking
  locks its Travel root and the related Bookings and Supplements.
- In managed RAP, the framework handles locks. In unmanaged RAP, the developer defines
  the lock object and implements the locking behavior.
- Updates, deletes, create-by-association, and actions trigger locking; a Fiori save
  triggers the modifying EML request. Base BDEF locks are inherited by the projection
  BDEF and need no duplicate declaration.

Source: [raw lesson](../raw/sap-levelup/2026-08-09-pessimistic-locking-hierarchy.md).

## Reusable References

- [SAP Semantics Annotations](sap-semantics.md) — field semantics for CDS/RAP,
  including currency, unit, timestamp, user, text, contact, and ETag use cases.
- [SAP Value Help](sap-value-help.md) — F4 value-help definitions and
  `additionalBinding` for context-aware filtering.
- [SAP Behavior Definition Language](sap-bdl.md) — BDL structure, behavior types,
  strict mode, behavior pools, and mapping guidance.

## Open Questions

- Where daily notes should be stored and in what format.
- How spaced-repetition scheduling should be implemented.
- What extraction format should define highlights, insights, and syntax examples.

Source: [project profile](../../projects/SAP-LevelUp.md).
