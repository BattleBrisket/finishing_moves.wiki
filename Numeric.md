# Extensions to Numerical classes

### `Integer#length`

Ruby doesn't provide a native way to see how many digits are in an integer, but that's exactly what we worry about anytime database `INT` lengths collide with Ruby `Fixnum` or `Bignum` values.

```ruby
1.length
# => 1
9.length
# => 1
90.length
# => 2
900.length
# => 3
9000.length
# => 4
9001.length
# => OVER NINE THOUSAAAAAAND (also 4)

12356469787881584554556.class.name
# => "Bignum"
12356469787881584554556.length
# => 23
```

Attempting to use this method on anything other than `Fixnum` and `Bignum` will raise an `ArgumentError`.

```ruby
12356469.987.class.name
# => "Float"
12356469.987.length
# => ArgumentError: Cannot get length: "12356469.987" is not an integer

1265437718438866624512.123.class.name
# => "Float" (but it's really BigDecimal)
1265437718438866624512.123.length
# => ArgumentError: Cannot get length: "1.2654377184388666e+21" is not an integer
```

##### Alias

`length` is aliased to `digits` for alternative clarity.

### `Numeric#subtract_percent`

A common need in almost any ecommerce situation, this method returns the remainder after subtracting a given percent of the original value.

Works with all classes that inherit from `Numeric`, including `Fixnum`, `Bignum`, `Float` and `BigDecimal`.

```ruby
# What's 10% off of 50?
50.subtract_percent(10)
# => 45.0

1.0.subtract_percent(10)
# => 0.9

12654377184.123123.subtract_percent(10)
# => 11388939465.710812
```

##### Alias

`subtract_percent` is aliased to `percentage_off` for alternative clarity.
