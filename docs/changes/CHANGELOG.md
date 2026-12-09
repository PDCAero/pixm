# PIXM change log

One line per change to the schema or examples. Format: `docs/process/ccb-process.md` §3.

## 0.5 (unreleased)

### 2026-12-08 — Performance obstacles as data blocks (DEC-0009)
- CHANGE  PIXM_Features: `PerformanceObstacle` feature (with `PerformanceObstacleTimeSlice`, `…TimeSlicePropertyType`) → data block (global element and type, no time slices); its properties move from the time slice to the block. Compat: breaking. Ref: DEC-0009.
- CHANGE  PIXM_Features: `PerformanceObstacleSet` feature (with `PerformanceObstacleSetTimeSlice`, `…TimeSlicePropertyType`) → data block. Compat: breaking. Ref: DEC-0009.
- REMOVE  PIXM_Features: `PerformanceObstacleSet/numObs` (repeated the number of obstacles). Compat: breaking. Ref: DEC-0009.
- ADD     PIXM_Features: `PerformanceObstacle/designator` (`TextDesignatorType`, 0..1). Compat: none. Ref: DEC-0009.
- CHANGE  PIXM_Features: `PerformanceObstacleSet/referencePointName` `xs:string` → `pixm:TextNameType` (max 60 upper-case characters); definitions and explicit occurrences on the set (fix on touch). Compat: breaking. Ref: DEC-0009.
- CHANGE  examples: Example 2 obstacle sets and obstacles written as data blocks, with designators (`PH1-OBS1` …), without `numObs`. Compat: none. Ref: DEC-0009.
- DOC     tools/lint-baseline.json: 11 fixed entries removed; known-defects S10, S11, S12 counts updated. Compat: none.

### 2026-12-08 — Performance obstacle source reference (DEC-0008)
- ADD     PIXM_Features: `VerticalStructurePropertyType` (embedded `VerticalStructure` or `xlink:href` reference, GML association pattern). Compat: none. Ref: DEC-0008.
- CHANGE  PIXM_Features: `PerformanceObstacleTimeSlice/sourceAIXMObstacle` (`VerticalStructureType`) → `sourceVerticalStructure` (`VerticalStructurePropertyType`). Compat: breaking (no example used it). Ref: DEC-0008.
- DOC     PIXM_Features: `PerformanceObstacle` feature, time slice and its 5 other properties brought into line: definitions, explicit occurrences (fix on touch); `TODO(CCB)` on the reference elevation of `heightAboveReference`. Compat: none.
- DOC     tools/lint-baseline.json: 14 fixed entries removed (`PerformanceObstacle`); known-defects S11, S12 counts updated. Compat: none.
- CHANGE  examples: Example 2 runway-relative obstacles reference their obstructions (`sourceVerticalStructure xlink:href`). Compat: none. Ref: DEC-0008.

### 2026-12-08 — Phased construction activities (DEC-0007)
- ADD     PIXM_Messages: notification `ConstructionActivityNotification` (with time slice: aerodrome designator, name, description, `phase` 0..*) and wrapper; data block `ConstructionPhase` (designator, description, start and end time, work schedule, runway end status, performance runways, obstructions). Compat: none. Ref: DEC-0007.
- ADD     PIXM_Features: `PerformanceRunwayTimeSlice` properties `runwayDirectionDesignator` (`TextDesignatorType`, 0..1) and `runwayExtent` (`gml:SurfacePropertyType`, 0..1). Compat: none. Ref: DEC-0007.
- ADD     PIXM_Codelists: `CodeObstacleDatum` literal `END_TODA`. Compat: none. Ref: DEC-0007.
- DOC     PIXM_Features: `PerformanceRunway` feature, time slice and its 18 existing properties brought into line: definitions, explicit `maxOccurs` (fix on touch); `TODO(CCB)` on slope sign convention, elevation reference point and `fixedCBRValue` primitive. Compat: none.
- DOC     PIXM_Codelists, PIXM_DataTypes: definitions on `CodeObstacleDatumBaseType`, its literals and `CodeObstacleDatumType` (fix on touch). Compat: none.
- CHANGE  examples: `Example 2 - Phased Construction/zrh_phased_obstacles.xml` converted to `constructionActivityNotification-LSZH-28.xml` (six phases; performance runways with obstacle sets and runway outlines; 24 obstacles as `VerticalStructure` obstructions); now validates. Fictional phase dates, name, work schedule and runway status added; DER distances given as `END_TORA` (one negative distance as `BEGIN_TORA`); heights rounded to 4 decimals; splays omitted. Compat: none. Ref: DEC-0007.
- DOC     known-defects: Example 2 removed from E1, E4, E7, E8, E9; counts in S11, S12, E9 updated. Compat: none.
- DOC     tools/lint-baseline.json: 39 fixed entries removed (`PerformanceRunway`, `CodeObstacleDatum`). Compat: none.

