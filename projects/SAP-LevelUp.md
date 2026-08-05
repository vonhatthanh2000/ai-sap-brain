# SAP LevelUp

## Project ID

`sap-levelup`

## Purpose

Speed up the process of learning SAP RAP (Restful ABAP Programming). The user documents daily what they've learned, and the project extracts highlights and insights from those notes (potentially including code syntax). Based on spaced repetition, it should resurface past knowledge for the user to revise.

## Status

ACTIVE

## Repository

- Remote: NONE
- Local path: UNKNOWN
- Connection mode: INDEPENDENT
- Remote default branch: NONE

## Authoritative Files

- UNKNOWN

## Important Commands

- Run: UNKNOWN
- Test: UNKNOWN

## Important Outputs

- Daily learning log entries (SAP RAP notes, including syntax examples)
- Extracted highlights & insights from daily entries
- Spaced-repetition revision schedule/prompts

## People or Roles

- User: learner of SAP RAP, maintains daily notes

## Durable Facts

- [FACT] The subject being learned is SAP RAP (Restful ABAP Programming). Source: `user confirmation`
- [FACT] Learning notes are captured on a daily basis. Source: `user confirmation`
- [FACT] The system should apply spaced repetition to resurface prior knowledge for revision. Source: `user confirmation`

## Confirmed Decisions

- [DECISION] Daily notes will be processed to extract highlights, insights, and possibly syntax examples. Rationale: Makes it faster to review what was learned without re-reading full notes. Source: `user confirmation`
- [DECISION] Revision will follow a spaced-repetition approach rather than a fixed daily repeat-all approach. Rationale: Improves long-term retention efficiency. Source: `user confirmation`

## Open Questions

- Where will daily notes be stored (local path, repo, or another tool)?
- What format should daily notes be written in (plain text, Markdown, structured template)?
- What tool/mechanism should implement the spaced-repetition scheduling (e.g., simple algorithm, external app, custom script)?
- Should highlights/insights be stored separately from raw daily notes, and if so, where?
- What defines a "highlight" or "insight" — is there a specific extraction format desired (e.g., syntax snippet + explanation)?
