A Stem Semantic is a [[Diagram Type]] specific, notation independent meaning that is represented by text, graphic or a combination of the two in at least one [[Diagram Notation]].

 some notation independent meaning that can be attributed to either end (root/vine) of a Stem. When combined with a Diagram Notation, it may or may not be represented by some visual representation such as an arrow or text.

A Stem always has meaning where it attaches to its Node since the connected Node is playing some sort of role (target state, class multiplicity, subclass, etc).

[[images/connector-subsystem/10_stem_semantic.png]]

In a given Diagram Notation, a Stem Semantic may or may not require any Symbols or Labels. The from state semantic, for example, is just an undecorated line in xUML. Subclasses in xUML, Starr and Shlaer-Mellor class diagrams are similarly undecorated.

[[images/connector-subsystem/20_stem_semantic.png]]

In some cases, the Stem end away from the Node face (vine end) will also have significance. Usually this is only the case when the Stem is not connected to any other Stem as it is in a Unary Connector.

[[images/connector-subsystem/30_stem_semantic.png]]

On a state machine diagram, for example, the line that touches a state Node (root end) is terminated with an arrow to indicate a target state. The opposing end of the Stem (vine end) is undecorated unless the state Node is an initial state. In this case there is a decoration on each end of the Stem.

In the case of a deletion transition on a state machine diagram, the root end of the Stem attached to the Node is undecorated while its opposite vine end features a dot filled circle.

### Identifiers
1. Name

### Attributes

#### Name

A name that reflects the meaning (semantic) of the Stem termination such as “target state” (goes to this state) or “Mc mult” (many conditional multiplicity) or “final psuedo-state”. Care is taken to describe meaning and not notation.

**Type:** Stem Semantic Name, based on Name


