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
  runway on `RunwayContamination` (the notification example does this today).
- The other open points in `docs/proposals/grf/README.md` (situational awareness
  items, renaming `ContaminationDefinition`, possible confusion with `rcrValue`).
