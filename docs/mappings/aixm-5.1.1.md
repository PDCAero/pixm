# Mapping: PIXM 0.9 ↔ AIXM 5.1.1

Procedure: `docs/process/traceability.md` §2. Source element paths verified
against the AIXM 5.1.1 XSD (`https://aixm.aero/schema/5.1.1/`) on 2026-11-21.
PIXM does not import these AIXM types; it adapts them (DEC-0001, DEC-0004, DEC-0005).

## Designators (DEC-0004)
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:CodeAirportHeliportDesignatorType` | `aixm:CodeAirportHeliportDesignatorType` | equivalent | Same facets (3–6 upper-case letters or digits). | DEC-0004 |
| `pixm:…/aerodromeDesignator` | `aixm:AirportHeliportTimeSlice/aixm:designator` | equivalent | Carried as a designator, not a reference to the AIXM feature. | DEC-0004 |
| `pixm:…/runwayDirectionDesignator` | `aixm:RunwayDirectionTimeSlice/aixm:designator` | equivalent | `pixm:TextDesignatorType` has the same facets as `aixm:TextDesignatorType`. | DEC-0004 |

## Obstacle location (DEC-0008, DEC-0009, DEC-0010)
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:ObstacleTimeSlice/surfaceExtent` | `aixm:VerticalStructurePart/aixm:horizontalProjection_surfaceExtent` | partial | GML surface, not an AIXM `ElevatedSurface`; heights in `aglHeight` / `amslHeight`. | DEC-0009 |
| `pixm:ObstacleTimeSlice/linearExtent` | `aixm:VerticalStructurePart/aixm:horizontalProjection_linearExtent` | partial | GML curve (2D), not an AIXM `ElevatedCurve`; heights in `aglHeight` / `amslHeight`. | DEC-0010 |
| `pixm:ObstacleTimeSlice/location` | `aixm:VerticalStructurePart/aixm:horizontalProjection_location` | partial | PIXM obstacles have no parts; location is on the time slice. PIXM `location/elevation` is the ground at the base (top is `amslHeight`); AIXM meaning TODO(VERIFY). | DEC-0008 |

## Performance runway outline (DEC-0011)
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:PerformanceRunwayTimeSlice/surfaceExtent` | `aixm:RunwayElement/aixm:extent` | partial | GML surface, not an AIXM `ElevatedSurface`; one outline for the runway direction, not per runway element. | DEC-0011 |

## Runway reference points (DEC-0005)
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:RunwayReferencePoint` | `aixm:RunwayCentrelinePoint` | partial | Embedded data block, not a feature; no `onRunway`, `associatedDeclaredDistance`, `navaidEquipment` or `annotation`. | DEC-0005 |
| `pixm:RunwayReferencePoint/designator` | `aixm:RunwayCentrelinePointTimeSlice/aixm:designator` | equivalent | | DEC-0005 |
| `pixm:RunwayReferencePoint/role` | `aixm:RunwayCentrelinePointTimeSlice/aixm:role` | broader | See codelist row. | DEC-0005 |
| `pixm:CodeRunwayPointRoleType` | `aixm:CodeRunwayPointRoleType` | broader | All 13 AIXM literals plus `END_ROLLOUT`; closed (no `OTHER`). | DEC-0005 |
| `pixm:RunwayReferencePoint/location` | `aixm:RunwayCentrelinePointTimeSlice/aixm:location` | partial | See `ElevatedPoint`. | DEC-0005 |
| `pixm:ElevatedPoint` | `aixm:ElevatedPoint` | partial | Data block with a `gml:Point` property instead of a `gml:PointType` subtype; no `geoidUndulation` or `verticalAccuracy`. | DEC-0005 |
| `pixm:ElevatedPoint/elevation` | `aixm:ElevatedPoint/aixm:elevation` | equivalent | | DEC-0005 |
| `pixm:ElevatedPoint/verticalDatum` | `aixm:ElevatedPoint/aixm:verticalDatum` | equivalent | | DEC-0005 |
| `pixm:CodeVerticalDatumType` | `aixm:CodeVerticalDatumType` | equivalent | Same literals and `OTHER` pattern (CCB exception). | DEC-0005 |

