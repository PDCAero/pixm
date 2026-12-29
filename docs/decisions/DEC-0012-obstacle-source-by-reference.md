# DEC-0012: Obstacle sources inline or by reference, and optional

- Date: 2026-12-29
- Status: Decided
- Affected elements: `ObstaclePropertyType`, `VerticalStructurePropertyType` (new);
  `PerformanceObstacleTimeSliceType/sourceObstacle` and `sourceAIXMObstacle` (type changed;
  choice made optional); the 95 embedded obstacles in Example 1 (01R and 28R requests) and
  Example 2

## Context
Converting `takeoffRequest-28R_PNV.xml` (DEC-0007, DEC-0010) showed:
- Its obstacle-set entries point at obstacles by link: some in the same file, and the UAS
  areas and VFR flyways in two GML files exported from QGIS
  (`28r-straight-uas-obs.gml`, `28r-straight-vfr.gml`, committed in c66f68a).
- `sourceObstacle` was typed directly as `pixm:ObstacleType`, so the element *is* the
  obstacle and cannot be a link. Every obstacle had to be written in full inside the set.
- The CCB needs to link to external files, or at least to a full obstacle definition
  elsewhere in the file, without cluttering the obstacle set.
- An obstacle-set entry does not need a source. DEC-0009 decision 2 had made exactly one
  source mandatory, and three legacy entries without a source were dropped for that reason.

Checked against the cached schemas:
- GML 3.2.1 `gml:FeaturePropertyType` and `gml:SurfacePropertyType`: optional content plus
  `gml:AssociationAttributeGroup` (xlink). The value is given inline or by an xlink
  reference, which may point into the same document or another one; "either the reference
  or the contained element shall be given, but neither both nor none".
- AIXM 5.1.1 `aixm:VerticalStructurePropertyType`: `gml:OwnershipAttributeGroup` and
  `gml:AssociationAttributeGroup` only, i.e. by reference only.

## Options considered
- **A.** New property types following the GML pattern (inline or by reference); the two
  source properties use them. Breaking: embedded obstacles gain a wrapper element.
- **B.** Keep the inline elements and add a reference-only third choice. Not breaking, but
  two elements for one meaning.
- **C.** Reference only, as in AIXM 5.1.1. Obstacle sets would no longer stand alone.

## Decisions
1. **Option A.** `pixm:ObstaclePropertyType` and `pixm:VerticalStructurePropertyType`
   contain one `pixm:Obstacle` / `pixm:VerticalStructure` or carry an `xlink:href`, with
   the GML ownership and association attributes. `sourceObstacle` and `sourceAIXMObstacle`
   use them. Inline form:
   `<pixm:sourceObstacle><pixm:Obstacle gml:id="...">...</pixm:Obstacle></pixm:sourceObstacle>`;
   reference form: `<pixm:sourceObstacle xlink:href="#..."/>`.
2. **Source optional:** the source choice is 0..1 (at most one source per entry; was exactly
   one, DEC-0009 decision 2). Entries without a source stay without; no source is added to
   an entry that has none.
3. **External data:** a link from `sourceObstacle` targets a PIXM `Obstacle`. Data held in a
   non-PIXM file, such as the QGIS exports, is linked through the obstacle's geometry: a
   small PIXM obstacle (type, height, identifier, time) whose `surfaceExtent` carries an
   `xlink:href` to the polygon in the external file. `gml:SurfacePropertyType` already
   allows this; no schema change.
4. **Existing examples:** the 95 embedded obstacles in the eight converted Example 1 and
   Example 2 files are wrapped in `<pixm:Obstacle>`. Content is unchanged.
5. **28R PNV data:** the UAS heights 344, 744 and 994 ft are right as given, although the
   linked areas' height bands are 250-300, 300-350 and 350-400 ft (TODO(VERIFY) in the
   example header). The CCB re-exports the two GML files with layer names that do not
   start with a digit: as exported, element names such as `ogr:28r_straight_uas_obs` are
   not well-formed XML and `gml:id` values such as `28r_straight_uas_obs.6` are not NCNames.

6. **UAS areas without an AMSL height:** `ObstacleTimeSliceType/amslHeight` is made optional
   (DEC-0009 rule), as the old data gives no AMSL height for the UAS areas and the linked
   GML bands do not match the confirmed heights. The VFR flyways take their ceiling
   (`ceiling_ft`) as `amslHeight`. Could return to mandatory with a nil value after the
   0.9 nil fix (known defect S16). (Decided 2026-12-29, converting the PNV request.)
7. **Duplicate identifier:** the taxiway Z work area carried the localizer's identifier
   06-034143 in the old data. It is removed from that obstacle in the 28R NOT and PNV
   requests. (Decided 2026-12-29.)

## Rationale
- One property type serves both uses, follows GML, and keeps the XSD regular for UML
  generation.
- Full obstacle definitions can live once in the document (or in another one) and the
  obstacle set stays a compact list of distances and heights.
- Linking geometry, not the obstacle, keeps the meaning of `sourceObstacle` fixed: its
  target is always a PIXM obstacle.

## Findings
- `urn:ogc:def:crs:ESRI::103893` (DEC-0010): the PROJ database names ESRI:103893
  "California_SRS_Epoch_2017.50_(NAD83)_StatePlane_CA_III_US_Feet", the same Lambert
  projection as EPSG:2227 (NAD83 / California zone 3, US feet) on a newer NAD83
  realization. Whether `urn:ogc:def:crs:ESRI::...` is a registered URN form is still
  TODO(VERIFY).

## Still open
- "Inline or reference, never both, never neither" cannot be expressed in XSD. It needs a
  Schematron rule; `rules/` has no rules or tooling yet. TODO(CCB).
- Reference elevation of `heightAboveReference`, and the side of `lateralDistance`
  (TODO(CCB) notes in the schema).
- The three legacy entries dropped for lacking a source (DEC-0009 decision 2): restored
  without a source on 2026-12-29 at the CCB's request (28R base and NOT terrain, 806 ft at
  31,768 ft; 28R TR0 terrain, 593 ft at 30,304 ft; 01R UAS, 2,164 ft at 98,555 ft). The
  legacy entry type (e.g. "Terrain+Trees") has no element without a source obstacle and is
  kept as a comment. TODO(CCB): whether terrain needs its own source type (DEC-0010).
- `takeoffRequest-28R_PNV.xml`: converted on 2026-12-29 as `takeoffRequest-28R-PNV.xml`,
  after the CCB re-exported the GML files as `uas-28r-straight.gml` / `vfr-28r-straight.gml`.
  Their feature `gml:id`s (`28r_straight_uas_obs.N`) still start with a digit; the polygon
  ids, which the request links to, are valid.
