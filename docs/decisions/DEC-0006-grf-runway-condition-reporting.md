# DEC-0006: GRF runway condition reporting

- Date: 2026-12-18
- Status: Decided
- Affected elements: `GRFRunwayConditionReport`, `RunwayContamination`,
  `RunwaySectionContamination`, `SurfaceContaminationLayer`, `Ridge`,
  `GRFRunwayConditionNotification`, `RunwayContaminationClearanceRequest`,
  `MinimumRunwayClearance`; codelists `CodeRunwayThird`, `CodeRunwayCondition`,
  `CodeGRFContaminant`, `CodeContaminantCoverage`; new property
  `PerformanceRunway.grfRunwayConditionReport`

## Context
The CCB asked for runway condition reporting in the ICAO Global Reporting Format
(GRF), from the concept mapping "PIXM Concept Mapping - GRF" (candidate PIXM
v1.0). A prototype was built in `docs/proposals/grf/` (open question 14). A1–A6
were settled for the prototype on 2026-11-23 and B6 on 2026-12-06. This record
settles the remaining proposals B1–B5 and B7–B11.

## Decisions
1. **B1, where GRF lives:** one `GRFRunwayConditionReport` block, embedded in
   `PerformanceRunway` by the optional property `grfRunwayConditionReport` and
   also sent on its own as `GRFRunwayConditionNotification`.
2. **B2, structure:** composition, not inheritance: a report header, an optional
   whole-runway part (`RunwayContamination`) and up to three runway-third parts
   (`RunwaySectionContamination`).
3. **B3, contaminants:** reported as layers, adapted from AIXM 5.1.1
   `SurfaceContaminationLayer` (CCB direction, 2026-12-18), replacing the
   prototype's combined descriptors. Each third has 0..* `SurfaceContaminationLayer`
   entries with `layerOrder` (1 = on the runway surface, counting upward),
   `contaminant` and `depth`. `CodeGRFContaminant` is a closed list of single
   contaminants; the five `…_ON_TOP_OF_…` literals are removed. AIXM `extent`
   (geometry) and `annotation` (free text) are not kept.
4. **B3a, depth:** depth is reported on each layer, so each contaminant has its
   own depth. Intentional deviation from AIXM 5.1.1, which has one `depth` on the
   parent contamination.
5. **B4, runway condition code:** closed codelist `CodeRunwayCondition` with
   literals 6 to 0, each defined, not an integer.
6. **B5, friction and braking action:** neither is included in the GRF report.
7. **B7, clearance request:** no response message; any number (0..*) of runway
   entries per request; the minimum runway condition code applies to every third.
8. **B8, GRF alongside SCAP:** the GRF report and the existing SCAP-equivalent
   `contamDefinition` may both be given for the same runway; both optional.
9. **B9, `rcamVersionReference`:** an optional `pixm:TextDesignatorType`. `DOC9981`
   is the default value used in examples.
10. **B10, `conditionReportFormat`:** an optional `pixm:TextDesignatorType` on the
    report header naming the source report format (e.g. `FAA`), so receivers can
    apply format-specific handling. No codelist for now; may be revisited.
11. **B11, coverage:** `proportion` on each third uses the closed codelist
    `CodeContaminantCoverage` (`0_25`, `25_50`, `50_75`, `75_100`), not a
    percentage value.

## Prototype decisions (CCB, 2026-11-23 and 2026-12-06)
- **A1, naming:** `contam` is written `contamination`; `GRF` and `RCAM` stay abbreviated
  as accepted performance terms (glossary).
- **A2, clearance request:** a request from an aircraft operator to an aerodrome to bring a
  runway to a minimum state. It inherits from the PIXM request base: the concept mapping's
  `requestID`, `requesterID`, `timestamp` become the inherited `requestId`, `requesterId`,
  `requestTimestamp`; `airportID` becomes `aerodromeDesignator`.
- **A3, types:** existing PIXM types reused (`ValDepthType`, `ValDistanceType`,
  `CodeRunwaySideType`, `DateTimeType`, `CodeYesNoType`, designator types).