### 2026-12-06 — Temporary obstructions (DEC-0006)
- ADD     PIXM_Codelists, PIXM_DataTypes: `CodeDayBaseType` / `CodeDayType` (MON–SUN, ANY; closed, reduced from AIXM 5.1.1). Compat: none. Ref: DEC-0006.
- ADD     PIXM_DataTypes: `TextNameBaseType` / `TextNameType` (AIXM TextName facets, 1–60 characters) and `TextAeronauticalStudyIdentifierBaseType` / `TextAeronauticalStudyIdentifierType` (1–32 characters). Compat: none. Ref: DEC-0006.
- ADD     PIXM_Features: data blocks `VerticalStructurePart` (designator, type, mobile, frangible, point / line / polygon geometry, highest point, `amslHeight`, `aglHeight`, `groundElevation`, vertical datum, horizontal and vertical accuracy, schedule), `Timesheet` (reduced AIXM Timesheet: day, day until, start and end time in UTC, excluded) and `AeronauticalStudyReference` (issuing authority, study identifier). Compat: none. Ref: DEC-0006.
- ADD     PIXM_Features: `VerticalStructureTimeSlice` properties `part` (`VerticalStructurePart`, 0..*) and `aeronauticalStudy` (`AeronauticalStudyReference`, 0..*). Compat: none. Ref: DEC-0006.
- CHANGE  PIXM_Features: `VerticalStructureTimeSlice/name` `xs:string` → `pixm:TextNameType` (free text approved, max 60 upper-case characters). Compat: breaking (values in lower case or over 60 characters no longer valid). Ref: DEC-0006.
- ADD     PIXM_Messages: notification `TemporaryObstructionNotification` (with time slice: aerodrome designator, `obstruction` 0..* as `VerticalStructure`) and wrapper. Compat: none. Ref: DEC-0006.
- DOC     PIXM_Features: `VerticalStructure` feature, time slice and its 10 existing properties brought into line: definitions, explicit `maxOccurs`, declarations regrouped (fix on touch). Compat: none.
- DOC     PIXM_DataTypes: definitions on existing `TimeBaseType` / `TimeType`, now used by `Timesheet` (fix on touch). Compat: none.
- ADD     examples: `Example 6 - Temporary Obstructions` (crane with weekday schedule and FAA study, two-span power line, stockpile polygon). Compat: none.
- ADD     examples: Example 6 `temporaryObstructionNotification-KXXX-minimal-crane.xml` (one crane, location and height only, in place indefinitely with no schedule). Compat: none.
- DOC     tools/lint-baseline.json: 25 fixed entries removed (`VerticalStructure`, `TimeType`). Compat: none.

### 2026-11-21 — Departure intersection and landing exit status notifications (DEC-0005)
- ADD     PIXM_Messages: abstract `AbstractRunwayAccessPointStatus` (with time slice: aerodrome, runway direction and point designators, `closed`, `active`, `restriction` as `UsageLimitation`), and notifications `DepartureIntersectionStatus` and `LandingExitStatus` with time slices and wrappers. Compat: none. Ref: DEC-0005.
- ADD     examples: Example 3 status notifications `departureIntersectionStatus-10-B9.xml` and `landingExitStatus-10-J.xml` (BASELINE + TEMPDELTA). Compat: none.

