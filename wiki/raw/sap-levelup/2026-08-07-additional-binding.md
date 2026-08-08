# RAP `additionalBinding` (Quick Note)

## Purpose

`additionalBinding` passes values from the current Business Object to
the Value Help.

**Main use:** Filter the Value Help based on fields that are already
selected.

## Syntax

``` abap
additionalBinding: [
  {
    localElement: 'CarrierID',
    element: 'CarrierID'
  }
]
````

-   `localElement` → Field in the current BO.
-   `element` → Matching field in the Value Help CDS.

## Example

Current BO:

-   Carrier = `LH`

Value Help:

-   Connection

Without `additionalBinding`:

-   Shows **all** connections.

With `additionalBinding`:

``` sql
WHERE CarrierID = 'LH'
````

Only Lufthansa connections are displayed.

## Mental Model

    Current BO               Value Help

    CarrierID  ----------->  CarrierID

## Typical Use Cases

- Carrier → Connection
- Country → City
- Company Code → Plant
- Sales Org → Customer

## Remember

`additionalBinding` = **Pass context → Filter Value Help → Show only
relevant records.**
