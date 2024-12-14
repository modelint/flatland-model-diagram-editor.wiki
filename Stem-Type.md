Defines the characteristics of the portion of a Connector attached to a Node called a ‘Stem’.

In a binary association connector of a class model, for example, there are two `class mult` Stem Types and one `associative mult` Stem Type defined. A transition Connector Type in a state machine diagram defines two Stem Types, `to state` and `from state`.

Characteristics of primary interest are the semantics and notation and any other visual aspects of a Stem.

### Identifiers
1. Name + Diagram type

Stem Type Names are unique to each Diagram Type by policy.

### Attributes

#### Name

Describes the type of Node to which a Stem will be attached such as to state or association class.

**Type:** Stem Type Name, based on Name

#### About
A description of the purpose and usage of this Stem Type

**Type:** Description

#### Extension

Extension determines how the vine end of a connector is determined. For a `class mult` Stem Type, we just draw it the default length which is enough to meet an end of its `binary association` Connector. This is an example of a **fixed** (length) extension.

Another example is a Unary Stem such as an `initial transition` in a `state machine` Diagram Type. Here we can just draw the connector a fixed distance away from the `initial state` node.

The vine end is at a variable distance for a [[Ternary Stem]] since it must be drawn from its root on a node face to meet a `binary assoc` Connector axis. In this case the extension is `hanging`. Picture the stem hanging from the attached Connector.

**Type:** Stem Geometry `:: [ fixed | variable ]`

#### Fixed length

This value is used as the standard length in the case of a fixed length Stem Type and as a minimum length where a hanging Stem Type is concerned.

For a fixed length Stem Type such as `class mult` and `initial transition`, the value always determines the distance between the root and vine ends of a corresponding Stem.  For a variable length Stem Type (hanging) 

A Stem of this type can never be shorter than this length. This keeps a bend or the Diagram edge from getting too close to the Node face. You wouldn’t want to bend at 90 degrees less than a point away from a Node face, for example.

This value also serves to provide a default distance between the Root and Vine Ends, thus readily establishing the coordinate of the Vine End (assuming the Stem’s Vine end isn’t based on some other factor. In the case of a Tertiary Stem in a Binary Connector, for example, the Vine End will extend out to the nearest normal connector line, thus exceeding the Minimum Length  usually.

**Type:** Distance