### 2026-11-21 — LandingExit displacement removed (DEC-0005)
- REMOVE  PIXM_Features: `LandingExit/displacementFromFullLength` (unreleased; no agreed meaning for exits). Example 3 values (all 0) removed. Compat: none. Ref: DEC-0005.

### 2026-11-21 — Example 3 converted to DepartureIntersection / LandingExit (DEC-0005)
- CHANGE  examples: `Example 3 - Landing Exits and Departure Ints` (41 departure intersections, 84 landing exits) converted to the DEC-0005 structure, values kept; AIXM elements replaced by PIXM blocks; headers added. Compat: none.
- FIX     examples: Example 3 vertical datum NAVD88 → EGM_96 (illustrative); elevations rounded to 4 decimal places (schema limit); designators upper-cased (e.g. `E(North)` → `E(NORTH)`); runway direction of landing exits taken from the reference point designator. Compat: none. Ref: DEC-0005.
- DOC     known-defects: E3 and E5 removed (fixed); E9 updated. Compat: none.

### 2026-11-21 — Departure intersection and landing exit features (DEC-0005)
- ADD     PIXM_Features: feature `DepartureIntersection` (with `DepartureIntersectionTimeSlice`, `…TimeSlicePropertyType`): designators, description, entry side, runway reference point, distance reference point and line, usage limitation, entry angle, line-up-and-wait, rolling takeoff, slope, displacement, declared distances, performance runway. Compat: none. Ref: DEC-0005.
- ADD     PIXM_Features: feature `LandingExit` (with `LandingExitTimeSlice`, `…TimeSlicePropertyType`): designators, description, exit side, runway reference point, distance reference point, reference point, usage limitation, exit angle, land-and-hold-short point, maximum/minimum/target exit speed, slope, displacement, declared distances, performance runway. Compat: none. Ref: DEC-0005.

### 2026-11-21 — Shared blocks for departure intersections and landing exits (DEC-0005)
- ADD     PIXM_Codelists, PIXM_DataTypes: `CodeRunwayPointRole` (AIXM 5.1.1 roles + `END_ROLLOUT`), `CodeTirePressureCategory`, `CodePavementEvaluationMethod`, `CodeRunwaySide` (closed) and `CodeVerticalDatum` (open, `OTHER` by CCB exception), each with base and wrapper types. Compat: none. Ref: DEC-0005.
- ADD     PIXM_Features: data blocks `DeclaredDistances`, `ElevatedPoint`, `RunwayReferencePoint`, `BearingStrength`, `UsageLimitation` (global elements, no time slices). Compat: none. Ref: DEC-0005.
- ADD     examples: `Example 5 - Standalone Data Blocks` (runway reference point, declared distances, usage limitation sent on their own). Compat: none.

