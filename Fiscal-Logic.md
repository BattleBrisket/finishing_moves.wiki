# Fiscal Logic

Projects with a financial or business bent often have to deal with awareness of a fiscal year, which typically doesn't line up with a normal calendar year. These methods add the necessary awareness to your date and time objects, covering start and end dates for fiscal years and quarterly breakdowns.

**Note:** The methods outlined here are available to `Date`, `Time`, and `DateTime` objects. Examples below use `Time` on a fictitious `objekt`, but the others classes work just fine.

### `Time#fiscal_start=`
###### `objekt.fiscal_start = 8`

Sets the **month** in which the fiscal calendar will start on the given `objekt`, represented as an `Integer`. The exact date is always set to the first of the month, and is immutable. Set to January (`fiscal_start = 1`) by default on new objects.

Calling `objekt.fiscal_start`  without an assignment will return the currently set value.

```ruby
# Fiscal year set to January 1 on all these objects
foo = Time.new(2014, 1)
foo.fiscal_start
# => 1

bar = Date.new(2015, 9)
bar.fiscal_start
# => 1

baz = DateTime.new(2016, 9)
baz.fiscal_start
# => 1

baz.fiscal_start = 4
baz.fiscal_start
# => 4
```

### `Time#fiscal_quarter`
###### `objekt.fiscal_quarter`

Returns an integer representing the current quarter (i.e. the one in which the given object exists).

```ruby
jan01 = Time.new(2015, 1)
jan01.fiscal_quarter
# => 1

jan01.fiscal_start = 4
jan01.fiscal_quarter
# => 4

jan01.fiscal_start = 10
jan01.fiscal_quarter
# => 2
```

### `Time#all_quarter_months`
###### `objekt.all_quarter_months`

Returns an array of arrays, the first level representing the quarters in order, followed by the actual months within that quarter (represented as `Integer`s).

```ruby
jan01 = Time.new(2015, 1)
jan01.all_quarter_months
# => [[1,2,3], [4,5,6], [7,8,9], [10,11,12]]

jan01.fiscal_start = 4
jan01.all_quarter_months
# => [[4,5,6], [7,8,9], [10,11,12], [1,2,3]]

jan01.fiscal_start = 11
jan01.all_quarter_months
# => [[11,12,1], [2,3,4], [5,6,7], [8,9,10]]
```

### `Time#fiscal_quarter_months`
###### `objekt.fiscal_quarter_months`

Returns an array of integers, representing the months of the current quarter (i.e. the one in which the given object exists).

```ruby
jan01 = Time.new(2015, 1)
jan01.fiscal_start = 4
jan01.fiscal_quarter_months
# => [1,2,3]

jan01.fiscal_start = 2
jan01.fiscal_quarter_months
# => [11,12,1]

jan01.fiscal_start = 11
jan01.fiscal_quarter_months
# => [11,12,1]

jan01.fiscal_start = 9
jan01.fiscal_quarter_months
# => [12,1,2]
```

### `Time#first_month_of_quarter'
###### `objekt.first_month_of_quarter'

Returns an integer representing the first month of the current quarter (i.e. the one in which the given object exists).

```ruby
jan01 = Time.new(2015, 1)
jan01.fiscal_start = 4
jan01.first_month_of_quarter
# => 1

jan01.fiscal_start = 2
jan01.first_month_of_quarter
# => 11

jan01.fiscal_start = 11
jan01.first_month_of_quarter
# => 11

jan01.fiscal_start = 9
jan01.first_month_of_quarter
# => 12
```

### `Time#first_quarter'
###### `objekt.first_quarter'

Returns an array of integers, representing the months of the first quarter. Also aliased to `q1`.

```ruby
jan01 = Time.new(2015, 1)
jan01.first_quarter
# => [1,2,3]
jan01.q1
# => [1,2,3]
```

### `Time#second_quarter'
###### `objekt.second_quarter'

Returns an array of integers, representing the months of the second quarter. Also aliased to `q2`.

```ruby
jan01 = Time.new(2015, 1)
jan01.second_quarter
# => [4,5,6]
jan01.q2
# => [4,5,6]
```

### `Time#third_quarter'
###### `objekt.third_quarter'

Returns an array of integers, representing the months of the third quarter. Also aliased to `q3`.

```ruby
jan01 = Time.new(2015, 1)
jan01.third_quarter
# => [7,8,9]
jan01.q2
# => [7,8,9]
```

### `Time#fourth_quarter'
###### `objekt.fourth_quarter'

Returns an array of integers, representing the months of the fourth quarter. Also aliased to `q4`.

```ruby
jan01 = Time.new(2015, 1)
jan01.fourth_quarter
# => [10,11,12]
jan01.q2
# => [10,11,12]
```

### `Time#beginning_of_fiscal_year'
###### `objekt.beginning_of_fiscal_year'

Returns a new `Time` object representing the starting date of the fiscal year, based upon the date value of `objekt`.

```ruby
jan01 = Time.new(2015, 1)
jan01.fiscal_start = 3
jan01.beginning_of_fiscal_year.strftime('%F')
# => '2014-03-01'

jan01.fiscal_start = 9
jan01.beginning_of_fiscal_year.strftime('%F')
# => '2014-09-01'

jan01.fiscal_start = 12
jan01.beginning_of_fiscal_year.strftime('%F')
# => '2014-12-01'
```

The returned object will always match the original object class.

```ruby
Time.new.beginning_of_fiscal_year.class
# => Time
Date.new.beginning_of_fiscal_year.class
# => Date
DateTime.new.beginning_of_fiscal_year.class
# => DateTime
```

## more docs coming soon!

---

### `Time#beginning_of_fiscal_quarter'
###### `objekt.beginning_of_fiscal_quarter'

```ruby
jan01 = Time.new(2015, 1)
```

### `Time#end_of_fiscal_year'
###### `objekt.end_of_fiscal_year'

```ruby
jan01 = Time.new(2015, 1)
```

### `Time#end_of_fiscal_quarter'
###### `objekt.end_of_fiscal_quarter'

```ruby
jan01 = Time.new(2015, 1)
```

### `Time#quarter_starting_dates'
###### `objekt.quarter_starting_dates'

```ruby
jan01 = Time.new(2015, 1)
```

### `Time#quarter_ending_dates'
###### `objekt.quarter_ending_dates'

```ruby
jan01 = Time.new(2015, 1)
```

