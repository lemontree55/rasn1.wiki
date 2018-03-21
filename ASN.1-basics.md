From Wikipedia:

>ASN.1 is an interface description language for defining data structures that
>can be serialized and deserialized in a standard and cross-platform way. It is
>broadly used in telecommunications and computer networking, and also in
>cryptography.

ASN.1 is a notation independent of the way data are encoded. Encodings are
specified in Encoding Rules.

The most used encoding rules are BER (Basic Encoding Rules) and DER
(Distinguished Encoding Rules). Both are quite equivalent, but the latter is
specified to guaranty uniqueness of encoding. But, in fact, there are just
little differences between them.

ASN.1 provides basic objects, such as: integers, many kinds of strings, floats,
booleans. It also provides some container objects (sequences and sets). They all
are defined in Universal class. A protocol may defined others objects, which
will be grouped in the Context class. For example, SNMP defines GetRequest-PDU
object in this class. They also exist Private and Application classes.

Each basic object has a tag, used by the encoding rules. For example, Boolean
has tag value 1, Integer has tag value 2.
In context class, tags begin at 0xA0. For example, in SNMP context, 0xA0 tag is
a GetRequest-PDU.

Others objects may be constructed from those basic ones using Sequences and Sets.
Sequences are like ruby arrays. Sets are arrays limited to a unique object type.

Finally, a ASN.1 object is a tree, whose leafs are basic types, and non-leaf nodes
are Sets or Sequences.