### 2026-11-21 — Simple runway status messages (port from branch `simple-runway-status`, DEC-0004)
- ADD     PIXM_Messages: new schema file with `PIXMRequest`, `PIXMResponse`, `PIXMMessage` bases and `SimpleRunwayStatusRequest`, `SimpleRunwayStatusResponse`, `SimpleRunwayStatusMessage`, `SimpleRunwayEndStatus`, ported from the unmerged 0.1 branch. Compat: none.
- CHANGE  PIXM_Messages: namespace `…/schema/0.1` → `…/schema/0.5`; include `PIXM_Features.XSD` → `PIXM_Features.xsd`; AIXM import local path → `https://aixm.aero/schema/5.1.1/AIXM_Features.xsd`. Compat: none.
- CHANGE  PIXM_Messages: time-slice substitution head `AbstractPIXMTimeSliceType` → `AbstractPIXMTimeSlice`; `timeSlice` on the three features uses new `…TimeSlicePropertyType` wrappers (DEC-0003); abstract time-slice heads marked `abstract`. Compat: none. Ref: DEC-0003.
- DOC     PIXM_Messages: definitions and explicit `minOccurs`/`maxOccurs` on the three `timeSlice` properties. Compat: none.
- ADD     examples: `Example 4 - Runway Status Messages` (request, response, unsolicited message) on namespace 0.5, with headers, `schemaLocation`, `interpretation` and valid UUIDs. Compat: none.
- ADD     PIXM_DataTypes: `CodeAirportHeliportDesignatorBaseType` / `CodeAirportHeliportDesignatorType` (3–6 upper-case letters or digits, ported from AIXM 5.1.1). Compat: none. Ref: DEC-0004.
- CHANGE  PIXM_Messages: `airportId` (`aixm:CodeAirportHeliportDesignatorType`) → `aerodromeDesignator` (`pixm:CodeAirportHeliportDesignatorType`); `runwayEndId` (`aixm:TextDesignatorType`) → `runwayDirectionDesignator` (`pixm:TextDesignatorType`); AIXM import removed. Compat: none (not previously released). Ref: DEC-0004.
- CHANGE  PIXM_Messages: `openLanding`, `openTakeoff`, `success`, `provideNextExpectedChange` `xs:boolean` → `pixm:CodeYesNoType`; `requestTimestamp`, `responseTimestamp`, `timeInstant` `xs:dateTime` → `pixm:DateTimeType`. Compat: none (not previously released). Ref: DEC-0004.
- RENAME  PIXM_Messages: bases `PIXMRequest…` → `AbstractPIXMRequest…`, `PIXMResponse…` → `AbstractPIXMResponse…`, `PIXMMessage…` → `AbstractPIXMNotification…` (elements and types). Compat: none (not previously released). Ref: DEC-0004.
- DOC     PIXM_Messages: definitions with sources on all types and properties. Compat: none.

### 2026-11-20 — AIXM time-slice structure (DEC-0003)
- ADD     PIXM_Features: `…TimeSlicePropertyType` for all 61 features (contains one `…TimeSlice`). Compat: none.
- CHANGE  PIXM_Features: `timeSlice` on all 61 features `…TimeSliceType` → `…TimeSlicePropertyType`. Compat: breaking. Ref: DEC-0003.
- RENAME  PIXM_AbstractGML_ObjectTypes: element `AbstractPIXMTimeSliceType` → `AbstractPIXMTimeSlice`; all 61 `substitutionGroup`s updated. Compat: rename.
- CHANGE  PIXM_AbstractGML_ObjectTypes: `AbstractPIXMTimeSlice` added to substitution group `gml:AbstractTimeSlice`. Compat: none.
- DOC     PIXM_Features: definitions and explicit `minOccurs`/`maxOccurs` on the 61 `timeSlice` properties (fix on touch). Compat: none.

### 2026-11-20 — Repository layout and namespace 0.5
- CHANGE  all schema files: namespace `http://www.pixm.aero/schema/0.1` → `http://www.pixm.aero/schema/0.5`. Compat: breaking.
- CHANGE  all schema files: moved `schema/` → `schema/0.5/`; `PIXM_Features.XSD` and `PIXM_Codelists.XSD` → lower-case `.xsd`. Compat: none (file location only).
- CHANGE  PIXM_Features: AIXM 5.1.1 import `schemaLocation` → `https://aixm.aero/schema/5.1.1/AIXM_Features.xsd` (was a path outside the repo). Compat: none.
- FIX     examples (all): namespace → `…/schema/0.5` (Example 3 was `http://www.pixm.aero/pixm/1.0`). Compat: none.
- FIX     examples (all): `schemaLocation` → relative path to `schema/0.5/PIXM_Features.xsd`; added where missing (Example 2, Example 3); local GML path → official URL (`temporal_example.xml`). Compat: none.
- CHANGE  examples: folder `Example 3 - Landing Exits & Departure Ints` → `Example 3 - Landing Exits and Departure Ints`. Compat: none.

### 2026-11-19 — Governance baseline (DEC-0001)
- CHANGE  PIXM_DataTypes: `TextSettingBaseType` maxLength 80 added. Compat: breaking.
