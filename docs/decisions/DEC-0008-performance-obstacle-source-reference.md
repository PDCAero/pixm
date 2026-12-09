# DEC-0008: Referencing the source of a performance obstacle

- Date: 2026-12-08
- Status: Decided
- Affected elements: new `VerticalStructurePropertyType`; `PerformanceObstacleTimeSlice`
  property `sourceAIXMObstacle` replaced by `sourceVerticalStructure`; Example 2

## Context
A runway-relative `PerformanceObstacle` must be able to point to the vertical
structure it is derived from when that structure is defined elsewhere, for example
an obstruction of a construction phase (DEC-0007) or of a temporary obstruction
notification (DEC-0006). The earlier `sourceObstacle` was used for this in the old
Example 2 by an `xlink:href` on an embedded time slice, which the schema did not
allow. `sourceAIXMObstacle` was typed as `VerticalStructureType` itself, so the
structure could only be copied in. PIXM had no property type that can hold a
reference (open.md #12).

## Decisions
1. **Embed or reference.** A new `VerticalStructurePropertyType` follows the GML
   association pattern: it either contains one `VerticalStructure`, or is empty and
   carries `xlink:href` ('#' + `gml:id` in the same document, or 'urn:uuid:' + the
   `gml:identifier` of a vertical structure given elsewhere). Exactly one of the two
   is used; a Schematron rule may enforce this later.
2. **Existing properties.** `sourceAIXMObstacle` (embedded `VerticalStructureType`) is
   replaced by `sourceVerticalStructure` (`VerticalStructurePropertyType`). No example
   used it. `sourceObstacle` (embedded `Obstacle`) is unchanged.
3. **Example 2.** Each runway-relative obstacle now references the obstruction of its
   phase. This amends DEC-0007 item 7 and replaces the link named in DEC-0006 item 13.

## Rationale
The GML association pattern keeps embedding possible (an element that stands alone)
while allowing a reference, and is the pattern AIXM and GML use for associations. It
is the first PIXM property type of this kind and a precedent for open.md #12.