- **A4:** `clearedWidth` appears once, on the whole-runway part.
- **A5:** runway sections are a closed list of thirds (`FIRST`, `SECOND`, `THIRD`)
  numbered from the threshold of the runway direction in use.
- **A6:** `Ridge` adapted as a PIXM block with `side`, `distanceFromCenterline`, `height`.
- **B6 (2026-12-06):** `furtherClearanceTime`, `furtherTotalClearance` and
  `nextObservationTime` kept from AIXM, optional, on the whole-runway part only.
  `furtherClearanceTime` is a full UTC date and time, not the AIXM time of day. AIXM's
  `furtherClearanceLength` / `furtherClearanceWidth` are not added; `clearedLengthBegin`
  is dropped.

## Concept mapping
From "PIXM Concept Mapping - GRF" to the schema:

| Concept mapping | PIXM | Notes |
|---|---|---|
| `BasicContaminationDefinition` | existing `ContaminationDefinition`, unchanged | B8. |
| `GRFContaminationDefinition` (base class) | `GRFRunwayConditionReport` (report header) | Report-level fields (`observationTime`, `conditionReportFormat`, `rcamVersionReference`) appear once; the report also carries `aerodromeDesignator` and `runwayDirectionDesignator`. |
| `RunwaySectionContamination` | `RunwaySectionContamination` (0..3 per report) | `section`, `runwayConditionCode`, `layer` (0..*), `proportion`. |
| `RunwayContamination` | `RunwayContamination` (0..1 per report) | Cleared dimensions, ridges, further clearance. |
| `Ridge` (AIXM) | `Ridge` | `side`, `distanceFromCenterline`, `height` (AIXM `depth`). |
| `SurfaceContaminationLayer` (AIXM) | `SurfaceContaminationLayer` (0..* per third) | `layerOrder`, `contaminant` (AIXM `type`), `depth` (B3a). |
| `frictionCoefficient` | not used | B5. |
| `PerformanceRunway.contamDefinition` | unchanged | |
| `grfOveralContamDefinition` + `grfAreaContamDefinition` | one property `grfRunwayConditionReport` | B1. |
| `RunwayContamClearanceRequest` | `RunwayContaminationClearanceRequest` | A2. |
| `MinimumRunwayClearance` | `MinimumRunwayClearance` | `runwayEndId` → `runwayDirectionDesignator`; `minClearedWidth` → `minimumClearedWidth`. |

## Implementation
Moved from the prototype into the schema on 2026-12-29 (DEC-0014, step 3): codelists in
`PIXM_Codelists` / `PIXM_DataTypes`, report blocks and `PerformanceRunway` property in
`PIXM_Features`, notification and clearance request in `PIXM_Messages`. Examples in
`examples/Example 7 - GRF Runway Condition Reporting/`. The prototype folder was deleted.

## Rationale
Layers keep each contaminant a single literal and align with AIXM, so a stack
such as dry snow on ice needs no combined values. Depth per layer lets a receiver
tell which contaminant a depth belongs to without an external convention
(principle 2). The open designators in B9 and B10 let reports be exchanged now;
a closed list can be introduced once the values are known.

## Still open
- Doc 9981 checks marked `TODO(VERIFY)`: RWYCC meanings, the contaminant list and
  which contaminants have a depth, coverage band edges, and the `layerOrder`
  direction against AIXM 5.1.1 guidance.
- Whether a condition (RWYCC, contaminant, depth) can be reported for the whole
  runway on `RunwayContamination`. The prototype's notification example did this; it
  was removed from the example when the model moved into the schema (DEC-0014).
- GRF situational awareness items (reduced runway length, drifting snow, loose sand,
  chemical treatment, taxiway and apron conditions): in scope?
- Is renaming `ContaminationDefinition` to `BasicContaminationDefinition` intended
  (known defect S3)?
- The old model's `rcrValue` (a runway condition reading) could be confused with GRF's
  RCR (runway condition report).
- Whether AIXM 5.2 already models GRF (its schema was not found at
  `https://aixm.aero/schema/5.2/`).
