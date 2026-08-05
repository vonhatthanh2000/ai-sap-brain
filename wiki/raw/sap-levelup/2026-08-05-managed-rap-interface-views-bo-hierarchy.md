In addition to the fundamental concepts of establishing a Business Object (BO) hierarchy, this video provides several specific technical insights regarding the creation of interface views for a **Managed RAP application**.

### 1. Handling Composite Keys in Associations

A significant insight for your "Middle-level" progress is the handling of entities with multiple key fields. When connecting the **Booking** view to the **Connection** entity, the source emphasizes that because the target has two key fields (Carrier ID and Connection ID), the `ON` condition must pass both fields using `$projection` to ensure a correct unique match. Similarly, when the **Booking Supplement** associates back to its parent (**Booking**), it must pass both the `TravelID` and the `BookingID` to maintain the integrity of the hierarchy.

### 2. Semantic Annotations for Data Integrity

The video highlights that when working with financial data, such as flight prices, you must use **semantic annotations** to link the amount to its currency code. Specifically, using `@Semantics.amount.currencyCode: '...'` is described as a mandatory step to avoid activation errors in CDS view entities.

### 3. Cardinality for Language and Text Tables

While most associations to master data (like Carrier or Customer) use a `1..1` cardinality, the source provides a specific insight regarding **Text tables**. When associating the **Booking Supplement** with its descriptive text, the cardinality is set to **`1..*` (one-to-many)**. This is because a single supplement ID can have multiple entries in different languages (e.g., English, German), and using the wrong cardinality would lead to runtime issues.

### 4. Concurrent Activation Workflow

The source stresses a practical workflow insight: you cannot activate a parent entity that defines a **Composition** if the child entity has not yet defined its **Association to Parent**. To resolve this "circular" dependency, the developer must create both entities first and then use the **multiple object activation** feature (Shift + Ctrl + T or selecting multiple inactive objects) to activate the entire hierarchy at once.

### 5. Exposing Associations for the Frontend

An important step for UI development is the **explicit exposure** of associations. The video explains that even if you have defined an association to get a carrier name or booking status, you must include it in the view's selection list (exposed associations). This allows the frontend (Fiori) to utilize those fields for descriptive labels instead of showing technical IDs that an "end user can't understand".
