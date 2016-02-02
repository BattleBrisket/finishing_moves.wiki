# Extensions to `Object`

### `Object#same_as`
###### Alias: `same_as?`

Comparison operator that normalizes both sides into strings, then runs them over `==`.

The comparison will work on any class that has a `to_s` method defined on it.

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

**Make sure you define sane output for `to_s`** and you're all set.

We love working with symbols in our code, but symbol values become strings when they hit the database. This meant typecasting wherever new and existing data might collide. No more!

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
a = Array
a.is_not_a? Array
# => false
a.is_not_a? Hash
# => true
```

In keeping with our proper grammar kick, we also provide an alias to `is_not_an?`
