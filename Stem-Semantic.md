A Stem Semantic is a [[Diagram Type]] specific, notation independent meaning that is represented by text, graphic or a combination of the two in at least one [[Diagram Notation]].

In the example below we have the `target state` Stem Semantic which indicates a transition into some state on a state machine diagram. It is associated with a Stem Position named `to state`. There is another Stem Position named `from state` which has no Stem Semantic because there is no special notation for that meaning.

The key point here is that a Stem Semantic represents only a meaning for which there exists some kind of notation to display it.

We also see an example of the `class face` Stem Position which is used twice on a `binary association` Connector Type. But a different Stem Semantic is applied in each Stem. Also note that there are two Stems in this example, each corresponding to the same Stem Position.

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


