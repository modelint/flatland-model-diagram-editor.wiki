A Diagram Notation may specify that a given Connector Type be named along with the default placement information for that name. For diagram generation purposes, we leave it to the user to supply a name with a format appropriate to the Diagram Type and Notation. But we can retain layout information so that the user need not specify precise placement of each name. For example, we can say that a certain name be placed in the center of each connector overlaying it, or at a certain distance above a horizontal connector and to the right of a vertical connector.

The name of a Connector is not associated with any particular end of the Connector. In that case you would use a Stem name instead.

### Identifiers
1. Name

### Attributes

#### Vertical axis buffer

The buffer ensures that there is consistent whitespace between the name and the connector axis. For example, all names for a given Connector Type can be drawn with 7 points of empty space above or below the Connector line segment.

This buffer is the vertical gap above or below a horizontal connector bend. The distance is measured from the edge of the text bounding box closest to the adjacent connector axis.

If the value is zero, the name is drawn centered on top of the Connector with a solid fill around the text so that the connector line is never drawn through the text.

**Type:** Distance

#### Horizontal axis buffer

Same concept as the **Vertical axis buffer** except that this is the horizontal gap, right or left, of a vertical connector bend.

**Type:** Distance

#### Default name
A text value to be used in case the user does not supply a name.

**Type:** Text

#### Optional
Whether or not the name is required or optional. If required and no name is supplied a warning can be raised and the default name applied.

**Type:** Boolean
