For a given Notation, certain Stem Types are named. For each case we can establish the uniform placement of such names relative to the associated Stems.

[[images/connector-subsystem/10_stem_name_specification.png]]

### Identifiers
1. Stem type + Notation + Diagram type

### Attributes

#### End
The end of the Stem where the name is placed.

**Type:** `[ vine | root ]`

#### Vertical axis buffer

The buffer ensures that there is consistent whitespace between the name and the connector axis. For a Stem, this is the distance away from the Stem which should be greater than half the width of any Stem Decoration to avoid overlap.

In the vertical case, this is the vertical distance from a horizontally aligned Stem.

**Type:** Distance

#### Horizontal axis buffer

Same concept as for **Vertical axis buffer**.

In the horizontal case, this is the horizontal distance from a vertically aligned Stem.

**Type:** Distance

#### Vertical end buffer

The buffer ensures that there is consistent whitespace between the name and the root or vine end of the Stem. In the case of a root end, this is the gap between the name bounding box and a Node Face.  In the case of a vine end, it depends on the connector type. For a tertiary connector, the gap is between the name bounding box and a binary connector line segment.

In general the distance should never be zero since there is a risk that the name would be drawn on top of a stem decoration. But if there is no decoration it may make sense to specify zero so that the name is drawn over the top of the stem with a solid background.

A vertical end buffer is associated with a vertical connector line segment where the name will be to the right or left of the line

**Type:** Distance

#### Horizontal end buffer

Same concept as the **Vertical end buffer** except that this is the horizontal gap, right or left, of a vertical connector line segment.

**Type:** Distance

#### Default name
A text value to be used in case the user does not supply a name.

**Type:** Text

#### Optional
Whether or not the name is required or optional. If required and no name is supplied a warning can be raised and the default name applied.

**Type:** Boolean

