# PIXM change log

One line per change to the schema or examples. Format: `docs/process/ccb-process.md` §3.

## 0.9 (unreleased)

0.5 was never released; its entries below are part of 0.9. Namespace and schema folder renamed 0.5 → 0.9 on 2026-12-29.

### 2026-12-29 — 0.9 migration step 4: namespace and folder renamed 0.5 → 0.9 (DEC-0014)
- CHANGE  all schema files: namespace `http://www.pixm.aero/schema/0.5` → `http://www.pixm.aero/schema/0.9`; `version="0.5"` → `version="0.9"`; folder `schema/0.5/` → `schema/0.9/`. Compat: breaking (every instance must use the new namespace). Ref: DEC-0014.
- CHANGE  examples (all 33): namespace, `xsi:schemaLocation` (`../../schema/0.9/…`) and header `PIXM: 0.9`. All validate. Compat: none. Ref: DEC-0014.
- DOC     tools: `validate.py`, `schema_cache.py`, `README.md` and the 1,614 `lint-baseline.json` entries point at `schema/0.9/` (no entry added or removed). Compat: none.
- DOC     CLAUDE.md §3.1 and §9, `README.md`, `schema/README.md`, `examples-guide.md`, `aixm-5.1.1.md` title, `open.md` #4: version 0.9. Decision records and this change log keep 0.5 where they describe the past. Compat: none.

### 2026-12-29 — 0.9 migration step 3: GRF runway condition reporting moved into the schema (DEC-0006, DEC-0014)
- ADD     PIXM_Codelists, PIXM_DataTypes: `CodeRunwayThird`, `CodeRunwayCondition` (RWYCC 6 to 0), `CodeContaminantCoverage` (coverage bands) and `CodeGRFContaminant` (single GRF contaminants), each as `…BaseType` + `…Type`. Compat: none. Ref: DEC-0006.
- ADD     PIXM_Features: data blocks `GRFRunwayConditionReport`, `RunwayContamination`, `RunwaySectionContamination`, `SurfaceContaminationLayer`, `Ridge`. Compat: none. Ref: DEC-0006.
- ADD     PIXM_Features: `PerformanceRunwayTimeSliceType/grfRunwayConditionReport` (0..1), after `contamDefinition`; both optional (B8). Compat: none. Ref: DEC-0006.
- ADD     PIXM_Messages: `GRFRunwayConditionNotification` (notification), `RunwayContaminationClearanceRequest` (request) and the block `MinimumRunwayClearance`. Compat: none. Ref: DEC-0006.
- CHANGE  (relative to the prototype) value properties of the moved types are `nillable="true"` (S16 rule); content otherwise unchanged. Compat: none. Ref: DEC-0014.
- ADD     examples: `Example 7 - GRF Runway Condition Reporting/` with `grfRunwayConditionNotification-RWY-28.xml`, `performanceRunway-LXXX-28-SCAP-and-GRF.xml` and `runwayContaminationClearanceRequest-RWY-28.xml`, moved from `docs/proposals/grf/examples/` and pointed at the schema. All validate. Compat: none. Ref: DEC-0006.
- FIX     examples (GRF performance runway): `aerodromeDesignator` `lxxx` → `LXXX`. Compat: none.
- REMOVE  examples (GRF notification): whole-runway `runwayConditionCode`, `contaminant` and `depth` on `runwayContamination` (not in the schema; open question 14). Listed in the file header. Compat: none. Ref: DEC-0014.
- REMOVE  docs: `docs/proposals/grf/` (prototype XSD, README, examples). Concept mapping and prototype decisions A1–A6, B6 moved to DEC-0006; open points to DEC-0006 "Still open". Compat: none. Ref: DEC-0014.
- DOC     mapping `aixm-5.1.1.md`: GRF section (verified against the cached AIXM 5.1.1 XSD) and no-equivalent rows. `schema/README.md`, `open.md` #14, DEC-0006 (implementation), DEC-0014 decision 9 updated. Compat: none.

