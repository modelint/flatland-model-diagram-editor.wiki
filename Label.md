In the UML notation, short text notation is often displayed next to [[Stem]]s. On a class diagram, for example, the text `1..*` signifies `one to many, unconditional`, corresponding to the `M mult` [[Stem Signification]].


The application of a Label to a Decorated Stem is an Annotation. Whereas a Decoration is drawn on a Stem on one end or the other (root or vine), a Label is offset from the Stem so that it doesn’t overlap the Stem line and is positioned relative to the Node face where the Stem is attached.

### Identifiers
1. Stem type + Semantic + Diagram type + Notation

### Attributes

#### Default stem side
By default the Rendered Label will appear on this side of the Stem axis in its vicinity. The user can override this default by specifying a Label flip. If the stem is drawn vertically near the Label, it will appear to the right or left and if the stem is drawn horizontally the label will be above or below the stem. If a `+` value is specified, it means to the right or above since the x or y axis increases in that direction.

**Type:** Plus Minus `:: [ + | - ]`

#### Vertical stem offset
If the Stem is drawn horizontally, this is the vertical space between the Label content rectangle and the Stem.

**Type:** Distance

#### Horizontal stem offset
If the Stem is drawn vertically, this is the horizontal space between the Label content rectangle and the Stem.

**Type:** Distance

#### Node face offset
The minimum (and default) distance between the Label content rectangle face parallel and closest to the Node face at the root end of the Stem.

**Type:** Distance
