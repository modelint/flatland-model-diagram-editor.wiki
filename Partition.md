A Compartment Box is divided horizontally or vertically to yield two Partitioned Boxes.

### Identifiers
1. Partitioned box + Pattern + Side

The Side attribute is included in the identifier to express the constraint that a Compartment Box is partitioned into exactly two Partitioned Boxes. Since the value of Side can be either `up` or `down`, there can only be two unique instances of Partition associated with any Compartment Box.

### Attributes

#### Side
The associated Partitioned Box is on this side of the Partition. If the value is `up` the Parititoned Box is at a higher coordinate (x or y depending on the *[[Compartment Box]].Partition orientation*. And we assume an upper right cartesian quadrant.

For example, the illustration in [[Title Block Pattern]] 
