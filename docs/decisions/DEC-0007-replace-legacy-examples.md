# DEC-0007: Replace the legacy examples

- Date: 2026-12-18
- Status: Decided
- Affected elements: `examples/Example 1 - Airspace Coordination - Takeoff` (16 files),
  `examples/Example 2 - Phased Construction/zrh_phased_obstacles.xml`,
  `examples/temporal_example.xml`

## Context
Examples 1 and 2 and `temporal_example.xml` predate the current schema and fail
validation (889 errors; known defects E1, E2, E4, E6–E9). Open question 11 asked
whether to fix them line by line or replace them.

## Options considered
- Fix each file in place: shows every change, but a line-by-line review of mostly
  breaking changes is hard to follow.
- Write new examples against the current schema with the same content.

## Decision
1. Write new examples against the current schema (0.5) with the same content, or
   as close to it as the schema allows. The 0.9 migration follows as a separate change.
2. Example 1 keeps all 16 files (8 requests, 8 responses), renamed consistently
   (e.g. `takeoffRequest_01R_UAS.xml` → `takeoffRequest-01R-UAS.xml`).
3. `temporal_example.xml` is deleted, not replaced.
4. Content whose old element has a renamed or moved equivalent is mapped to it.
   Content with no equivalent in the schema is listed for the CCB before it is
   dropped. Values the schema requires but the old example did not give are not
   invented. (First recorded as "written empty with `nilReason="missing"`"; that
   does not validate in 0.5, so such properties are made optional instead: DEC-0009.)

## Rationale
A reviewer compares the new examples with the old data, not a diff of mostly
breaking edits. Keeping the content means the examples still show the scenarios
the CCB built them for.
