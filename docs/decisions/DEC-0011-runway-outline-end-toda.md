# DEC-0011: Runway outline, END_TODA obstacle datum, and the Example 2 data

- Date: 2026-12-23
- Status: Decided
- Affected elements: `PerformanceRunwayTimeSliceType/surfaceExtent` (new); `CodeObstacleDatum`
  literal `END_TODA` (new); `ObstacleAccountabilitySplayTimeSliceType/maxTypicalHalfWidth` and
  `splayTypicalGrowthRate` (made optional);
  `examples/Example 2 - Phased Construction/zrh_phased_obstacles.xml`

## Context
Rewriting Example 2 (DEC-0007) against the 0.5 schema showed:
- Six construction phases of LSZH runway 28, each a performance runway with its own obstacle
  set and splay. All six are valid from 2026-01-01 with no end: the data has no phase dates.
- Each runway carries its outline as a polygon. `PerformanceRunwayTimeSlice` had no geometry.
- The splays give their half-widths without a unit and no `maxTypicalHalfWidth` or
  `splayTypicalGrowthRate`, both required.
- Obstacles are measured from "DER". Every phase has a 60 m clearway (TODA = TORA + 60 m).
  PANS-OPS defines DER as the end of the runway or clearway as appropriate. The obstacle
  datum codelist had only `BEGIN_TORA` and `END_TORA`.
- One phase 2 entry lies 27 m before DER; `longitudinalDistance` cannot be negative.

## Decisions
1. **Layout:** one file, the six `PerformanceRunway` features in a `gml:FeatureCollection`
   (as in `takeoffResponse-01R-UAS-combined.xml`; a PIXM collection is still TODO(CCB)).
   The phases are alternatives, not a timeline, since they have no dates.
2. **Runway outline:** `PerformanceRunwayTimeSliceType` gains `surfaceExtent`
   (`gml:SurfacePropertyType`, 0..1), following AIXM 5.1.1 `RunwayElement/extent`
   (checked against the cached AIXM XSD). The other properties of the time slice were
   documented (fix on touch).
3. **Splay units:** `initialHalfWidth` 90 and `maxHalfWidthAfterTurn` 900 are given `uom="M"`,
   the ICAO Annex 6 splay values; every other distance in the file is in meters.
4. **Missing required values:** `maxTypicalHalfWidth` and `splayTypicalGrowthRate` are made
   optional (DEC-0009 rule).
5. **DER:** in Example 2, DER is the end of the clearway. `CodeObstacleDatum` gains
   `END_TODA`; the distances are kept as given with datum `END_TODA`.
   (Example 1 maps DER to `END_TORA`; TORA = TODA there, so both readings agree.)
6. **Obstacle before DER:** the phase 2 entry at -27 m from DER is written as 2,533 m from
   `BEGIN_TORA` (TODA 2,560 m - 27 m), the same position with a datum that keeps the
   distance positive.

## Rationale
- One file keeps the phases together, as the CCB built the scenario.
- The runway outline is part of what the phasing documents exchange; `surfaceExtent` matches
  the obstacle `surfaceExtent` (DEC-0009).
- `END_TODA` keeps the source distances unchanged instead of shifting every value by 60 m.

## Still open
- `lateralDistance` has no side (left / right of the flight path); all Example 2 values are
  positive. TODO(CCB).
- Obstacle `type` is `OTHER` for every Example 2 obstacle (free text, kept as given).
- Runway slope sign convention and the reference point of runway `elevation` (TODO(CCB)
  notes in the schema).
