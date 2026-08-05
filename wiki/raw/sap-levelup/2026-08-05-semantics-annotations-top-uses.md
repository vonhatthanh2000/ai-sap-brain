# @Semantics Annotation — Top Uses in SAP RAP (ABAP CDS, Eclipse/ADT)

## Purpose

`@Semantics` is a CDS view annotation used to tell the framework (and Fiori Elements / RAP runtime) what a field or view _means_ semantically — not just its data type. This drives automatic UI behavior, value help, currency/unit conversion, and more, without extra coding. Applied at field level inside a CDS view definition in Eclipse (ADT).

---

## 1. Currency & Amount Fields

Links an amount field to its currency code field so amounts render/convert correctly.

```abap
@Semantics.amount.currencyCode: 'Currency'
Amount,

@Semantics.currencyCode: true
Currency,
```

- Enables automatic currency formatting in Fiori UI.
- Required for correct OData `Edm.Decimal` + currency pairing.

## 2. Quantity & Unit of Measure Fields

Same pattern as currency, but for quantities.

```abap
@Semantics.quantity.unitOfMeasure: 'Unit'
Quantity,

@Semantics.unitOfMeasure: true
Unit,
```

- Ensures quantity fields show the correct unit and support UoM conversion.

## 3. Business Date / Time Semantics

Marks fields as business-relevant dates for validity, creation, or change tracking.

```abap
@Semantics.businessDate.at: true
CreatedAt,

@Semantics.systemDateTime.createdAt: true
CreationDateTime,

@Semantics.systemDateTime.lastChangedAt: true
LastChangedDateTime,
```

- Used heavily in RAP for ETag/optimistic concurrency fields (`LastChangedAt`).
- `@Semantics.systemDateTime.lastChangedAt` is **required** on the field used as the entity's ETag master field.

## 4. User Fields (Created/Changed By)

```abap
@Semantics.user.createdBy: true
CreatedBy,

@Semantics.user.lastChangedBy: true
LastChangedBy,
```

- Auto-fills with the current user in RAP managed implementations (combined with `@ObjectModel.createdBy`/`.lastChangedBy` or managed save behavior).

## 5. Language / Text Fields

```abap
@Semantics.language: true
Spras,

@Semantics.text: true
Description,
```

- `@Semantics.language` flags the language key field in text/translation tables.
- `@Semantics.text` marks a field as descriptive text (used for value help text rendering).

## 6. Address & Contact Semantics

Used when modeling business partner / address data.

```abap
@Semantics.address.country: true
Country,

@Semantics.address.city: true
City,

@Semantics.telephone.type: #WORK
PhoneNumber,

@Semantics.email.address: true
EmailAddress,
```

- Enables Fiori Elements to render address/contact fields with proper formatting and actions (e.g., "call", "email" links).

## 7. Memo / Long Text

```abap
@Semantics.largeObject.mimeType: 'application/pdf'
AttachmentContent,

@Semantics.memo: true
LongDescription,
```

- `@Semantics.memo` hints the UI to render a multi-line text area instead of a single input field.

## 8. ETag / Concurrency Control (Critical for RAP)

```abap
@Semantics.systemDateTime.lastChangedAt: true
LastChangedAt,
```

- One of the most important uses in RAP: this annotation is what lets you designate the ETag master field in the behavior definition (`etag master LastChangedAt`) for optimistic locking.

## 9. Deletion / Lifecycle Indicators

```abap
@Semantics.contact.deletedFlag: true
IsDeleted,
```

- Marks a soft-delete indicator field, occasionally referenced by lifecycle-aware consumers.

---

## Quick Reference Table

| Annotation                                | Typical Field    | Effect                             |
| ----------------------------------------- | ---------------- | ---------------------------------- |
| `@Semantics.amount.currencyCode`          | Amount           | Links amount to currency           |
| `@Semantics.currencyCode`                 | Currency         | Marks currency key                 |
| `@Semantics.quantity.unitOfMeasure`       | Quantity         | Links quantity to unit             |
| `@Semantics.unitOfMeasure`                | Unit             | Marks unit key                     |
| `@Semantics.systemDateTime.createdAt`     | CreationDateTime | Auto creation timestamp            |
| `@Semantics.systemDateTime.lastChangedAt` | LastChangedAt    | Auto change timestamp / ETag field |
| `@Semantics.user.createdBy`               | CreatedBy        | Auto creator user                  |
| `@Semantics.user.lastChangedBy`           | LastChangedBy    | Auto last-editor user              |
| `@Semantics.text`                         | Description      | Marks descriptive text             |
| `@Semantics.language`                     | Spras            | Marks language key                 |
| `@Semantics.memo`                         | LongDescription  | Multi-line text hint               |

---

## Notes

- These annotations are typically combined with `@ObjectModel` annotations (e.g., `@ObjectModel.readOnly: true` for `CreatedAt`) in RAP managed scenarios, since `@Semantics` alone only conveys _meaning_, not read-only/auto-fill _behavior_ — the managed save behavior in the behavior definition (`.bdef`) is what actually triggers the auto-population.
- Written for use in Eclipse ADT when defining root/CDS entities for RAP Business Objects.

## Open Questions

- Which specific RAP scenario is this for (managed vs. unmanaged), since that affects whether `@Semantics` alone is sufficient or `@ObjectModel` annotations are also needed?
- Do you want a follow-up file covering `@ObjectModel` annotations as a companion reference?
