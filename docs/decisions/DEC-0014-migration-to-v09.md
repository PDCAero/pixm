# DEC-0014: Migration to PIXM 0.9, and its step 1 decisions

- Date: 2026-12-29
- Status: Decided
- Affected elements: all of `PIXM_Measures` (`uom` required; definitions; magnetic variation
  types removed); `UomSlopeType` (new); `PerformanceProfile` (substitution group);
  `FlightPathTurnDefinitionTimeSliceType/fixedGradientLossValue` (scale); occurrences in
  `PIXM_AbstractGML_ObjectTypes`, `PIXM_DataTypes` and `PIXM_Features`; slope and gradient
  values in the Example 1 and Example 2 instances. Later steps: every value property (S16),
  the GRF prototype, the namespace.

## Context
- The examples were rewritten against 0.5 (DEC-0007, merged 2026-12-29). The next release
  is 0.9, which collects the remaining global schema edits before 1.0.
- Known defects S4, S6, S7, S8 and S11 need no further CCB decision (DEC-0001 #16 and
  earlier answers). S16 does: no value property can be nil, so `nilReason` cannot mark a
  missing value (DEC-0009).
- The GRF runway condition model (DEC-0006) is a prototype in `docs/proposals/grf/`.

## Options considered
- **Branch:** carry the migration on the example branch, or on a branch of its own.
- **S16 scope:** make only the properties that need it nillable, or all value properties.

## Decisions
1. **Branch and order.** The migration is done on its own branch, `migrate-to-v09`, one
   commit per step:
   1. Known defects that need no CCB decision: S4, S6, S7, S8, S11.
   2. S16, the nil fix.
   3. Move the GRF prototype (`docs/proposals/grf/`) into the schema.
   4. Rename the namespace and the schema folder from 0.5 to 0.9, last.
   All four steps were completed on 2026-12-29.
2. **S16 scope: all value properties.** Every property typed with a `Code…`, `Val…` or
   `Text…` type (not features, time slices or other complex blocks) gets
   `nillable="true"`, as in AIXM 5.1.1. A missing value is written
   `<pixm:x xsi:nil="true" nilReason="unknown"/>`. For a measure see decision 8.
3. **Slopes (S7).** A new closed unit list `UomSlopeType` with one literal, `PERCENT`.
   `ValSlopeType` requires `uom` of that type.
4. **Runway entry angle (S7).** `ValRunwayEntryAngleType` requires `uom` of
   `UomAngleType`.
5. **Magnetic variation (S7).** `ValMagneticVariationType`,
   `ValMagneticVariationChangeType` and their base types are removed rather than given a
   unit: no property uses them.
6. **`fixedGradientLossValue`.** Its scale is percent: the 0.4 in the 28R TR0 request is
   0.4 PERCENT. This closes the open item on its scale in DEC-0010.
7. **`PerformanceProfile` (S4).** The element substitutes for `pixm:AbstractPIXMFeature`,
   like every other feature.

8. **A nil measure keeps its unit.** `uom` stays required (decision 3, DEC-0001 #16), so
   a missing measure is written with a unit:
   `<pixm:firstSegLimitWeight xsi:nil="true" nilReason="unknown" uom="LB"/>`. XSD 1.0
   checks attributes on a nil element, and an optional `uom` enforced by a Schematron rule
   was rejected: it would relax the units rule in the core schema, and no Schematron
   tooling exists yet. (Decided 2026-12-29, step 2.)

9. **GRF move (step 3).** The prototype moves into the schema unchanged in content,
   with value properties nillable (decision 2). The whole-runway condition code,
   contaminant and depth in the prototype's notification example are dropped from the
   example, not added to the schema: the question stays open (open question 14). The
   prototype folder is deleted; its concept mapping and prototype decisions move to
   DEC-0006 and its AIXM correspondences to `docs/mappings/aixm-5.1.1.md`.
   (Decided 2026-12-29.)

## Rationale
- A branch of its own keeps each step reviewable and the global edits apart from the
  example work.
- Global edits before the namespace rename mean examples move to 0.9 only once.
- All value properties nillable is the AIXM 5.1.1 pattern, regular for UML generation, and
  lets any optional value be reported as missing with a reason instead of being left out.
- Removing unused types is simpler than giving them units no data has tested.

## Still open
- The ranges of `ValAngleType` (-180 to 180), `ValBearingType` (0 to 360) and
  `ValRunwayEntryAngleType` (0 to 180) assume degrees and do not suit `uom` RAD
  (TODO(CCB) in `PIXM_Measures`).
- Whether `ValFrictionType` and `ValMuType` duplicate each other (known defect S9).
- Meanings flagged while making occurrences explicit (TODO(CCB) in `PIXM_Features`):
  `glidepathMinLandingWeight`, `regulatoryLandingWeightLimit`, `rcrValue` scale,
  `referencePointName` vs `CodeObstacleDatum`, abbreviated landing-limit names, and
  `surfaceExtent_3D` / `surfaceExtent_2D` naming.