### 2026-12-29 — 0.9 migration step 2: value properties nillable (known defect S16, DEC-0014)
- CHANGE  PIXM_Features (448), PIXM_Messages (14), PIXM_DataTypes (2): `nillable="true"` added to all 464 property elements typed with a `Code…Type`, `Val…Type` or `Text…Type` (79 types, all carrying `nilReason`). A missing value is now valid as `<x xsi:nil="true" nilReason="…"/>`; a measure keeps its required `uom`. Types, multiplicities and meanings unchanged; existing instances stay valid (known defect S16). Compat: none. Ref: DEC-0014.
- CHANGE  examples (28R TR0 response): `firstSegLimitWeight` and `secondSegLimitWeight`, omitted in the 0.5 rewrite because empty values did not validate, restored as `xsi:nil="true" nilReason="unknown" uom="LB"`; header updated. Validates. Compat: none. Ref: DEC-0014.
- DOC     `xsd-patterns.md` §5: nillable value properties and the nil form; §8 checklist item. `examples-guide.md`: how to write a missing value. DEC-0014: decision 8 (a nil measure keeps its `uom`). Known defect S16 removed (fixed). Compat: none.

### 2026-12-29 — 0.9 migration step 1: known defects S4, S6, S7, S8, S11 (DEC-0014)
- FIX     PIXM_Features: `PerformanceProfile` element given `substitutionGroup="pixm:AbstractPIXMFeature"` (was missing; known defect S4). Compat: none. Ref: DEC-0014.
- CHANGE  PIXM_Measures: `uom` optional → required on the 14 measure types that had one (`ValAngleType`, `ValBearingType`, `ValBrakeEnergyType`, `ValDepthType`, `ValDistanceType`, `ValDistanceSignedType`, `ValDistanceVerticalType`, `ValDurationType`, `ValFLType`, `ValPressureType`, `ValSpeedType`, `ValTemperatureType`, `ValThrustSettingType`, `ValWeightType`) (known defect S6). Compat: breaking (a value without `uom` is now invalid). Ref: DEC-0001, DEC-0014.
- ADD     PIXM_UoM: `UomSlopeType`, closed unit list with one literal, `PERCENT` (known defect S7). Compat: none. Ref: DEC-0014.
- CHANGE  PIXM_Measures: `ValSlopeType` gets a required `uom` (`pixm:UomSlopeType`) and `ValRunwayEntryAngleType` a required `uom` (`pixm:UomAngleType`); neither had one (known defect S7). Compat: breaking. Ref: DEC-0014.
- REMOVE  PIXM_Measures: `ValMagneticVariationBaseType`, `ValMagneticVariationType`, `ValMagneticVariationChangeBaseType`, `ValMagneticVariationChangeType` (unused; known defect S7). Compat: breaking (for any user of the types; no PIXM property used them). Ref: DEC-0014.
- DOC     PIXM_Measures: every base and measure type defined; `ValFrictionType`, `ValMuType`, `ValPCNType`, `ValPercentType` say "dimensionless" and state their range (known defect S8). TODO(CCB) on the degree ranges of the angle types with `uom` RAD; TODO(VERIFY) on `FLOOR` / `CEILING`, the FL and SM scales, and the runway entry angle reference. Compat: none. Ref: DEC-0014.
- DOC     PIXM_Features: `fixedGradientLossValue` scale is percent (`uom` PERCENT); TODO(CCB) closed and DEC-0010 open item closed. Compat: none. Ref: DEC-0014.
- CHANGE  examples: `uom="PERCENT"` added to the 65 slope and gradient values (`asdaSlope`, `todaSlope`, `ldaSlope`, climb gradients, `fixedGradientLossValue` 0.4 and others) in the 16 Example 1 requests and responses and `zrh_phased_obstacles.xml`. All validate. Compat: none. Ref: DEC-0014.
- FIX     PIXM_AbstractGML_ObjectTypes, PIXM_DataTypes, PIXM_Features: `minOccurs` / `maxOccurs` made explicit on the 47 element declarations that relied on the defaults (known defect S11); multiplicities unchanged. Compat: none.
- DOC     PIXM_AbstractGML_ObjectTypes, PIXM_Features: definitions added to `featureMetadata`, `timeSliceMetadata`, `messageMetadata` and the properties of `ContaminationTimeSliceType` (6), `LandingWeightLimitResultTimeSliceType` (12), `ObstacleAccountabilitySplayTimeSliceType` (4 + the 2 surface extents) and `PerformanceObstacleSetTimeSliceType` (3); source tags added to `AirspeedType` (fix on touch). TODO(CCB) notes on unclear meanings, abbreviated names and directly used XSD or GML types (S10). Compat: none.
- DOC     tools/lint-baseline.json: 144 entries removed (fixed). decisions: DEC-0014 added. Known defects S4, S6, S7, S8, S11 removed (fixed). Compat: none.

