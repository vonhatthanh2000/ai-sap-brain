A **Metadata Extension (MDE)** is a separate repository object (with the `ddlx` file extension) used to define UI-specific annotations for a CDS view. Using MDEs is a critical "Clean ABAP" practice in the **ABAP RESTful Programming Model (RAP)** to ensure that your data modeling remains separated from your front-end configuration.

### Purpose of Using Metadata Extensions

The primary reasons for using MDEs instead of placing all annotations directly in a CDS view include:

- **Improved Readability:** Modern applications can have hundreds of annotations; moving UI logic to a separate file prevents the main CDS entity from becoming cluttered and difficult to maintain.
- **Independent Transportability:** Because MDEs are separate objects, you can modify and transport **UI-level changes independently** without touching or re-transporting the base CDS entity or its dependent child entities.
- **Layering System:** MDEs support a hierarchy (Core, Localization, Industry, Partner, Customer). This allows a customer to create their own MDE on top of an SAP standard application, ensuring that **only the customer's UI configuration runs** without modifying the original source code.

### How to Use MDEs Effectively

To implement and use MDEs successfully, follow these technical steps and best practices:

#### 1. Enablement in the Base View

You cannot create an MDE unless the target CDS entity explicitly permits it. You must add the following annotation at the header level of your projection/consumption view:

- **`@Metadata.allowExtensions: true`**.

#### 2. Define the Proper Layer

When creating the MDE file, you must specify its **layer** at the beginning of the code. For a custom-built application intended for end-users, you typically use the **`#CORE`** or **`#CUSTOMER`** layer.

#### 3. Strategic Separation of Annotations

A key to effective use is knowing which annotations belong in the MDE and which must stay in the CDS entity:

- **In the MDE:** Place all **UI-related annotations** such as `@UI.lineItem`, `@UI.selectionField`, `@UI.facet`, `@UI.headerInfo`, and `@UI.identification`.
- **In the CDS Entity:** You must keep **ABAP-level/backend annotations** in the main CDS view because they are **not permitted in MDEs**. This includes `@Semantics` (for currency/amounts) and `@ObjectModel.text.element` (for linking IDs to descriptive names).

#### 4. Clean Syntax and Efficiency

To keep your MDE code clean, use **comma-separated lists** for grouped annotations. Instead of repeating `UI` for every property, you can group them within curly braces:

- *Example:* `field_name: { lineItem: [{ position: 10 }], selectionField: [{ position: 10 }] };`.

#### 5. Globalization with Labels

To avoid repeating labels across various UI elements, the source suggests that while you *can* put labels in MDEs, using **`@EndUserText.label`** in the main view ensures the label propagates automatically to selection fields, list reports, and object pages.
