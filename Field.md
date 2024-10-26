A location within a Frame where an item of Metadata is placed.

### Identifiers
1. Metadata + Frame + Sheet + Orientation + Placement

We need the additional Placement attribute here to distinguish possibly multiple placements of the same Metadata within a Frame. For example, `Title` might be rendered in both the top left corner and also somewhere inside a title block.

### Attributes

#### Placement
The location of the lower left corner of the [[Metadata]] when rendered on a [[Canvas]].

#### Max area
The maximum rectangular dimension to be used for rendering the Metadata.

**Type:** Rect Size