### 2026-12-29 — Repair of the update-examples-to-v09 merge; temporary obstructions renumbered DEC-0013
- FIX     PIXM_Features: duplicate declarations of `VerticalStructureType` and `VerticalStructureTimeSlicePropertyType` removed. Merge d8c7137 kept the old, undocumented pair beside the documented pair from the temporary-obstruction change, and the schema did not compile. The documented pair is kept. Compat: none.
- DOC     decisions: `DEC-0006-temporary-obstructions.md` → `DEC-0013-temporary-obstructions.md` (DEC-0006 was also the GRF decision, which keeps it). References updated in PIXM_Features, PIXM_Codelists, PIXM_Messages, `accepted-terms.md` and the restored entries below. Compat: none.
- DOC     restored entries lost in merges of main: the 2026-12-06 temporary obstruction section of this change log and the AIXM 5.1.1 mapping rows for vertical structures (lost in d8c7137), and open questions #15 and #16 (lost in adeb739). Renumbered DEC-0013. Compat: none.
- DOC     tools/lint-baseline.json: 31 entries removed that the merge had restored although they were fixed (`PerformanceRunway`, `PerformanceObstacle` and `VerticalStructure` time-slice occurrences). Compat: none.

### 2026-12-29 — Superseded GML source files removed
- REMOVE  examples (Example 1): `28r-straight-uas-obs.{gml,qmd,xsd}` and `28r-straight-vfr.{gml,qmd,xsd}`, superseded by the re-exported `uas-28r-straight.*` and `vfr-28r-straight.*` (same features; element names that are valid XML). Not referenced by any example. Compat: none. Ref: DEC-0012.

