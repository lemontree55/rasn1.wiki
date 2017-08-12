RASN1 is a pure ruby library to handle ASN.1-encoded data.

RASN1 eases writing of ASN.1 definitions. These definitions may be used as parsers or/and encoders.

## Define

The `RASN1::Model` is the base class to define a model.

You may define a simple model:

```ruby
#  seq ::= SEQUENCE {
#            present BOOLEAN,
#            value   INTEGER OPTIONAL
#          }
class SimpleModel < RASN1::Model
  sequence :seq,
           content: [boolean(:present),
                     integer(:value, optional: true)]
end
```
or more complex ones:

```ruby
#  root ::= SEQUENCE {
#             id   OBJECT IDENTIFER,
#             data OCTET STRING DEFAULT "void",
#             SEQUENCE OF SimpleModel
#           }
class ComplexModel < RASN1::Model
  sequence :root,
           content: [objectid(:id),
                     octet_string(:data, default: "void"),
                     sequence_of(:list, SimpleModel)]
end
```

`RASN1::Model` provides methods to define most of base ASN.1 types:

    boolean(name, options={})
    integer(name, options={})
    bit_string(name, options={})
    octet_string(name, options={})
    null(name, options={})
    objectid(name, options={})
    enumerated(name, options={})
    utf8_string(name, options={})
    numeric_string(name, options={})
    printable_string(name, options={})
    ia5string(name, options={})
    visible_string(name, options={})
    sequence(name, options={})
    set(name, options={})
    choice(name, options={})
    any(name, options={})

and also:

    sequence_of(name, type, options={})
    set_of(name, type, options={})

For `options`, see [RASN1::Types::Base documentation](http://www.rubydoc.info/gems/rasn1/RASN1/Types/Base#initialize-instance_method). `type` is a Class, subclass of `RASN1::Model` or `RASN1::Types::Base`.

There is also a method helper to nest a model in another one:

    model(name, klass)
## Parse

Parsing is as easy as:
```ruby
asn1 = ComplexModel.parse der_or_ber_string
asn1[:id].value                  # => Integer
asn1[:data].value                # => String
asn1[:list].value                # => Array<Hash>
asn1[:list].value[0][:present]   # => value of Boolean from first SimpleModel in SEQUENCE OF
asn1[:list].value[1][:present]   # => value of Boolean from second SimpleModel in SEQUENCE OF
asn1[:list].value[1][:value]     # => value of Integer from second SimpleModel in SEQUENCE OF
```

Parsed data may also be got as a Hash:
```ruby
asn1.to_h   # => { root: { id: 155, data: "void", list: [{present: true, value: 1}, {present: true, value: 2}] } }
```

## Encode
```ruby
asn1 = ComplexModel.new
asn1[:id] = 155
asn1[:list].value << { present: true, value: 1}
asn1[:list].value << { present: true, value: 2}
asn1.to_der      # => DER string
```

## Documentation
Complete API documentation is available at http://www.rubydoc.info/gems/rasn1