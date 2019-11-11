Models and how to define them are explained in [[About models]] page. You should read it
first.

## Used models

From following ASN1. definitions:

```
blob_type ::= SEQUENCE {
                n1 INTEGER,
                n2 OCTET STRING
              }

seq ::= SEQUENCE {
          present BOOLEAN,
          value   INTEGER OPTIONAL
        }

root ::= SEQUENCE {
           id    OBJECT IDENTIFER,
           data  OCTET STRING DEFAULT "void",
           blob blob_type,
           list  SEQUENCE OF seq
         }
```

we define our models:

```ruby
class BlobType < RASN1::Model
  sequence :blob_type,
           content: [integer(:n1),
                     octet_string(:n2)]
end

class Seq < RASN1::Model
  sequence :seq,
           content: [boolean(:present),
                     integer(:value, optional: true)]
end

class Root < RASN1::Model
  sequence :root,
           content: [objectid(:id),
                     octet_string(:data, default: "void"),
                     model(:blob, BlobType),
                     sequence_of(:list, Seq)]
end
```

These 3 models will be used as examples in this document.

## Parse with models

Using our previously defined models, parsing is as easy as:

```ruby
asn1 = Root.parse(der_string)
```

`asn1` is then a `Root` object. As `Root` is a subclass of `RASN1::Model`, access to
elements may be done through `#[]` method:

```ruby
asn1[:id]              #=> RASN1::Types::ObjectId
asn1[:id].value        #=> String
asn1[:data]            #=> RASN1::Types::OctetString
asn1[:data].value      #=> String
asn1[:blob]            #=> BlobType
asn1[:blob][:n2]       #=> RASN1::Types::OctetString
asn1[:blob][:n2].value #=> String
asn1[:list]            #=> RASN1::Types::SequenceOf
asn1[:list].value      #=> Array
```

Access to SEQUENCE OF elements is also done through `#[]`, as a SEQUENCE OF is like an
array:

```ruby
asn1[:list][0]         #=> Seq, first element of list
asn1[:list][1]         #=> Seq, second element of list
```

And, as `Seq` is also a model, you can easily access its members:

```ruby
asn1[:list][0][:present]      # => RASN1::Types::Boolean
asn1[:list][0][:value]        # => RASN1::Types::Integer
asn1[:list][0][:value].value  # => Integer
```

Since v0.7.0, subelement's value of a model may be accessed through their name using `#value`:

```ruby
asn1.value(:id)  #=> String
asn1.value(:n2)  #=> String, equivalent to asn1[:blob][:n2].value
```

`#value` can take care of SEQUENCE/SET OF elements. Following example will return value of `present` element of first item in `list` element from Root model.

```ruby
asn1.value(:list, 0, :present)  # => Boolean
# equivalent to:
asn1[:list][0][:present].value
```

Parsed data may also be got as a Hash:

```ruby
asn1.to_h  #=> {:root=>{:id=>153, :data=>"void", :list=>[{:present=>true, :value=>1}, {:present=>false}]}}
```

## Encode with models

Given previous models, encoding is also easy:

```ruby
asn1 = Root.new
asn1[:id] = 153
asn1[:list] << { present: true, value: 1}
asn1[:list] << { present: false}
asn1.to_der      # => DER string
```

First level elements may also be set when creating object:

```ruby
asn1 = Root.new(id: 153, data: 'non-void')
```

## Adanced topics

Some models may be created with some advanced objects, which have some special features:
ANY and CHOICE objects.

### ANY object

ANY is a special ASN.1 object which accepts any ASN.1 object in definition, but the kind
of expected object depends on another one. A simple example is `VarBind` type from SNMP
protocol:

```
VarBind ::= SEQUENCE {
              name  OBJECT IDENTIFIER,
              value ANY     -- depends on name
            }
```

`VarBind` is a variable binding, i.e. an association between a variable name (here an
OBJECT IDENTIFIER) and a variable value. The kind of `value` depends on `name`: some
may be an INTEGER, and some others an OCTET STRING, for example.

`RASN1::Types::Any` class accepts any RASN1 type as value. More, if its value is `nil`,
it will encode as a NULL object.

First, define a RASN1 model:

```ruby
class VarBind < RASN1::Model
  sequence :varbind,
           content: [objectid(:name), any(:value)]
end
```

To encode a varbind with an Integer value, we have to do:

```ruby
vb = VarBind.new(name: '1.2.3.4', value: RASN1::Types::Integer.new(143))
vb.to_der #=> DER string with value encoded as an INTEGER
```

But, when parsing, as our model cannot guess real type, we have more work to do:

```ruby
vb = VarBind.parse(der)
vb[:value]         #=> RASN1::Types::Any
vb[:value].value   #=> DER string of real object

if vb[:name].value == '1.2.3.4'
  vb[:value].value = RASN1::Types::Integer.parse(vb[:value].value)
end
```

### CHOICE object

CHOICE is a special ASN.1 object. It permits to enable multiple types for a value, but
only one of these types may be used in a record. When a data with a CHOICE is encoded, only
selected type is encoded: CHOICE is not embedded in DER string.

Let's take an example:

```
MyType ::= CHOICE {
               integer        INTEGER,
               string         PRINTABLE STRING
           }
```

`MyType` is a type giving choice between an integer or a string. Equivalent RASN1 model
is:

```ruby
class MyType < RASN1::Model
  choice :my_type,
         content: [integer(:integer), printable_string(:string)]
end
```

A `RASN1::Types::Choice` has some specific methods:

* `#chosen` attribute may get or set chosen type,
* `#chosen_value` method is a shortcut to selected type in choice.

#### Parse a CHOICE object

When parsing, `#chosen` is set automagically, so `#chosen_value` directly points to parsed
value.

For example, when parsing a PRINTABLE STRING with MyType type:

```ruby
mt = MyType.parse(print_str_der)
# get type index in content array of choice
mt.chosen                        #=> 1
# Get parsed type (here, mt.root is a shortcut for mt[:my_type])
mt.root.value[mt.chosen]   #=> RASN1::Types::PrintableString
# Get parsed value
mt.root.value[mt.chosen].value   #=> String
#    or
mt.chosen_value                  #=> String
```

#### Encode a CHOICE object

When encoding a CHOICE, the first action should be to choose type to encode. For example,
to encode an INTEGER using MyType:

```ruby
mt = MyType.new
mt.chosen = 0   # integer is first element of content array
```

Then chosen value may be set accordingly with its type:

```ruby
mt.set_chosen_value 145
mt.chosen_value          #=> 145
mt.to_der                #=> DER string encoding an INTEGER
```
