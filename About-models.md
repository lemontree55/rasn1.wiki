RASN1 models help to define complex ASN.1 grammars. They may be used to parse DER or BER
strings, to encode data into DER format, or both.

## Define models

The `RASN1::Model` is the base class to define a model. All your custom models should
be subclasses of `RASN1::Model`.

### Simple example

Let's begin with a simple ASN.1 example:

```
seq ::= SEQUENCE {
          present BOOLEAN,
          value   INTEGER OPTIONAL
        }
```

A RASN1 model may be defined this way:

```ruby
class Seq < RASN1::Model
  sequence :seq,
           content: [boolean(:present),
                     integer(:value, optional: true)]
end
```

Here, we define a `Seq` class, subclass of `RASN1::Model`. Then we use
predefined class methods to refine our model:

* `sequence` defines a SEQUENCE object, named `seq`, and whose content is defined this
  way:
    * `boolean` defines a BOOLEAN object named `present`,
	* `integer` defines an INTEGER object, named `value`, and which is optional.

In a model, each element must be defined by a unique name.

### More complex example

Models may use others models. If we have this ASN.1 definition, which reuse or previous
defined `seq` type:

```
root ::= SEQUENCE {
           id    OBJECT IDENTIFER,
           data  OCTET STRING DEFAULT "void",
           list  SEQUENCE OF seq
         }
```

We may easily define it this way:

```ruby
class Root < RASN1::Model
  sequence :root,
           content: [objectid(:id),
                     octet_string(:data, default: "void"),
                     sequence_of(:list, Seq)]
end
```

Here, `Root` class is a model defined by:
* a SEQUENCE root element, named `root`, and containing:
    * an OBJECT ID object, named `id`,
    * an OCTET STRING object, named `data` and whose default value is `"void"`,
    * and a SEQUENCE OF object, named `list`, which is a sequence of Seq objects.

### Model helpers

To define models, some helpers are provided, one per supported ASN.1 object:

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
    ia5_string(name, options={})
    visible_string(name, options={})
    sequence(name, options={})
    set(name, options={})
    choice(name, options={})
    any(name, options={})

SEQUENCE OF and SET OF have another signature:

    sequence_of(name, type, options={})
    set_of(name, type, options={})

`options` is a hash passed to object constructor
(see [API documentation](http://www.rubydoc.info/gems/rasn1)).

`type`, for `sequence_of` and `set_of` methods, is:
* a model class used as a type,
* or a `RASN1::Types::Base` subclass object.

Finally, there is also a method helper to nest a model in another one:

    model(name, klass)
	
## Go further

Complete API documentation is available at http://www.rubydoc.info/gems/rasn1

You also may be interested by [[Use models for parsing and encoding]] page.
