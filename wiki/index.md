# Wiki Index

This wiki stores durable facts, decisions, and relationships.

For reads, start here and follow only the links relevant to the current task.

For writes, use a focused clean-context subagent when supported so the main task does
not load the full wiki. Give it the new evidence, its source paths, and the requested
update. The subagent must read `SCHEMA.md`, update the narrowest relevant page, add any
needed index link, preserve provenance, and append the change to `log.md`. The main
agent reviews the proposed diff before it is accepted.

- [User Profile](../USER.md) — canonical, user-confirmed context and preferences.
- [Workspace Profile](pages/workspace-profile.md) — purpose, scope, and routing for this workspace.
- [Decisions](pages/decisions.md) — durable workspace decisions and rationale.
- [SAP LevelUp](pages/sap-levelup.md) — SAP RAP learning project and its sourced lesson notes.
- [SAP Semantics Annotations](pages/sap-semantics.md) — reusable ABAP CDS/RAP reference for semantic field annotations.
- [SAP Value Help](pages/sap-value-help.md) — reusable RAP F4/value-help and context-filtering reference.
- [SAP Behavior Definition Language](pages/sap-bdl.md) — reusable RAP behavior, implementation, and transaction reference.

## Wiki Operations

- [Wiki Schema](SCHEMA.md) — page conventions and ingest, query, and lint workflow.
- [Inbox](inbox.md) — unprocessed or uncertain material awaiting synthesis.
- [Change Log](log.md) — append-only history of wiki maintenance.
- [Raw Sources](raw/README.md) — source-record storage and evidence guidance.
