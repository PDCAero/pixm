# DEC-0013: Temporary obstructions

- Date: 2026-12-06
- Status: Decided (preliminary; for review by the full CCB)
- Renumbered: first recorded as DEC-0006, a number also used by the GRF decision;
  renumbered DEC-0013 on 2026-12-29 (CCB). GRF keeps DEC-0006.
- Affected elements: feature `VerticalStructure` (reworked); new blocks
  `VerticalStructurePart`, `Timesheet`, `AeronauticalStudyReference`; new codelist
  `CodeDay`; new text types `TextNameType`, `TextAeronauticalStudyIdentifierType`;
  new notification `TemporaryObstructionNotification` in `PIXM_Messages`

## Context
Aerodromes need to tell aircraft operators where temporary obstructions near the
aerodrome are, so that operators can consider them in performance calculations
where their procedure design requires it. The CCB's outline of the information
needed:
- primary: location as a geometry (point, line, polygon, perhaps multi-geometries),
  elevation above mean sea level, height above ground, ground elevation, mobile,
  frangible, type, lighted, latitude and longitude;
- secondary: name, horizontal accuracy, vertical accuracy, vertical datum, FAA
  OE/AAA reference, group, marking.

This is kept apart from the temporary construction concept that comes next;
construction will be able to point at obstructions.

PIXM already had `Obstacle` (no location; `studyNumber`, `aglHeight`, `amslHeight`),
`VerticalStructure` (a partial AIXM copy without parts or geometry) and
`PerformanceObstacle` (runway-relative, for SCAP-style calculations, pointing to
either). AIXM 5.1.1 models obstacles as `VerticalStructure` with
`VerticalStructurePart`s, each with one geometry (point, curve or surface),
`verticalExtent`, `mobile`, `frangible` and a schedule (`Timesheet`), which is also
how digital NOTAM expresses obstacles.

## Decisions
1. **Where it lives (T1).** A new notification `TemporaryObstructionNotification` in
   `PIXM_Messages` (the DEC-0004 / DEC-0005 pattern), carrying the aerodrome
   designator and any number of obstructions. The construction concept will
   later be able to point at obstructions.
2. **Feature (T2).** The obstruction is a `VerticalStructure`, not a
   `PerformanceObstacle` (which fits the SCAP framework) and not `Obstacle`
   (unchanged). The existing PIXM `VerticalStructure` is extended. "Temporary"
   is expressed by the period of validity of its time slices.
3. **AIXM reuse (T3): adapt.** AIXM `VerticalStructurePart` is adapted as the PIXM
   data block `VerticalStructurePart`; a structure has 0..* parts. The AIXM
   structure is kept close so that the digital NOTAM encoding of an obstacle can
   be mapped to PIXM (mapping only, no NOTAM fields: `docs/mappings/aixm-5.1.1.md`).
4. **Geometry (T4, T5).** One geometry per part: a point (`location`), a line
   (`linearExtent`) or a polygon (`surfaceExtent`), as GML properties. Several
   geometries are several parts. Latitude and longitude come from the geometry.
   An optional `highestPoint` gives the position of the highest point of a line
   or area. A line whose height varies along its length (a power line on a
   hillside), which AIXM cannot express, is an open point (open.md #15).
5. **Heights (T6).** Per part: `amslHeight` (top above mean sea level),
   `aglHeight` (top above the ground), `groundElevation`, and `verticalDatum`
   (`CodeVerticalDatum`, DEC-0005). The names `aglHeight` / `amslHeight` are
   approved by the CCB, and AGL / AMSL are added to the accepted terms. For a
   mobile part the heights are its maximum. No consistency rule
   (top = ground + height) for now; one may be added later as Schematron.
6. **Vertical datum default.** NAVD88 is the expected datum for US data, but no
   datum is implied when `verticalDatum` is absent (no exception to principle 2);
   the definition says it should be given with any elevation; examples use NAVD88.
   A Schematron rule may require it later.
7. **Accuracy (T7).** Horizontal and vertical accuracy are distances with units;
   no confidence level is implied, since none can practically be provided.
8. **Type, mobile, frangible, lighted (T8, T9).** `CodeVerticalStructure` (AIXM list,
   existing) is reused for the structure and the part; yes/no values use
   `CodeYesNoType`. Marking detail (pattern, colors) is not added (T10); the
   existing `markingICAOStandard` flag is kept.
9. **Group (T11).** AIXM meaning: the structure is a group of objects. Grouping
   obstructions into a construction project is left to the construction concept.
10. **Name (T12).** Free text approved for the name of a vertical structure, as
    `TextNameType` (new; the AIXM TextName facets: 1–60 upper-case characters, so
    names map to AIXM without change).
11. **Aeronautical study (T13).** A generic `AeronauticalStudyReference` block with
    `issuingAuthority` (a designator, e.g. FAA) and `studyIdentifier` (new
    `TextAeronauticalStudyIdentifierType`, 1–32 characters), with the FAA OE/AAA
    case as the US example. Whether the authority should be a codelist is open
    (open.md #16).
12. **Schedule (T14).** A part may carry its own schedule: a reduced AIXM
    `Timesheet` with `day`, `dayTil`, `startTime`, `endTime` (UTC) and `excluded`,
    within the period of validity of the time slice. No dates, local time,
    daylight saving or sunrise/sunset events. Days use a new closed codelist
    `CodeDay` (MON–SUN, ANY), reduced from the AIXM list by leaving out days that
    depend on a local calendar (working days, holidays).
13. **Link to performance obstacles (T15).** The obstruction is information from the
    aerodrome; it is not tied to runways. An operator can link it to a
    `PerformanceObstacle` for its own records through the existing
    `PerformanceObstacle` property `sourceAIXMObstacle` (type `VerticalStructureType`).
14. **Deliverable (T16).** A normative schema change on this branch; revisions after
    full CCB review are made on a later branch.

## Rationale
Adapting the AIXM vertical structure keeps PIXM close to the AIXM and digital
NOTAM encoding of obstacles without importing AIXM (DEC-0001), and its parts give
multiple geometries, per-part heights and schedules without new GML multi-geometry
types. Keeping the obstruction separate from runway-relative performance obstacles
leaves the decision to consider it with the operator.
