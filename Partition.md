A Compartment Box is divided horizontally or vertically to yield two Partitioned Boxes.

### Identifiers
1. Partitioned box + Pattern + Side

The Side attribute is included in the identifier to express the constraint that a Compartment Box is partitioned into exactly two Partitioned Boxes. Since the value of Side can be either `up` or `down`, there can only be two unique instances of Partition associated with any Compartment Box.

### Attributes

#### Side
The associated Partitioned Box is on this side of the Partition. If the value is `up` the Parititoned Box is at a higher coordinate (x or y depending on the **[[Compartment Box]].Partition orientation**. And we assume an upper right cartesian quadrant.

For example, the illustration in [[Title Block Pattern]] shows a horizontal partition of Box `1` into Section Boxes `2` and `3`.
Box `2` is above Box `3` so it is on the `up` side since it's lower left corner would have a greater y value.

If the partition is vertical, as is the case with the split on Box `2` into Boxes `5` and `4`, the `up` side is on the right since Box `4`'s lower left x coordinate would have a greater value.

*I realize that up/down seems a bit odd, but it is difficult to choose a name that works the same for horizontal and vertical orientations. Greater/lesser is even more awkward.*
