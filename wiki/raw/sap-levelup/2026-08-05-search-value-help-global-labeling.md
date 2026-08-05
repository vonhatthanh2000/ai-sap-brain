# SAP RAP: Search, Value Help, and Global Labeling

This guide focuses on enhancing a Fiori List Report application by adding cross-field search, providing F4 value help, and using efficient labeling techniques.

## 1. Implementing Search Capabilities

Search functionality allows users to filter the entire list (or even associated data) using a single search bar on the UI.

### Enabling Search at the Entity Level

To allow searching within a specific entity (CDS view), you must first enable the search capability at the header level:

```
@Search.searchable: true
define view entity Z_I_Connection_R ...
```

This annotation adds the search field to the top of the List Report.

### Defining Searchable Elements

Once the entity is searchable, you must specify which individual fields should be included in the search logic using the following annotation:

- **`@Search.defaultSearchElement: true`**: When a user types into the search bar, the system will check this field for matches.
- **Cross-Entity Search**: You can extend the search to associated data (e.g., searching for a "Carrier Name" instead of just a "Carrier ID") by applying these annotations to both the **Association** in the main view and the target fields in the **Associated Entity**.

### Enhancing with Fuzziness

To make the search more forgiving of typos or partial entries, use the fuzziness threshold:

- **`@Search.fuzzinessThreshold: 0.8`**: (Values 0 to 1). A value of 0.8 (or 0.7) means the system will return results even if only 70–80% of the characters match.

## 2. Providing Value Help (F4 Help)

Value help allows users to select valid entries from a predefined list rather than typing them manually.

### The Value Help Annotation

The primary annotation for linking a field to a value help provider is **`@Consumption.valueHelpDefinition`**:

```
@Consumption.valueHelpDefinition: [{ entity: {
 name: 'Z_I_Airport_VH',
 element: 'AirportID' } }]
airport_from_id;
```

- **`entity.name`**: The name of the CDS view providing the list of values.
- **`entity.element`**: The specific field in that view that should be mapped back to the application.

### Key Advantage: Service Definition

A unique benefit of using `@Consumption.valueHelpDefinition` is that the value help CDS entity **does not need to be explicitly included in the Service Definition**. The framework automatically fetches the metadata once the annotation is bound to the field.

## 3. Global Labeling: `EndUserText.label`

While you can apply labels locally within UI annotations (e.g., `@UI.lineItem: [{ label: '...' }]`), this approach is inefficient because it must be repeated for every UI element (Selection Fields, Line Items, Object Pages).

### The Power of `@EndUserText.label`

The source recommends using the ABAP-level annotation **`@EndUserText.label`** instead of local `@UI` labels.

- **Global Propagation**: Declaring the label once at the field level ensures it is reflected everywhere:
  - The **List Report** columns.
  - The **Selection Fields** (Filters).
  - The **Object Page** facets and identification fields.
- **Overcoming Filter Limitations**: The local `@UI.selectionField` annotation does not support a `label` property; it always pulls from the data element. Using `@EndUserText.label` is the only way to override the selection field's text without changing the underlying data element.

```
@EndUserText.label: 'Departure Airport ID'
@UI.lineItem: [{ position: 10 }]
@UI.selectionField: [{ position: 10 }]
airport_from_id;
```
