# SAP Behavior Definition Language (BDL)

Reusable reference for defining transactional behavior in an ABAP RAP business object.

## Role in a Business Object

A RAP business object has a data model, behavior definition, and runtime
implementation. The BDL defines the operations and characteristics of the complete
hierarchy, starting from its root view entity. A projection BDL exposes a service- or
role-specific subset of the base behavior.

## Behavior Types

| Type | Use |
|---|---|
| Managed | New/greenfield applications; RAP handles standard CRUD and buffering. |
| Unmanaged | Legacy/brownfield integration; the developer implements transactional logic and CRUD. |
| Projection | Exposes a subset of base behavior for a specific service or role. |
| Interface | Technical API layer on which consumers can build projections. |
| Abstract | Type definitions, including deep-action parameters; not transactional CRUD. |

## Structure

- **Entity characteristics:** persistent table, locking, authorization, ETag, and the
  implementation class.
- **Entity body:** CRUD operations, actions, determinations, validations, fields, and
  associations.
- A hierarchical behavior definition must be continuous: no grandchild behavior can
  exist without behavior for its parent child entity.
- Use aliases and external names to keep behavior and OData metadata readable.

## Implementation and Strict Mode

- `implementation in class ... unique` links a managed or unmanaged BDL to its
  behavior pool (commonly named with a `BP` prefix).
- Actions, validations, determinations, and authorization logic are implemented in the
  behavior pool’s local types.
- Use `strict ( 2 )` to enforce current RAP syntax and lifecycle-stable best
  practices. Required declarations—such as authorization implementations—must then be
  implemented.

## Mapping and Activation

- When CDS entity field names differ from persistent-table field names, add a
  `mapping for ...` block; otherwise RAP cannot persist values correctly.
- Activate composition parents and children together when their definitions form a
  circular dependency.
- In ABAP Cloud, use Eclipse’s Feed Reader to inspect runtime errors and dumps.

## Behavior Pools and Derived Data Types

- An ABAP Behavior Pool (ABP) is the global runtime implementation class for a behavior
  definition. The RAP runtime invokes it; naming commonly uses `BP_` or `ZBP_`.
- Interaction-phase handler classes inherit from `CL_ABAP_BEHAVIOR_HANDLER`. Save
  classes inherit from `CL_ABAP_BEHAVIOR_SAVER` and participate in the save sequence.
- Use separate pools, multiple local handlers, and auxiliary classes to keep entity
  logic modular and share reusable code.
- RAP derives operation-specific types from CDS entities and BDL. They combine entity
  data with transaction context, including draft state, numbering, and temporary IDs.
- Percent-prefixed components such as `%cid` and `%pky` carry RAP-specific metadata.
  Handler methods use derived importing parameters and report state with `mapped`,
  `failed`, and `reported` changing parameters.

## Persistence, ETags, and Locks

- A managed RAP entity normally declares its persistent table. If CDS and table field
  names differ, a `mapping for ...` block is required to persist values correctly.
- UUID (`raw 16`) keys allow framework-managed numbering; alternative keys require
  custom numbering that prevents duplicates.
- A timestamp marked with
  `@Semantics.systemDateTime.localInstanceLastChangeAt: true` can be the `etag master`
  field. Expose the behavior in a projection BDEF with `use etag`.
- A root commonly owns the ETag; child entities can use `etag dependent by
  _AssociationName`.
- ETags use optimistic concurrency: conflicts are detected when saving. `lock master`
  and `lock dependent by` use pessimistic locking to prevent competing edit sessions.
- A child operation delegates its lock to the root lock master, so one child edit locks
  the whole business-object instance. Managed RAP handles this automatically; unmanaged
  RAP requires an explicit lock object and implementation. These lock characteristics
  are inherited by the projection behavior definition.

Source: [raw lesson](../raw/sap-levelup/2026-08-07-behavior-definition-language.md).