### 2026-12-29 — Example 1 runway 28R PNV request replaced; obstacle amslHeight optional (DEC-0007, DEC-0012)
- CHANGE  PIXM_Features: `ObstacleTimeSliceType/amslHeight` mandatory → optional (0..1) (DEC-0009 rule: the UAS areas of the 28R PNV request have no AMSL height). Compat: none. Ref: DEC-0012.
- ADD     examples: `takeoffRequest-28R-PNV.xml` replaces `takeoffRequest-28R_PNV.xml` (renamed, DEC-0007), rewritten against 0.5 with the same content: 19 obstacle-set entries linking by `xlink:href` to 18 of the 25 obstacles that are separate members of the `gml:FeatureCollection` (the taxiway Z work area used by two entries; seven obstacles unused, as in the old file); the five UAS areas and two VFR flyways are obstacles whose `surfaceExtent` links to a polygon in `uas-28r-straight.gml` / `vfr-28r-straight.gml`. Validates. Compat: none. Ref: DEC-0007, DEC-0012.
- FIX     examples (28R PNV): `TEMP_DELTA` → `TEMPDELTA`; DER → `END_TORA`; numObs 18 → 19 (entries written); `gml:id` `urn:uuid:obs-…` → `obs_…`; entry `type` moved to the obstacle; obstacle `geometry` → `surfaceExtent` / `linearExtent` (2D); splay `FAA_AC120-91` → `FAA_AC120_91`, growth rate 0.06125 → 6.125 percent; time `2025-06-11 23:00:00Z` → `2025-06-11T23:00:00Z`; obstacle `06-034143` copied from the base request; UAS heights 344 / 744 / 994 ft kept (CCB; linked bands differ, TODO(VERIFY)); VFR `amslHeight` = flyway ceiling. Compat: none. Ref: DEC-0012.
- FIX     examples (28R NOT, PNV): `gml:identifier` 06-034143 removed from the taxiway Z work area (it is the localizer's identifier). Compat: none. Ref: DEC-0012.
- REMOVE  examples (28R PNV): `contextUsage`, `runwayIdent` / `runwayName`. Listed in the file header. Compat: none.
- DOC     examples: `takeoffResponse-28R-PNV.xml` header no longer says its request is awaited. Known defects E4, E6, E7, E8, E9 removed (fixed); S14 count note. DEC-0012: decisions 6 and 7. Compat: none.

### 2026-12-29 — Obstacle entries without a source restored (DEC-0012)
- CHANGE  examples (Example 1): obstacle-set entries without a source obstacle, dropped under DEC-0009, restored as the last entry of their set with datum DER → `END_TORA`: `takeoffRequest-28R-base.xml` and `-NOT.xml` (806 ft at 31,768 ft; numObs 17 → 18), `takeoffRequest-28R-TR0.xml` (593 ft at 30,304 ft; numObs 10 → 11), `takeoffRequest-01R-UAS.xml` (2,164 ft at 98,555 ft, lateral 0 ft; numObs 6 → 7). Legacy entry types "Terrain+Trees" / "Terrain + Vegetation" kept as XML comments (no element without a source obstacle). Headers updated. Compat: none. Ref: DEC-0012.

### 2026-12-29 — Obstacle sources inline or by reference, and optional (DEC-0012)
- ADD     PIXM_Features: `ObstaclePropertyType` and `VerticalStructurePropertyType`: an `Obstacle` / `VerticalStructure` given inline or by `xlink:href` (GML 3.2 property pattern). Compat: none. Ref: DEC-0012.
- CHANGE  PIXM_Features: `PerformanceObstacleTimeSliceType/sourceObstacle` type `pixm:ObstacleType` → `pixm:ObstaclePropertyType`, and `sourceAIXMObstacle` type `pixm:VerticalStructureType` → `pixm:VerticalStructurePropertyType`. An embedded obstacle is now wrapped: `<sourceObstacle><Obstacle gml:id=…>…</Obstacle></sourceObstacle>`. Compat: breaking. Ref: DEC-0012.
- CHANGE  PIXM_Features: `PerformanceObstacleTimeSliceType` source choice 1..1 → 0..1 (an entry may have no source). Compat: none. Ref: DEC-0012.
- DOC     PIXM_Features: `PerformanceObstacleTimeSliceType` and its `heightAboveReference`, `longitudinalDistance`, `lateralDistance`, `obstacleDatum`: definitions and explicit `maxOccurs` (fix on touch); TODO(CCB) notes on the reference elevation of `heightAboveReference` and the side of `lateralDistance`. 9 lint baseline entries removed. Compat: none.
- CHANGE  examples: the 95 embedded obstacles in Example 1 (`takeoffRequest-01R-{base,UAS,UEV,verbose}.xml`, `takeoffRequest-28R-{base,NOT,TR0}.xml`) and Example 2 (`zrh_phased_obstacles.xml`) wrapped in `pixm:Obstacle`; content unchanged. All validate. Compat: none. Ref: DEC-0012.
- DOC     decisions: DEC-0012 added. Mapping `aixm-5.1.1.md`: obstacle source rows. `xsd-patterns.md` §6: feature property pattern (later sections renumbered). Known defect E9 note. Compat: none.

### 2026-12-23 — Example 2 replaced; runway outline, END_TODA datum (DEC-0007, DEC-0011)
- ADD     PIXM_Features: `PerformanceRunwayTimeSliceType/surfaceExtent` (`gml:SurfacePropertyType`, 0..1): horizontal outline of the runway. Compat: none. Ref: DEC-0011.
- ADD     PIXM_Codelists: `CodeObstacleDatum` literal `END_TODA` (end of the takeoff distance available). Compat: none. Ref: DEC-0011.
- CHANGE  PIXM_Features: `ObstacleAccountabilitySplayTimeSliceType/maxTypicalHalfWidth` and `splayTypicalGrowthRate` mandatory → optional (0..1) (DEC-0009 rule); both documented. Compat: none. Ref: DEC-0011.
- DOC     PIXM_Features: `PerformanceRunwayType`, `PerformanceRunwayTimeSliceType` and its 18 existing properties: definitions and explicit `maxOccurs` (fix on touch); TODO(CCB) notes on slope sign, runway `elevation` reference point, `fixedCBRValue` (`xs:positiveInteger`) and `aixmRunway` (imported AIXM type). Compat: none.
- DOC     PIXM_Codelists, PIXM_DataTypes: `CodeObstacleDatumBaseType`, its literals and `CodeObstacleDatumType`: definitions (fix on touch). 43 lint baseline entries removed in this step. Compat: none.
- CHANGE  examples: `Example 2 - Phased Construction/zrh_phased_obstacles.xml` rewritten against 0.5 (same content, same name): six `PerformanceRunway` features (one per phase) with time slices, embedded obstacle sets, obstacles and splays, in a `gml:FeatureCollection`. Validates. `existing_icao_splay.geojson` unchanged. Compat: none. Ref: DEC-0007, DEC-0011.
- FIX     examples (Example 2): runway `position` → `surfaceExtent`; obstacle and splay polygons without srsName → OGC CRS84 (longitude first); obstacle `position` → `surfaceExtent`; `ObstacleSet` → `PerformanceObstacleSet`, `SplayDefinition` → `ObstacleAccountabilitySplay` (moved from the obstacle set to the runway); `ICAO_ANNEX6` → `ICAO_ANNEX_6`; DER → `END_TODA`; the phase 2 entry at -27 m from DER → 2,533 m from `BEGIN_TORA`; splay half-widths given `uom="M"`; `amslHeight` rounded to 4 decimal places; `studyNumber` `N/A` omitted; runways valid from 2026-01-01, end unknown (the period of their obstacle sets). Compat: none. Ref: DEC-0011.
- REMOVE  examples (Example 2): `runwayIdent` / `runwayName`, obstacle `contextUsage` / `lifecycleStageStatus`, empty `nilReason` accuracies. Listed in the file header. Compat: none.
- DOC     decisions: DEC-0011 added. Mapping `aixm-5.1.1.md`: runway `surfaceExtent` row. Known defects E1 removed (fixed); E4, E7, E8, E9 narrowed to `takeoffRequest-28R_PNV.xml`; S14 count note. Compat: none.

### 2026-12-18 — Example 1 runway 28R replaced; line obstacles, turn heading change (DEC-0007, DEC-0010)
- ADD     PIXM_Features: `ObstacleTimeSliceType/linearExtent` (`gml:CurvePropertyType`, 0..1): horizontal extent of an obstacle that runs along a line; heights stay in `aglHeight` / `amslHeight`. Compat: none. Ref: DEC-0010.
- ADD     PIXM_Features: `FlightPathTurnDefinitionTimeSliceType/turnEndHeadingChange` (`pixm:ValAngleType`, 0..1): heading change flown in the turn, absolute value; turn direction TODO(CCB). Compat: none. Ref: DEC-0010.
- CHANGE  PIXM_Features: `ObstacleTimeSliceType/aglHeight` and `studyNumber` mandatory → optional (0..1) (DEC-0009 rule). Compat: none. Ref: DEC-0010.
- DOC     PIXM_Features: `FlightPathTurnDefinitionTimeSliceType`, its 16 existing properties: definitions (fix on touch); TODO(CCB) notes on `fixedGradientLossValue` scale, flight path distance reference point, turn-start height reference, turn direction, and `turnStartPoint` / `turnEndPoint` typed `gml:PointType` directly. 16 lint baseline entries removed. Compat: none.
- CHANGE  examples: Example 1 runway 28R rewritten against 0.5 (same content): requests `takeoffRequest-28R_{base,NOT,TR0}.xml` → `takeoffRequest-28R-{base,NOT,TR0}.xml`; responses `takeoffResponse-28R-{base,NOT,PNV,TR0}.xml` replaced in place. All 7 validate. `takeoffRequest-28R_PNV.xml` is held until its UAS and VFR source data are supplied. Compat: none. Ref: DEC-0007, DEC-0010.
- FIX     examples (28R): obstacle `geometry` → `location` (point), `linearExtent` (power line, 3D → 2D) or `surfaceExtent` (taxiway Z work area, 3D → 2D, srsName `ESRI::103893` kept, TODO(VERIFY)); obstacle-entry `type` moved to `Obstacle/type`; turn `gradientLossApplicationType` → `gradientLossApplication`; `TEMP_DELTA` → `TEMPDELTA`; `BRAKE_ENERGY` → `MAX_BRAKE_ENERGY`; `DER` → `END_TORA` (TORA = TODA = 11,870 ft); `splayTypicalGrowthRate` ratio → percent; invalid UUID `0abcd1234-…` → `abcd1234-…` (TR0); profile heights and pressure altitudes rounded to 4 decimal places (schema limit); `oeiASD` / `oeiTOD` / `oeiTOR` given `uom="FT"` from the other distances in the same block; `numObs` recounted (base and NOT 18 → 17, TR0 11 → 10). Compat: none.
- FIX     examples (28R TR0): obstacles `obs-06-034143` copied from the base file; references `obs-xmsn-02` → `obs-xmsn-01` and `obs-06-315000` → `obs-06-314990` (defined nowhere; same obstacles in the file). Compat: none. Ref: DEC-0010.
- REMOVE  examples (28R): content with no schema element or no valid form: `contextUsage`, `runwayIdent` / `runwayName`, `V1SpeedType`, profile-point `gearPosition`, empty `nilReason` limit weights (TR0 response), and the terrain entries without a source obstacle (806 ft at 31,768 ft in base and NOT; 593 ft at 30,304 ft in TR0). Each listed in the file header. Compat: none. Ref: DEC-0009.
- DOC     decisions: DEC-0010 added; DEC-0009 "still open" points to it. Mapping `aixm-5.1.1.md`: `linearExtent` row. Known defects E1, E4, E6–E9 narrowed to `takeoffRequest-28R_PNV.xml` and Example 2; S14 count note. Compat: none.

### 2026-12-18 — Example 1 runway 01R replaced; example-driven schema fixes (DEC-0007, DEC-0009)
- ADD     PIXM_Features: `ObstacleTimeSliceType/surfaceExtent` (`gml:SurfacePropertyType`, 0..1): horizontal outline of an area obstacle. Compat: none. Ref: DEC-0009.
- CHANGE  PIXM_Features: `PerformanceObstacleTimeSliceType` source choice (`sourceObstacle` | `sourceAIXMObstacle`) 0..1 → 1..1; each source documented. Compat: breaking (a performance obstacle without a source is now invalid). Ref: DEC-0009.
- CHANGE  PIXM_Features: 12 properties mandatory → optional (0..1): `finalSegObstacleClearanceChoice`, `screenHeight`, `maxHalfWidthAfterTurn`, `splayTurningGrowthRate`, `airplaneCG`, `actualOutsideAirTemp`, `windGustComponent` (group shared by takeoff and landing), `finalClimbSpeed`, `maxThrustReduction`, and `TakeoffResponseTimeSliceType/calculationTimestamp`, `calculatorId`, `inputId`. Definitions added (fix on touch); TODO(CCB) notes on `airplaneCG` unit, `windGustComponent` sign and `calculationTimestamp` type. Compat: none. Ref: DEC-0009.
- DOC     lint baseline: 18 entries removed (DOC/OCCURS warnings fixed on the properties above). Compat: none.
- REMOVE  examples: `temporal_example.xml` (no current counterpart). Compat: none. Ref: DEC-0007.
- CHANGE  examples: Example 1 runway 01R rewritten against 0.5 (same content): requests `takeoffRequest_01R_{base,UAS,UEV,verbose}.xml` → `takeoffRequest-01R-{base,UAS,UEV,verbose}.xml`; responses `takeoffResponse-01R-{base,UAS,UEV}.xml` replaced in place; `takeoffResponse-01R-UAS_combined.xml` → `takeoffResponse-01R-UAS-combined.xml`. All 8 validate. Compat: none. Ref: DEC-0007.
- FIX     examples (01R): legacy names mapped to schema names (`V1VrChoice`→`V1VRChoice`, `secondSegGradientChoice`→`secSegGradientChoice`, `outputTracefile`→`outputTraceFile`, `geomHeight`/`heightAbvoeReference`→`heightAboveReference`, `speedSettings`→`speedConfiguration`, `flightPathSettings`→`flightPathConfiguration`, `airspeedOutput`→`outputAirspeed`, `isTempinAssumedRange`→`isTempInAssumedRange`). Compat: none.
- FIX     examples (01R): values `TRUE`/`FALSE`→`YES`/`NO`; `FAA_AC120-91`→`FAA_AC120_91`; `DER`→`END_TORA`; `splayTypicalGrowthRate` ratio → percent; invalid UUID `0abcd1234-…`→`abcd1234-…`; timestamp completed to `…T00:00:00Z`; `numObs` recounted (UAS 5→6, UEV 5→8); obstacle positions → `location` (EPSG::4326) or `surfaceExtent` (EPSG::2227, TODO(VERIFY)); `gml:id`s made NCNames and unique. Compat: none. Ref: DEC-0009.
- REMOVE  examples (01R): content with no schema element or no valid form: request `calculatorId`, `contextUsage`, `lifecycleStageStatus`, `runwayIdent`/`runwayName`, `V1SpeedType`, profile-point `gearPosition`, empty `nilReason` values; UAS obstacle entry without a source (2164 ft at 98555 ft); reference to a baseline obstacle set absent from the file. Each listed in the file header. Compat: none. Ref: DEC-0009.
- DOC     decisions: DEC-0009 added; DEC-0007 decision 4 amended (optional instead of `nilReason`). Mapping `aixm-5.1.1.md`: `surfaceExtent` row. Compat: none.
- DOC     known-defects: S16 added (`nilReason` unusable); E2 removed (fixed); E1, E4, E6, E8, E9 narrowed to the 28R files and Example 2; S14 count note. Compat: none.

### 2026-12-18 — Obstacle location (DEC-0008)
- ADD     PIXM_Features: `ObstacleTimeSliceType/location` (`pixm:ElevatedPointType`, 0..1): horizontal position of the obstacle; its elevation, if given, is the ground at the base. Compat: none. Ref: DEC-0008.
- DOC     PIXM_Features: `ObstacleTimeSliceType` and its 7 properties: definitions and explicit `maxOccurs` (fix on touch); 15 lint baseline entries removed. Compat: none.
- ADD     examples: `Example 5 - Standalone Data Blocks/obstacle-SFO-06-034038.xml` (obstacle sent on its own, with location). Compat: none.
- DOC     decisions: DEC-0007 (replace the legacy examples; open question 11 closed) and DEC-0008. Compat: none.

### 2026-12-06 — Temporary obstructions (DEC-0013)
- ADD     PIXM_Codelists, PIXM_DataTypes: `CodeDayBaseType` / `CodeDayType` (MON–SUN, ANY; closed, reduced from AIXM 5.1.1). Compat: none. Ref: DEC-0013.
- ADD     PIXM_DataTypes: `TextNameBaseType` / `TextNameType` (AIXM TextName facets, 1–60 characters) and `TextAeronauticalStudyIdentifierBaseType` / `TextAeronauticalStudyIdentifierType` (1–32 characters). Compat: none. Ref: DEC-0013.
- ADD     PIXM_Features: data blocks `VerticalStructurePart` (designator, type, mobile, frangible, point / line / polygon geometry, highest point, `amslHeight`, `aglHeight`, `groundElevation`, vertical datum, horizontal and vertical accuracy, schedule), `Timesheet` (reduced AIXM Timesheet: day, day until, start and end time in UTC, excluded) and `AeronauticalStudyReference` (issuing authority, study identifier). Compat: none. Ref: DEC-0013.
- ADD     PIXM_Features: `VerticalStructureTimeSlice` properties `part` (`VerticalStructurePart`, 0..*) and `aeronauticalStudy` (`AeronauticalStudyReference`, 0..*). Compat: none. Ref: DEC-0013.
- CHANGE  PIXM_Features: `VerticalStructureTimeSlice/name` `xs:string` → `pixm:TextNameType` (free text approved, max 60 upper-case characters). Compat: breaking (values in lower case or over 60 characters no longer valid). Ref: DEC-0013.
- ADD     PIXM_Messages: notification `TemporaryObstructionNotification` (with time slice: aerodrome designator, `obstruction` 0..* as `VerticalStructure`) and wrapper. Compat: none. Ref: DEC-0013.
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
