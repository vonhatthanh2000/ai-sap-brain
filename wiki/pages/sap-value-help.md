# SAP Value Help

Reusable reference for RAP value help (F4 help) and context-aware filtering.

## additionalBinding

`additionalBinding` passes a value from the current business object to the value-help
CDS entity. Its main use is filtering available choices according to fields the user
has already selected.

```abap
additionalBinding: [
  {
    localElement: 'CarrierID',
    element: 'CarrierID'
  }
]
```

- `localElement` is the field in the current business object.
- `element` is the corresponding field in the value-help CDS entity.

## Example

If the current business object has `CarrierID = 'LH'`, binding it to a Connection
value help filters that help to Lufthansa connections instead of showing all
connections.

```text
Current BO                         Value Help
CarrierID ────────────────────────> CarrierID
```

## Common Pairs

- Carrier → Connection
- Country → City
- Company Code → Plant
- Sales Organization → Customer

## Memory Aid

**Pass context → filter value help → show relevant records.**

Source: [raw note](../raw/sap-levelup/2026-08-07-additional-binding.md).
