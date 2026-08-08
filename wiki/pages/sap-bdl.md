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

Source: [raw lesson](../raw/sap-levelup/2026-08-07-behavior-definition-language.md).
