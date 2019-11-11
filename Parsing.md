## Basic usage

RASN1 may basically parse any DER or BER-encoded strings:

```ruby
RASN1.parse(der_string)
RASN1.parse(ber_string, ber: true)
```

This methods return an object of class, or inheriting from, `RASN1::Types::Base`.
Usually, returned object should be a `RASN1::Types::Sequence`, as ASN.1 object are
usually composed of a root SEQUENCE element (container object).

For example:

```
irb> RASN1.parse("\x30\x06\x01\x01\x00\x02\x01\x10")
=> SEQUENCE:
    BOOLEAN: false
    INTEGER: 16
```

DER string encodes a SEQUENCE containing a BOOLEAN with  value FALSE, and an INTEGER
with value 16.

Unknown tag values (such as tagged values) will be decoded using `RASN1::Types::Base`
class.

`RASN1.parse` is quite basic: it decodes binary ASN.1 stream without checking types.

## More advanced usage

### Check expected tags (simple but limited version)

To check expected ASN.1 tags, you may use type classes. From previous example, you
may do:

```ruby
seq = RASN1::Types::Sequence.new
seq.value << RASN1::Types::Boolean.new
seq.value << RASN1::Types::Integer.new
seq.parse!(der_string)
```

`#parse!` updates `seq` and others RASN1 objects on which it is pointing to. It also will
raise on unexpected tag:

```ruby
# raise RASN1::ASN1Error with message Expected UNIVERSAL CONSTRUCTED SEQUENCE but
#                                     get UNIVERSAL CONSTRUCTED SET
seq.parse!("\x31\x06\x01\x01\x00\x02\x01\x10")
```

RASN1 may parse binary strings with absent fields, if these fields are defined as optional
or have a default value:

```ruby
# will not raise on parsing if no Integer tag is present
int = RASN1::Types::Integer.new(optional: true)
# will have value 1 is no Integer tag is present when parsing
int = RASN1::Types::Integer.new(default: 1)
```

### Parse tagged values

ASN.1 permits to define types within classes, from existing universal ones.

By example, in X.509 certificates, `issuerUniqueID` in `TBSCertificate` is defined as
(ASN.1 notation):

```
TBSCertificate ::= SEQUENCE {
    ...
	issuerUniqueId    [1] IMPLICIT UniqueIdentifier OPTIONAL,
	...
}
```

Here, TBSCertificate type is defined as a SEQUENCE containing some elements. One element,
named `issuerUniqueId` is a tagged type (with tag value 1) of type `UniqueIdentifier`.
This element is also declared as OPTIONAL, i.e. it may be absent in binary encoding.
Moreover, tagged type are defined in context class in X.509.

Here is the definition of `UniqueIdentifier` type:

```
UniqueIdentifier  ::=  BIT STRING
```

It is just a renaming of universal type BIT STRING.

So, this element may be simply defined with RASN1:

```ruby
tbs_cert = RANS1::Types::Sequence.new
tbs_cert.value << ...
# Here, add issuerUniqueId
tbs_cert.value << RASN1::Types::BitString.new(implicit: 1, class: :context, optional: true, constructed: true)
```

Here, `constructed` option is set to `true` because all tagged value are defined as
CONSTRUCTED in X.509.

Explicit tagged values may also be parsed. For example, version element of TBSCertificate
is defined as:

```
TBSCertificate  ::=  SEQUENCE  {
    version         [0]  EXPLICIT Version DEFAULT v1,
    ...
}

Version  ::=  INTEGER  {  v1(0), v2(1), v3(2)  }
```

With RASN1, we can define it as:

```ruby
VERSION = { 'v1' => 0, 'v2' => 1, 'v3' => 2 }

tbs_cert = RASN1::Types::Sequence.new
tbs_cert.value << RASN1::Types::Enumerated.new(enum: VERSION, explicit: 0, class: :context, default: 'v1', constructed: true)

tbs_cert.value[0].parse!("\xa0\x03\x02\x01\x02".force_encoding('BINARY'))
tbs_cert.value[0].to_i     # => 2
tbs_cert.value[0].value    # => 'v3'
```

Since v0.7.0, elements of Sequence may be accessed trough `#[]`:

```ruby
tbs_cert[0]   #=> RASN1::Types::Enumerated
# equivalent to:
tbs_cert.value[0]
```

### Dig deeper

Checking expected tags this way quickly becomes tedious. A more powerful way is using
RASN1 [[models|About models]], which powers parsing and encoding of ASN.1 DER/BER strings.
