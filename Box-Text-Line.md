Each unit of Metadata is displayed as a single line of text in a Data Box. These lines are ordered vertically if there is more than one Metadata item sharing the same Data Box.

So a Boxed Text Line is the entry of Metadata content in some line number of a Data Box.

### Identifiers
1. Metadata + Box + Title block pattern

A Metadata item can appear at most once in a Data Box

2. Box + Title block pattern + Order

The numbering of text lines is local to each Data Box


### Attributes

#### Order
When there is more than one unit of Metadata present in the same Data Box, the items are stacked vertically. If there is only one Boxed Field in a Data Box, that field has an order value of `1`. If there is more than one item, the bottommost item is `1` with ascending values going vertically.

**Type:** Ordinal