## Declared distances (DEC-0005)
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:DeclaredDistances` | `aixm:RunwayDeclaredDistance` | partial | AIXM: one object per distance with `type` (`aixm:CodeDeclaredDistanceType`) and `declaredValue/distance`; PIXM: one block with four named distances, no accuracy. | DEC-0005 |
| `pixm:DeclaredDistances/takeoffRunAvailable` | `aixm:RunwayDeclaredDistance` with `type` = `TORA` | equivalent | | DEC-0005 |
| `pixm:DeclaredDistances/takeoffDistanceAvailable` | `aixm:RunwayDeclaredDistance` with `type` = `TODA` | equivalent | | DEC-0005 |
| `pixm:DeclaredDistances/accelerateStopDistanceAvailable` | `aixm:RunwayDeclaredDistance` with `type` = `ASDA` | equivalent | | DEC-0005 |
| `pixm:DeclaredDistances/landingDistanceAvailable` | `aixm:RunwayDeclaredDistance` with `type` = `LDA` | equivalent | | DEC-0005 |

## Bearing strength (DEC-0005)
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:BearingStrength` | `aixm:SurfaceCharacteristics` (PCN properties) | partial | PCN properties only; no composition, preparation, condition, LCN or SIWL. | DEC-0005 |
| `pixm:BearingStrength/pavementClassificationNumber` | `aixm:SurfaceCharacteristics/aixm:classPCN` | equivalent | | DEC-0005 |
| `pixm:BearingStrength/pavementType` | `aixm:SurfaceCharacteristics/aixm:pavementTypePCN` | equivalent | Reuses `pixm:CodePavementBehaviourType` (RIGID, FLEXIBLE = `aixm:CodePCNPavementType`). | DEC-0005 |
| `pixm:BearingStrength/subgradeCategory` | `aixm:SurfaceCharacteristics/aixm:pavementSubgradePCN` | equivalent | Reuses `pixm:CodePavementSubgradeType` (A–D = `aixm:CodePCNSubgradeType`). | DEC-0005 |
| `pixm:BearingStrength/maximumTirePressure` | `aixm:SurfaceCharacteristics/aixm:maxTyrePressurePCN` | equivalent | `pixm:CodeTirePressureCategoryType` = `aixm:CodePCNTyrePressureType` (W, X, Y, Z), closed. | DEC-0005 |
| `pixm:BearingStrength/evaluationMethod` | `aixm:SurfaceCharacteristics/aixm:evaluationMethodPCN` | equivalent | `pixm:CodePavementEvaluationMethodType` = `aixm:CodePCNMethodType` (TECH, ACFT), closed. | DEC-0005 |

