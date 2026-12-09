# DEC-0007: Phased construction activities (MVP)

- Date: 2026-12-08
- Status: Decided (minimum viable model; for review and elaboration by the full CCB). Item 7 amended by DEC-0008.
- Affected elements: new notification `ConstructionActivityNotification` and block
  `ConstructionPhase` in `PIXM_Messages`; `PerformanceRunway` (new properties
  `runwayDirectionDesignator`, `runwayExtent`); `CodeObstacleDatum` (new literal
  `END_TODA`); Example 2 converted

## Context
Aerodromes need to tell aircraft operators simply where and when construction work
takes place, together with the performance-related information that applies during
it. Example 2 already held phasing information provided by an aerodrome (LSZH
runway 28, six phases): per phase, a performance runway with a runway outline and
runway-relative obstacles, and the obstacles themselves as polygons with heights.
It had no project or phase structure (phases existed only as XML comments) and did
not validate (known defect E9). DEC-0006 deferred grouping obstructions into a
construction project to this concept. AIXM 5.1.1 has a `WorkArea` feature (type,
extent, activation schedule) but no project or phase.

## Decisions
1. **Structure (C1).** A construction activity (the project) with phases. Sent as the
   notification `ConstructionActivityNotification` (aerodrome designator, name,
   description, phases), following DEC-0004 / DEC-0006. The phase is an embedded
   block `ConstructionPhase`.
2. **AIXM WorkArea (C2): ignored for now.** The MVP keeps the content already used
   in Example 2 (performance runways and obstacles) and adds the project and phase
   structure around it.
3. **Time (C3).** Time slices give the period of validity of the data, not the
   duration of a phase. A phase carries its own `startTime` and `endTime` (UTC) and
   an optional `workSchedule` (the `Timesheet` of DEC-0006), so phases can overlap
   and all appear in one message.
4. **Content per phase (C4).** Runway end availability (`SimpleRunwayEndStatus`,
   DEC-0004), performance runway definitions (`PerformanceRunway`) and obstructions
   (`VerticalStructure`, DEC-0006). Departure intersection and landing exit status
   are candidates for later.
5. **Embedding (C5).** All content is embedded in the phase for the MVP; references
   wait for xlink-capable property types (open.md #12).
6. **Free text (C6).** Optional `name` (`TextNameType`) and `description`
   (`TextNoteType`) on the activity and `description` on each phase, for human
   readers.
7. **Example (C7).** Example 2 is converted to the new structure, keeping all six
   phases provided by the aerodrome, and labeled illustrative. Its obstacles appear
   in both forms: as obstructions (`VerticalStructure` with a polygon part) and as
   runway-relative `PerformanceObstacle`s in the obstacle set of the phase's
   performance runway; the performance obstacles do not repeat the structure
   (`sourceAIXMObstacle` not used).
8. **Obstacle datum.** The example's "DER" distances are given from `END_TORA`, which
   is the correct reference for these values. `END_TODA` is added to the closed
   codelist `CodeObstacleDatum` (CCB, 2026-12-08).
9. **Runway outline.** The example's runway outline per phase is kept as a new
   optional property `runwayExtent` (polygon) on `PerformanceRunway`.
10. **Splays.** The obstacle accountability splays of the example are omitted from
    the MVP: they lack values that `ObstacleAccountabilitySplay` currently requires
    (open.md #8).
11. **Deliverable (C8).** A normative schema change on this branch.

Also decided while implementing (for CCB confirmation): `PerformanceRunway` had no
runway identification other than the AIXM reference scheduled for removal (known
defect S1), so a performance runway embedded in a phase could not say which runway
it describes. An optional `runwayDirectionDesignator` is added, following DEC-0004.
This does not settle open.md #6 (the PIXM reference type).

## Rationale
The phase structure is the smallest addition that lets an aerodrome send the
information it already provides, grouped by phase and with explicit phase dates.
Keeping data validity in time slices and phase timing in properties follows AIXM
practice and keeps both visible in one message. Reusing existing blocks (runway
status, performance runway, vertical structure, timesheet) avoids new near-duplicates.
