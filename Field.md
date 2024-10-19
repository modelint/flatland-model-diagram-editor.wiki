A location within a Frame where an item of Metadata is placed.

### Identifiers
1. Metadata + Frame + Sheet + Type

Since the same unit of Metadata could be displayed both in a Boxed and an Open Field, we need the **Type** attribute to distinguish the two cases.

### Attributes

#### Type

The location in Canvas coordinates of the lower left corner where the Meta Data will be rendered.

**Type:** Open Box `:: [ Open | Block ]`

#### Max area
The maximum rectangular dimension to be used for rendering the Metadata.

**Type:** Rect Size