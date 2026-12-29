# DEC-0010: Line obstacles, turn end by heading change, and the 28R example data

- Date: 2026-12-18
- Status: Decided
- Affected elements: `ObstacleTimeSliceType/linearExtent` (new), `ObstacleTimeSliceType/aglHeight`
  and `studyNumber` (made optional), `FlightPathTurnDefinitionTimeSliceType/turnEndHeadingChange` (new);
  Example 1 runway 28R files

## Context
Rewriting the Example 1 runway 28R examples (DEC-0007) showed:
- A power line obstacle (PG&E 115 kV) given as a 3D line with a height at each vertex.
  The obstacle could hold only a point (DEC-0008) or a surface (DEC-0009).
- The 28R obstacles carry `amslHeight` but no `aglHeight` or `studyNumber`, both required.
- The TR0 request ends its turn after a 14 degree heading change. The turn time slice
  can end a turn only by distance or by point.
- The TR0 and PNV requests point to obstacles that are not in the file (some are in the
  28R base file, `obs-xmsn-02` and `obs-06-315000` nowhere). The PNV request points to
  two external GML files (UAS areas, VFR flyways) that are not in the repository.

## Options (line obstacles)
- Adapt AIXM 5.1.1 `VerticalStructurePart/horizontalProjection_linearExtent` as a 2D GML curve.
- The same with 3D coordinates (needs a compound horizontal + height CRS).
- Ignore: give the line a point `location` only.

## Decisions
1. **Line obstacles:** `ObstacleTimeSliceType` gains `linearExtent`
   (`gml:CurvePropertyType`, 0..1) beside `location` and `surfaceExtent`, following AIXM
   5.1.1 `horizontalProjection_linearExtent` (checked against the cached AIXM XSD). The line
   is 2D. Heights that vary along the line are not carried; each obstacle-set entry gives
   the height where the flight path crosses the line. In the 28R data the dropped vertex
   heights (169 to 1,221 ft) exceed the line's `amslHeight` (454 ft) in places, so their
   meaning (conductor or ground elevation, datum) is unclear: TODO(VERIFY) with the source.
2. **Missing required values:** `ObstacleTimeSliceType/aglHeight` and `studyNumber` are made
   optional, applying the DEC-0009 rule ("make each optional as found").
3. **Turn end by heading change:** `FlightPathTurnDefinitionTimeSliceType` gains
   `turnEndHeadingChange` (`pixm:ValAngleType`, 0..1): the change of heading flown in the
   turn, as an absolute value. The turn direction has no property yet (TODO(CCB)).
   The other properties of the turn time slice were documented (fix on touch).
4. **Missing obstacles in TR0 and PNV:** obstacles defined only in the 28R base file are
   copied from it. `obs-xmsn-02` is read as `obs-xmsn-01`, the power line in the same file.
5. **PNV request:** held until the UAS area and VFR flyway source data are supplied. The
   PNV response is rewritten now.

## Applied by Claude, for CCB confirmation
- `obs-06-315000` (TR0, "Building", 136 ft at 7,467 ft) is defined nowhere. It is read as
  `obs-06-314990` ("Building", 133 ft at 7,408 ft in the base file), which TR0 defines
  but does not otherwise reference. This applies decision 4 to a case the CCB did not see:
  the question named `obs-06-315000` as present in the base file, which was wrong.

## Rationale
- `linearExtent` completes the AIXM point / line / surface choice. The three stay
  separately optional for now; whether exactly one is required is a business rule.
- A 3D line would need a compound CRS, which is not yet settled for PIXM.
- Heading change is a common way to define the end of a departure turn.

## Still open
- Turn direction (left / right) for `FlightPathTurnDefinitionTimeSlice` (TODO(CCB)).
- Scale of `fixedGradientLossValue`: decided percent (DEC-0014, 2026-12-29).
- The reference point of flight path
  distances, and the height reference of `turnStartGrossHeight` / `turnStartNetHeight`
  (TODO(CCB) notes in the schema).
- Obstacle-set entries for terrain ("Terrain+Trees"), which have no source obstacle and
  are left out under DEC-0009 decision 2. Terrain may need its own source type.
- `urn:ogc:def:crs:ESRI::103893` (28R projected coordinates) kept as given: TODO(VERIFY).
