# DEC-0009: Performance obstacles and obstacle sets as data blocks

- Date: 2026-12-08
- Status: Decided
- Affected elements: `PerformanceObstacle` and `PerformanceObstacleSet` (features with
  time slices → data blocks); `PerformanceObstacleSet/numObs` removed;
  `PerformanceObstacle/designator` added; `PerformanceObstacleSet/referencePointName`
  type; Example 2

## Context
Every PIXM type was a feature with time slices (open.md #12). In Example 2 a
runway-relative obstacle sat three time slices deep (performance runway, obstacle
set, obstacle): 33 of the example's 64 time slices only repeated the validity of the
performance runway that contained them. A performance obstacle is a measurement
within a performance runway definition and is valid exactly as long as that
definition; it has no life of its own to track over time.

## Decisions
1. **Data blocks.** `PerformanceObstacle` and `PerformanceObstacleSet` are data blocks
   (global element and type, no time slices, no `gml:id`), like the DEC-0005 blocks.
   Their validity is that of the `PerformanceRunway` (or other feature) that contains
   them. This settles open.md #12 for these two types only.
2. **`numObs` removed.** It only repeated the number of obstacles listed and could
   contradict them.
3. **`designator` added** (optional) to `PerformanceObstacle`, unique within its set, so
   results such as `PerformanceObstacleClearance` can refer to an obstacle without a
   feature identity.
4. **Kept as features:** `VerticalStructure` (a real-world object referenced across
   messages and tracked over time) and `PerformanceRunway` (also sent on its own).
5. **Fix on touch:** `referencePointName` `xs:string` → `pixm:TextNameType`;
   `referencePointGeometry` left as `gml:PointType` with a `TODO(CCB)` (a geometry
   rather than a geometry property, and overlapping each obstacle's datum).

## Rationale
Time slices belong to things whose state is tracked over time. Removing them from
values that only exist inside a runway definition removes repeated metadata and
nesting without losing information; Example 2 shrinks from 1,443 to 1,101 lines.
