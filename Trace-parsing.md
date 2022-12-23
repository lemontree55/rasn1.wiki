Since RASN1 0.12.1, tracing ability is added when parsing data. This aims at easing debugging.

To trace parsing on STDOUT:

```ruby
RASN1.trace do
  Types::Integer.new.parse!("\x30\x06\x02\x01\x01\x02\x01\xff".b)
end

# on STDOUT:
# [ 16 ] SEQUENCE (0x30), len: 6 (0x06)
#   [ 2 ] INTEGER (0x02), len: 1 (0x01)    1 (0x01)
#   [ 2 ] INTEGER (0x02), len: 1 (0x01)    -1 (0xff)
```