In the ABAP RESTful Programming Model (RAP), **Projection CDS Views** act as the top layer of a Business Object (BO) specifically tailored for a particular service or user role. While the underlying interface views define the core data model, the projection layer focuses on how that data is exposed to the outside world.

### Purpose of Projection CDS Views

The primary purpose of the projection layer is to define **service-specific** views of your data model.

- **Role-Based Access:** You can create different projections for different roles using the same base BO. For example, a **Processor** service might allow full "Create, Update, and Delete" operations on travel instances, while an **Approver** service is restricted to reading and then approving or rejecting them.
- **Data Denormalization:** This layer allows you to "denormalize" the model by exposing only the specific fields needed for a service. If an underlying table has 100 fields, the projection might only include the five or seven relevant for that specific UI.
- **UI Configuration:** All UI annotations, value helps, calculations, and default value definitions should be handled at the projection layer, keeping the base interface views clean and reusable.
- **Read-Only Extensions:** You can add **new associations** to display additional info at this layer, though these additional fields cannot be accessed transactionally (they cannot be saved to the database).

### Key Insights and Properties

- **Provider Contract:** For RAP applications, the projection view must specify the **`provider contract transactional_query`**. This tells the system to apply specific syntax and runtime checks for transactional behavior.
- **Annotation Propagation:** Most annotations defined in the base interface view are automatically inherited by the projection view. However, **if you rename a field** (use an alias), you must redefine all its annotations in the projection view, as the inheritance link is broken by the name change.
- **Inheritance in Children:** Only the **Root Entity** of the projection requires the `provider contract` to be explicitly stated. Child entities (like Bookings or Supplements) automatically inherit this contract from their parent.
- **Usage Constraints:** A CDS projection view defined as a `transactional_query` cannot be used as a data source for another CDS view.

### Practical Application and Syntax

To apply projection views in practice, you follow a specific syntax and redirection logic to maintain the integrity of the Business Object hierarchy.

#### 1. Defining the Projection

You define the view using the `as projection on` syntax:

```
define root view entity Z_C_Travel_M
  provider contract transactional_query
  as projection on Z_I_Travel_M { ... }
```

This establishes the view as a projection of the underlying interface view.

#### 2. Redirection of Relationships

In the projection layer, you must explicitly **redirect** the associations defined in the interface layer to point to the new projection views instead of the base interface views.

- **To Child:** Use `redirected to composition child` to point the parent projection to the child projection.
- **To Parent:** Use `redirected to parent` in the child projection to point back to the parent projection.
- **Note:** Failure to redirect to the *projection* name (using the interface name instead) will result in errors.

#### 3. Activation Workflow

Because parent and child projections are interdependent through these redirections, you should create the shells for all related projection views first (e.g., Travel, Booking, and Supplement) and then **activate them all together** to resolve circular dependency warnings. Once activated, the system removes warnings regarding missing provider contracts in the child entities.
