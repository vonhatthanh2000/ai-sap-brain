# SAP RAP: Enhancing Applications with Multiple Entities and Textual Descriptions

This recap covers the technical steps required to transform a simple list report into a more complex, multi-entity application using the **ABAP RESTful Programming Model (RAP)**.

## 1. Expanding the Data Model (Data Definition)

To display information beyond a single table, you must create additional **CDS Interface Views** to act as building blocks for your application,.

- **New Entities:** The video demonstrates creating a view for flight details (`Z_FLIGHT_TECH_R`) based on the `DMO/FLIGHT` table and another for carrier details (`Z_CARRIER_TECH_R`) from the `DMO/CARRIER` table,,,.
- **Mandatory Annotations:** When working with currency or quantity fields in CDS views (like flight prices), you must explicitly define the unit or currency code using annotations such as `@Semantics.amount.currencyCode` to avoid activation errors.
- **Naming Conventions:** Using suffixes like `_R` is recommended to signify that a view is specifically for read-only purposes,.

## 2. Establishing Relationships (Associations)

Relationships between entities are defined using **Associations**, which allow the main view to reach data in other views.

- **Cardinality:** For a connection that can have many flights, a `1..*` (one-to-many) association is used. For a carrier ID that has exactly one name, a `1..1` (one-to-one) association is established.
- **Dollar Projection:** The `$projection` syntax is used within the association's `ON` condition to refer to fields already defined in the current view's list rather than the underlying database table,.
- **Exposing Associations:** To make associated data available to the UI or other layers, the association must be "exposed" at the end of the CDS view's field list,.

## 3. Service Exposure (Definition & Binding)

A common mistake when adding new entities is forgetting to update the exposure layers.

- **Service Definition:** Any new CDS view intended to be part of the application must be explicitly listed in the **Service Definition**.
- **Service Binding:** Once redefined, the service must be reactivated to ensure the new entities are accessible via the OData protocol for the Fiori UI,.

## 4. Enhanced UI Annotations

The video illustrates how to use annotations to create a richer, more intuitive user interface,.

### Multi-Facet Object Pages

- **Secondary Facets:** To display related flight data on the Object Page, a second **Facet** is added to the UI array.
- **Line Item Reference:** By setting the facet's purpose to `LINEITEM_REFERENCE`, the Object Page can display a nested table of related records (e.g., all flights for a specific connection).
- **Target Element:** The `targetElement` annotation points the facet to the specific association (e.g., `_Flight`) that provides the data for the nested table,.

### Displaying Text instead of Codes

A major improvement for user experience is displaying descriptive text (like "American Airlines") alongside or instead of technical codes (like "AA").

- **`@ObjectModel.text.association`:** This annotation is applied to a code field (like `CarrierID`) to tell the system to fetch the descriptive text from a specific association,.
- **`@Semantics.text: true`:** In the target (carrier) view, the descriptive field (like `Name`) must be marked with this annotation so the framework knows which field contains the text for the ID,.

## 5. Summary of Built-in UI Features

By correctly configuring these annotations, the Fiori elements template automatically provides:

- **Nested Tables:** A list of related flights appearing directly within the connection's detail page,.
- **Dynamic Labels:** The ability to change field labels for specific views without modifying the underlying database.
- **Breadcrumb Navigation:** Automatic navigation support between the main list, object page, and nested details,.
