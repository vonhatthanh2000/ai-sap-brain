# SAP Semantics Annotations

Reusable reference for `@Semantics` annotations in ABAP CDS views for SAP RAP and
Fiori Elements. These annotations convey field meaning to the framework; they do not
by themselves create managed behavior.

## Primary Uses

| Family                       | Key annotations                                            | Purpose                                                                      |
| ---------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Currency                     | `amount.currencyCode`, `currencyCode`                      | Link an amount to its currency code.                                         |
| Quantity                     | `quantity.unitOfMeasure`, `unitOfMeasure`                  | Link a quantity to its unit.                                                 |
| Audit timestamps             | `systemDateTime.createdAt`, `systemDateTime.lastChangedAt` | Identify creation and change timestamps; the latter supports an ETag master. |
| Audit users                  | `user.createdBy`, `user.lastChangedBy`                     | Identify creation and last-change users.                                     |
| Text and language            | `text`, `language`                                         | Mark descriptive text and the language key in text tables.                   |
| Address and contact          | `address.*`, `telephone.type`, `email.address`             | Convey address and contact meaning for UI rendering.                         |
| Long text and binary content | `memo`, `largeObject.mimeType`                             | Identify multi-line text and large-object content.                           |
| Lifecycle                    | `contact.deletedFlag`                                      | Mark a soft-delete indicator when relevant.                                  |

## RAP Guidance

- Currency and quantity fields need their respective currency or unit links for
  correct semantic handling.
- Use `@Semantics.systemDateTime.lastChangedAt: true` on the timestamp selected as an
  entity’s `etag master` field for optimistic concurrency control.
- In managed RAP, `@Semantics` communicates meaning. Managed save behavior and relevant
  `@ObjectModel` annotations establish read-only or auto-population behavior.
- `@Semantics.text: true` marks a descriptive text field; it works with text
  associations to display user-friendly descriptions rather than technical IDs.

## Examples

```abap
@Semantics.amount.currencyCode: 'Currency'
Amount,

@Semantics.currencyCode: true
Currency,

@Semantics.systemDateTime.lastChangedAt: true
LastChangedAt,

@Semantics.text: true
Description,
```

## Related Knowledge

- [SAP LevelUp](sap-levelup.md) — lesson index and RAP learning project.
- [Managed RAP Interface Views lesson](../raw/sap-levelup/2026-08-05-managed-rap-interface-views-bo-hierarchy.md) — currency semantics, hierarchy, and association guidance.

## Open Questions

- Which managed or unmanaged RAP scenario should this reference target first?
- Is a companion `@ObjectModel` reference wanted?

Source: [raw source](../raw/sap-levelup/2026-08-05-semantics-annotations-top-uses.md).
