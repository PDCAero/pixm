# DEC-0008: Obstacle location

- Date: 2026-12-18
- Status: Decided
- Affected elements: `ObstacleTimeSliceType/location`

## Context
`ObstacleTimeSliceType` had heights, accuracies and identification but no
position, so an obstacle could not be located. The legacy examples carried a
position in an element the schema did not define (`pixm:position`, a `gml:Point`).
The obstacle position is one of the primary values of the standard.

## Decision
1. Add `location` (0..1) to `ObstacleTimeSliceType`, reusing the `ElevatedPoint`
   block from DEC-0005 rather than a new geometry property (principle 6).
2. The elevation of the highest point stays in `amslHeight`. An elevation given
   in `location` is the elevation of the ground at the base of the obstacle.
3. Optional, like other properties (principle 5); making it mandatory needs a
   separate CCB decision.

## AIRM and other standards
AIXM 5.1.1 puts the position on `VerticalStructurePart` as
`horizontalProjection_location` (`aixm:ElevatedPointPropertyType`). PIXM's
obstacle has no parts, so the location is on the time slice. Whether the AIXM
`ElevatedPoint` elevation there is the base or the top: TODO(VERIFY).
AIRM: TODO(AIRM-URN).
