When you look at a Connector such as one defined as a `binary assocation` Connector Type, you see a number of places where icons and text may appear. Each such area is defined as a Stem Position.

[[images/connector-subsystem/10_stem_position.png]]

Here, for example, are some Stem Positions on an example associative relationship on a class diagram:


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

#### Variable length

For a `class mult` Stem Type, we just draw it the default length which is enough to meet an end of its `binary association` Connector. This is an example of a fixed (non-variable) length Stem Type.

Another fixed length example is a Unary Stem such as an `initial transition` in a `state machine` Diagram Type. Here we can just draw the connector a fixed distance away from the `initial state` node.

A [[Ternary Stem]] like `associative mult`, on the other hand, is drawn from its root on a node face to meet a `binary assoc` Connector axis. So the length to the axis must be computed, but it must exceed the specified *Minimum length* described below.

**Type:** Boolean

#### Minimum length

This value is used as the actual length with a fixed length Stem Type and as a minimum length where a hanging Stem Type is concerned.

For a fixed length Stem Type such as `class mult` and `initial transition`, the value always determines the distance between the root and vine ends of a corresponding Stem.

With a variable length stem like `associative mult`, this value prevents the stem from being too short. So an error is produced if there isn't enough distance between the root and the axis contact point. This distance should accommodate any drawn icons or adjacent labels as well as an asthetic, albeit possibly short stem.

**Type:** Distance
