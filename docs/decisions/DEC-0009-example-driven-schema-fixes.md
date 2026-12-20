# DEC-0009: Schema changes found while replacing the legacy examples

- Date: 2026-12-18
- Status: Decided
- Affected elements: `ObstacleTimeSliceType/surfaceExtent`;
  `PerformanceObstacleTimeSliceType` (`sourceObstacle` | `sourceAIXMObstacle`);
  twelve properties made optional (listed below)

## Context
Writing the new Example 1 examples (DEC-0007) against the 0.5 schema showed:
- `nilReason` cannot mark a missing value anywhere in PIXM 0.5: no property is
  `nillable`, and an empty value never matches its base type (decimal, code or
  pattern). AIXM avoids this with `nillable="true"` and `xsi:nil`.
- Some required properties are absent from the legacy data, and a TEMPDELTA time
  slice, which carries only what changes, cannot hold them at all.
- Area obstacles (marine areas, areas where unmanned aircraft are flown, VFR
  corridors) are polygons, but obstacle `location` (DEC-0008) holds only a point.
- An obstacle-set entry could name no source obstacle.

## Decisions
1. **Missing required values:** each required property that the legacy data lacks
   is made optional (`minOccurs="0"`), as found, rather than given an invented
   value. Fixing the nil mechanism is left to the 0.9 global edits (known defect S16).
   Made optional so far:
   - `FlightPathConfigurationSettingsTimeSliceType`: `finalSegObstacleClearanceChoice`, `screenHeight`
   - `ObstacleAccountabilitySplayTimeSliceType`: `maxHalfWidthAfterTurn`, `splayTurningGrowthRate`
   - `TakeoffCGConfigurationSettingsTimeSliceType`: `airplaneCG`
   - `TerminalEnvironmentalSettingsPropertyGroup`: `actualOutsideAirTemp`, `windGustComponent`
     (the group is shared, so this applies to takeoff and landing environmental settings)
   - `TakeoffSpeedConfigurationSettingsTimeSliceType`: `finalClimbSpeed`
   - `TakeoffThrustConfigurationSettingsTimeSliceType`: `maxThrustReduction`
   - `TakeoffResponseTimeSliceType`: `calculationTimestamp`, `calculatorId`, `inputId`
     (as already in the landing response)
2. **Obstacle source:** each obstacle-set entry gives exactly one source:
   `sourceObstacle` (PIXM) or `sourceAIXMObstacle` (vertical structure). The
   choice was optional before. A legacy entry without a source is left out of
   the new example and listed in the change log.
3. **Area obstacles:** `ObstacleTimeSliceType` gains `surfaceExtent`
   (`gml:SurfacePropertyType`, 0..1) beside `location`, following AIXM 5.1.1
   `VerticalStructurePart/horizontalProjection_surfaceExtent`. Heights stay in
   `aglHeight` / `amslHeight`.
4. **Coordinates:** legacy polygons that name no coordinate reference system are
   labeled `urn:ogc:def:crs:EPSG::2227` (NAD83 / California zone 3, US feet),
   TODO(VERIFY) against the data source.

## Correction
The splay surfaces (`surfaceExtent_3D` / `surfaceExtent_2D`) were first reported
as both required; the schema requires one of the two, so no change was made there.

## Still open
- Line obstacles (legacy 28R examples use `MultiCurve`): decided in DEC-0010.
- A PIXM collection for sending several features in one message: the examples use
  the deprecated `gml:FeatureCollection` where needed (TODO(CCB)).
