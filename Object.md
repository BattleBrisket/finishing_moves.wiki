# Extensions to `Object`

### `Object#same_as`
###### Alias: `same_as?`

Comparison operator that normalizes both sides into strings, then runs them over `==`. The comparison will work on any class that has a `to_s` method defined on it.

*Rationale:* We love working with symbols in our code, but symbol values become strings when they hit the database. This meant typecasting wherever new and existing data might collide. No more!

```ruby
# All these comparisons will return true

:foobar.same_as 'foobar'
'foobar'.same_as :foobar
'1'.same_as 1
2.same_as '2'
3.same_as 3
```

Normal case-sensitivity rules apply.

```ruby
:symbol.same_as :SYMBOL
# => false

:symbol.same_as 'SYMBOL'
# => still false
```

Since this method is defined in Object, your own custom classes inherit it automatically, allowing you to compare literally anything at any time, without worrying about typecasting!

**Make sure you define sane output for `to_s`** and you're all set!

```ruby
class User
  attr_writer :handle

  def handle
    @handle || "faceless_one"
  end

  def to_s
    handle.to_s
  end
end

user = User.new
:faceless_one.same_as user
# => true
user.same_as :faceless_one
# => true
user.same_as 'faceless_one'
# => true
user.same_as 'FACELESS_ONE'
# => false
```

### `Object#not_nil?`

Because that dangling `!` on the front of a call to `nil?` is just oh so not-ruby-chic.

```ruby
nil.not_nil?
# => false
'foobar'.not_nil?
# => true
```

Pass me one of those PBR's.

### `Object#is_an?`

Alias for the [`is_a?` method](http://ruby-doc.org/core-2.2.0/Object.html#method-i-is_a-3F), for even more Ruby chic!

```ruby
1.is_a? Integer
# => true, and a thorn in the side of grammar teachers everywhere!
1.is_an? Integer
# => still true, but now I don't mentally pause every time I read it.
```

Now pass me another PBR and my fedora.

### `Object#is_not_a?`

Inversion of the [`is_a?` method](http://ruby-doc.org/core-2.2.0/Object.html#method-i-is_a-3F).

As compared to `!foo.is_a?(Bar)`, it reads a lot more naturally.

```ruby
a = [1,2,3]
a.is_not_a? Array
# => false
a.is_not_a? Hash
# => true
```

### `Object#is_one_of?`

Perform the [`is_a?` method](http://ruby-doc.org/core-2.2.0/Object.html#method-i-is_a-3F) check against an array of classes simultaneously.

Returns `true` when it finds a match, and `false` if all comparisons ultimately fail.

```ruby
a = 'a string'
a.is_one_of? String, Symbol, OpenSSL, PrettyPrint
# => true
b = :a_symbol
b.is_one_of? String, Symbol, OpenSSL, PrettyPrint
# => true
c = ['an array']
c.is_one_of? String, Symbol, OpenSSL, PrettyPrint
# => false
```

In keeping with our proper grammar kick, an alias `is_not_an?` is provided.

### `Object#[true|false|bool]?`

Boolean complements to the `nil?` checker. If you expect or are only concerned with a boolean value in a given variable, these will provide appropriate `true`/`false` responses.

Think of them as shorthand for longer comparison checks...

```
# var == true
var.true?

# var == false
var.false?

# var == true || var == false
var.bool?
```

Anything other than an appropriate `TrueClass` or `FalseClass` value will return `false`...

```
'true'.bool?
# => false

:true.bool?
# => false

1.true?
# => false

0.false?
# => false
```

If you wish to represent `true` or `false` values as strings, numbers or symbols, have a look at the [Boolean typecasting methods](Boolean-Typecasting).

### `Object#true_?`, `Object#false_?`

Same logic as `true?` and `false?` but will raise a `RuntimeError` if the value is anything other than a boolean.

Great when you want to explicitly expect boolean results, and non-booleans indicate a problem with your code.

```
true.true_?
# => true

true.false_?
# => false

false.true_?
# => false

false.false_?
# => true

nil.false_?
# => RuntimeError: value is not a boolean class (NilClass)

'true'.true_?
# => RuntimeError: value is not a boolean class (String)
```
### `Object#numeric?`
###### `foo.numeric?`

Simple, efficient way to check if an object (usually a string) is actually a number.

Great when pulling data from files and other sources that default to string values, but works on all objects.

```
"42".numeric?
#=> true

"-42".numeric?
#=> true

"1.2".numeric?
#=> true

"0".numeric?
#=> true

"1.2e34".numeric?
#=> true

"1_000".numeric?
#=> true

"a 42".numeric?
#=> false

"1.2.3".numeric?
#=> false

" ".numeric?
#=> false

"some words".numeric?
#=> false

:symbols.numeric?
#=> false

ArgumentError.new.numeric?
#=> false
```
