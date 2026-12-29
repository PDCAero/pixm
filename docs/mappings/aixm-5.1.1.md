# Mapping: PIXM 0.5 ↔ AIXM 5.1.1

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