## Obstacle source (DEC-0012)
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:VerticalStructurePropertyType` | `aixm:VerticalStructurePropertyType` | partial | AIXM gives the vertical structure by reference only; PIXM allows inline or by reference (GML 3.2 property pattern). | DEC-0012 |
| `pixm:ObstaclePropertyType` | `aixm:VerticalStructurePropertyType` | partial | Targets a PIXM `Obstacle`, not an AIXM vertical structure; inline or by reference. | DEC-0012 |

## Vertical structures and temporary obstructions (DEC-0013)
AIXM paths verified against the cached AIXM 5.1.1 XSD on 2026-12-06. The same
AIXM structure is used to encode obstacles in digital NOTAM; that use of it is
TODO(VERIFY) against the digital NOTAM event specification.

| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:VerticalStructure` | `aixm:VerticalStructure` | partial | No `marker`; parts embedded as data blocks; adds `aeronauticalStudy`. | DEC-0013 |
| `pixm:VerticalStructureTimeSlice/name` | `aixm:VerticalStructureTimeSlice/aixm:name` | equivalent | `pixm:TextNameType` has the facets of `aixm:TextNameType`. | DEC-0013 |
| `…/type`, `lighted`, `markingICAOStandard`, `group`, `length`, `width`, `radius`, `lightingICAOStandard`, `synchronisedLighting` | `aixm:VerticalStructureTimeSlice/aixm:` (same names) | equivalent | | DEC-0013 |
| `pixm:VerticalStructureTimeSlice/part` | `aixm:VerticalStructureTimeSlice/aixm:part` | equivalent | | DEC-0013 |
| `pixm:VerticalStructurePart` | `aixm:VerticalStructurePart` | partial | No `constructionStatus`, `markingPattern`, `markingFirstColour`, `markingSecondColour`, `visibleMaterial`, `lighting`, `annotation`. Elevation, datum and accuracy are on the part, not on the geometry. | DEC-0013 |
| `pixm:VerticalStructurePart/designator`, `type`, `mobile`, `frangible` | `aixm:VerticalStructurePart/aixm:` (same names) | equivalent | | DEC-0013 |
| `pixm:VerticalStructurePart/location` | `aixm:VerticalStructurePart/aixm:horizontalProjection_location` | partial | GML point; AIXM `ElevatedPoint` elevation, datum and accuracies map to the part properties below. | DEC-0013 |
| `pixm:VerticalStructurePart/linearExtent` | `aixm:VerticalStructurePart/aixm:horizontalProjection_linearExtent` | partial | GML curve; as above (`aixm:ElevatedCurve`). | DEC-0013 |
| `pixm:VerticalStructurePart/surfaceExtent` | `aixm:VerticalStructurePart/aixm:horizontalProjection_surfaceExtent` | partial | GML surface; as above (`aixm:ElevatedSurface`). | DEC-0013 |
| `pixm:VerticalStructurePart/aglHeight` | `aixm:VerticalStructurePart/aixm:verticalExtent` | equivalent | Meaning of `verticalExtent` as height above ground: TODO(VERIFY). | DEC-0013 |
| `pixm:VerticalStructurePart/amslHeight` | `aixm:Elevated…/aixm:elevation` (of the part's geometry) | equivalent | | DEC-0013 |
| `pixm:VerticalStructurePart/verticalDatum` | `aixm:Elevated…/aixm:verticalDatum` | equivalent | | DEC-0013 |
| `pixm:VerticalStructurePart/horizontalAccuracy` | `aixm:Elevated…/aixm:horizontalAccuracy` | equivalent | | DEC-0013 |
| `pixm:VerticalStructurePart/verticalAccuracy` | `aixm:VerticalStructurePart/aixm:verticalExtentAccuracy`, `aixm:Elevated…/aixm:verticalAccuracy` | broader | One PIXM accuracy for all heights and elevations of the part. | DEC-0013 |
| `pixm:VerticalStructurePart/schedule` | `aixm:VerticalStructurePart/aixm:timeInterval` | partial | See `Timesheet`. | DEC-0013 |
| `pixm:Timesheet` | `aixm:Timesheet` | narrower | `day`, `dayTil`, `startTime`, `endTime`, `excluded` only; `timeReference` fixed to UTC; no dates, events or daylight saving. | DEC-0013 |
| `pixm:CodeDayType` | `aixm:CodeDayType` | narrower | MON–SUN and ANY only; closed. | DEC-0013 |

## GRF runway condition reporting (DEC-0006)
Verified against the cached AIXM 5.1.1 XSD on 2026-12-29. In AIXM, `RunwayContamination` and
`RunwaySectionContamination` are features that share `SurfaceContaminationPropertyGroup`;
in PIXM they are data blocks inside one `GRFRunwayConditionReport`.
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:GRFRunwayConditionReport` | `aixm:RunwayContamination` + `aixm:RunwaySectionContamination` | partial | One block for one runway direction: header, whole-runway part, up to three thirds. | DEC-0006 |
| `pixm:GRFRunwayConditionReport/observationTime` | `aixm:RunwayContaminationTimeSlice/aixm:observationTime` | equivalent | Once per report, not per part. | DEC-0006 |
| `pixm:RunwayContamination` | `aixm:RunwayContamination` | partial | No `furtherClearanceLength`, `furtherClearanceWidth`, `clearedLengthBegin`, `obscuredLightsSide`, `taxiwayAvailable`, `apronAvailable`; no surface condition (RWYCC, layers) for the whole runway (open question 14). | DEC-0006 |
| `pixm:RunwayContamination/clearedLength`, `clearedWidth` | `aixm:RunwayContaminationTimeSlice/aixm:clearedLength`, `aixm:clearedWidth` | equivalent | | DEC-0006 |
| `pixm:RunwayContamination/clearedSide` | `aixm:RunwayContaminationTimeSlice/aixm:clearedSide` | narrower | `pixm:CodeRunwaySideType` (LEFT, RIGHT); `aixm:CodeSideType` also has BOTH. | DEC-0006 |
| `pixm:RunwayContamination/criticalRidge` | `aixm:RunwayContaminationTimeSlice/aixm:criticalRidge` | equivalent | | DEC-0006 |
| `pixm:RunwayContamination/furtherClearanceTime` | `aixm:RunwayContaminationTimeSlice/aixm:furtherClearanceTime` | partial | Full UTC date and time; AIXM `aixm:TimeType` is a time of day. | DEC-0006 (B6) |
| `pixm:RunwayContamination/furtherTotalClearance`, `nextObservationTime` | `aixm:RunwayContaminationTimeSlice/aixm:furtherTotalClearance`, `aixm:nextObservationTime` | equivalent | Whole runway only. | DEC-0006 (B6) |
| `pixm:RunwaySectionContamination` | `aixm:RunwaySectionContamination` | narrower | Thirds only; no friction (B5) or obscured lights. | DEC-0006 |
| `pixm:RunwaySectionContamination/section` | `aixm:RunwaySectionContaminationTimeSlice/aixm:section` | narrower | `FIRST`, `SECOND`, `THIRD` correspond to AIXM `1_THIRD`, `2_THIRD`, `3_THIRD`; other AIXM sections not used. | DEC-0006 |
| `pixm:RunwaySectionContamination/layer` | `aixm:RunwaySectionContaminationTimeSlice/aixm:layer` | equivalent | | DEC-0006 (B3) |
| `pixm:RunwaySectionContamination/proportion` | `aixm:RunwaySectionContaminationTimeSlice/aixm:proportion` | partial | Coverage band (`pixm:CodeContaminantCoverageType`), not `aixm:ValPercentType`. | DEC-0006 (B11) |
| `pixm:SurfaceContaminationLayer` | `aixm:SurfaceContaminationLayer` | partial | No `extent` or `annotation`; adds `depth`. | DEC-0006 (B3) |
| `pixm:SurfaceContaminationLayer/layerOrder` | `aixm:SurfaceContaminationLayer/aixm:layerOrder` | equivalent | Numbering direction TODO(VERIFY) against AIXM guidance. | DEC-0006 |
| `pixm:SurfaceContaminationLayer/contaminant` | `aixm:SurfaceContaminationLayer/aixm:type` | partial | GRF list `pixm:CodeGRFContaminantType`, not `aixm:CodeContaminationType`; literal correspondence TODO(VERIFY). | DEC-0006 (B3) |
| `pixm:SurfaceContaminationLayer/depth` | `aixm:RunwaySectionContaminationTimeSlice/aixm:depth` | partial | Per layer in PIXM, per contamination in AIXM (intentional deviation). | DEC-0006 (B3a) |
| `pixm:Ridge` | `aixm:Ridge` | partial | No `annotation`. | DEC-0006 |
| `pixm:Ridge/side` | `aixm:Ridge/aixm:side` | narrower | See `clearedSide`. | DEC-0006 |
| `pixm:Ridge/distanceFromCenterline` | `aixm:Ridge/aixm:distance` | equivalent | Renamed to state the reference. | DEC-0006 |
| `pixm:Ridge/height` | `aixm:Ridge/aixm:depth` | equivalent | Renamed: a ridge's vertical size is a height. | DEC-0006 |

## No AIXM equivalent
| PIXM element | Source element path | Relationship | Notes | Decision |
|---|---|---|---|---|
| `pixm:DepartureIntersection` | — | none | Nearest AIXM concepts: `aixm:RunwayCentrelinePoint` with role `START_RUN`, `aixm:TaxiHoldingPosition`. | DEC-0005 |
| `pixm:LandingExit` | — | none | Nearest AIXM concept: `aixm:RunwayCentrelinePoint`; no exit role in AIXM 5.1.1. | DEC-0005 |
| `pixm:AbstractRunwayAccessPointStatus` (`closed`, `active`, `restriction`) | — | none | Availability in AIXM is modeled with `aixm:ManoeuvringAreaAvailability` and time slices; correspondence TODO(VERIFY). | DEC-0005 |
| `pixm:UsageLimitation`, `pixm:CodeRunwaySideType` | — | none | | DEC-0005 |
| `pixm:VerticalStructurePart/groundElevation`, `highestPoint` | — | none | | DEC-0013 |
| `pixm:AeronauticalStudyReference`, `pixm:VerticalStructureTimeSlice/aeronauticalStudy` | — | none | | DEC-0013 |
| `pixm:TemporaryObstructionNotification` | — | none | Nearest AIXM concept: a digital NOTAM event creating a `VerticalStructure`. | DEC-0013 |
| `pixm:GRFRunwayConditionNotification`, `pixm:RunwayContaminationClearanceRequest`, `pixm:MinimumRunwayClearance` | — | none | | DEC-0006 |
| `pixm:RunwaySectionContamination/runwayConditionCode`, `pixm:CodeRunwayConditionType` | — | none | RWYCC is not in AIXM 5.1.1; AIXM 5.2 not checked (TODO(VERIFY)). | DEC-0006 (B4) |
| `pixm:GRFRunwayConditionReport/conditionReportFormat`, `rcamVersionReference` | — | none | | DEC-0006 (B9, B10) |
