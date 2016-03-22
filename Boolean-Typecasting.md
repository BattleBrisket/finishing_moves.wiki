# Boolean Typecasting

## Typecasting *to* `Boolean`

Boolean values are frequently represented as strings and integers in databases and file storage. So we always thought it was a little odd that Ruby lacked a boolean typecasting method, given the proliferation of `to_*` methods for `String`, `Symbol`, `Integer`, `Float`, `Hash`, etc.

So we made some for `String`, `Integer`, and `Nil`.

### `String#to_bool`

Strings get analyzed and return `true` or `false` for a small set of potential values.

These comparisons are not case-sensitive.

```ruby
['1', 't', 'true', 'on', 'y', 'yes'].each do |true_string|
  true_string.to_bool
  # => true

  true_string.upcase.to_bool
  # => true
end

['0', 'f', 'false', 'off', 'n', 'no'].each do |false_string|
  false_string.to_bool
  # => false

  false_string.upcase.to_bool
  # => false
end
```

Empty strings and strings with only spaces evaluate to false

```ruby
["", " ", "  ", "                "].each do |empty_string|
  empty_string.to_bool
  # => false
end
```

A string with anything other than these matching values will throw an error.

```ruby
["foo", "tru", "trueish", "druish", "00", "000"].each do |bad_string|
  bad_string.to_bool
  # => ArgumentError: invalid value for Boolean
end
```

### `Fixnum#to_bool`

A zero is false, a one is true. That's it. Everything else throws `ArgumentError`.

```ruby
0.to_bool
# => false

1.to_bool
# => true

2.to_bool
# => ArgumentError: invalid value for Boolean: "2"

-1.to_bool
# => ArgumentError: invalid value for Boolean: "-1"

8675309.to_bool
# => ArgumentError: invalid value for Boolean: "8675309"
```

### `NilClass#to_bool`

A nil value typecasted to a boolean is false.

```ruby
nil == false
# => false

nil.to_bool
# => false

nil.to_bool == false
# => true
```

### `TrueClass#to_bool` and `FalseClass#to_bool`

In case your code calls `to_bool` on a variable of indeterminate type, they return what you expect.

```ruby
true.to_bool
# => true

false.to_bool
# => false
```

## Typecasting *from* `Boolean` and `Nil`

Complementing the methods to typecast boolean values coming out of data storage, we have methods to convert booleans and `nil` into integer and symbol representations.

**Starting in v0.8,** `NilClass#to_sym` now returns `nil`, rather than a symbol `:nil`

```ruby
true.to_i
# => 1
true.to_sym
# => :true

false.to_i
# => 0
false.to_sym
# => :false

nil.to_i
# => 0
nil.to_sym
# => nil
```
