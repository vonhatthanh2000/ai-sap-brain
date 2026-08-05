# SAP RAP: List Reports & Object Pages with UI Annotations

This guide summarizes the transition from a basic data model to a fully functional SAP Fiori application, focusing on the layers of **Data Definition**, **Service Exposure**, and **UI Enhancement**.

## 1. Core Development Layers

To build a RAP-based application, the source outlines a three-step progression from the database to the browser:

- **Data Definition (CDS):** In the source example, a CDS entity is created on top of a database table (e.g., `demo_connection`). For smaller applications or learning purposes, an **Interface View** can be used directly as the consumption layer, though in production, a separate Consumption View is standard.
- **Service Definition:** This layer defines which parts of the CDS data model are exposed to the OData service.
- **Service Binding:** This step binds the Service Definition to a specific protocol. For UI development, **OData V2** is commonly used, and the service can be previewed directly via the **Fiori elements preview** in ABAP Development Tools (ADT).

## 2. UI Annotations: The "Front-End Independent" Logic

**UI Annotations** (prefixed with `@UI`) determine how the data is presented on the screen, such as field order, labels, and selection criteria.

- **Technology Independence:** A key advantage of UI annotations is that they are independent of the specific front-end technology; while used for Fiori elements today, they can be utilized by other technologies in the future.
- **Placement:** While they can be written directly within the **CDS View**, the source recommends using **Metadata Extension (MDE)** files to separate UI logic from data logic for better maintainability.

## 3. The List Report (Global Overview)

The **List Report** is the modern version of a classical ALV report, featuring a selection screen and a list of items.

- **`@UI.headerInfo`:** Used at the entity level to define the **singular and plural names** of the objects (e.g., "Connection" and "Connections") and the header title.
- **`@UI.lineItem`:** Defines the columns in the list.
  - **Position:** A relative value (e.g., 10, 20, 30) that determines the **sequence of fields** from left to right.
  - **Label:** Allows you to override the default data element text with a custom heading (e.g., changing "Arrival" to "Arrival Time").
- **`@UI.selectionField`:** Automatically adds a field to the **Filter Bar** (selection screen) so users don't have to manually add it via the "Adapt Filters" menu.

## 4. The Object Page (Detailed View)

When a user selects a specific row in the List Report, the **Object Page** opens to show detailed information for that specific item.

- **Facets (`@UI.facet`):** These are used to organize the Object Page into logical groups.
  - **Collection Facets:** Groups multiple related facets together.
  - **Reference Facets:** Points to a specific group of fields to be displayed.
  - **Identification Reference:** A common type of facet used to display a group of fields defined under the `@UI.identification` annotation.
- **`@UI.identification`:** Similar to `@UI.lineItem`, but determines which fields appear within a specific facet on the Object Page.

## 5. Practical Features of the Fiori Template

The source highlights several built-in functionalities that require no additional coding once the annotations are set:

- **Automatic Hiding:** The selection area automatically hides when scrolling down to maximize the content area.
- **Export Options:** Data can be exported to **Excel or PDF** directly from the UI.
- **Variant Management:** Users can save their filters, sorting, and grouping as **Variants** and set them as default for future sessions.
