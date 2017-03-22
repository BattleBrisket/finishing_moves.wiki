### Core Class Additions

#### [Array](Array)
  - [`Array#to_hash_values`](Array#arrayto_hash_values)
  - [`Array#to_indexed_hash`](Array#arrayto_indexed_hash)
  - [`Array#to_hash_keys`](Array#arrayto_hash_keys)

#### [Enumerable](Enumerable)
  - [`Enumerable#key_map`](Enumerable#enumerablekey_map)
  - [`Enumerable#key_map_reduce`](Enumerable#enumerablekey_map_reduce)

#### [Hash](Hash)
  - [`Hash#delete!`](Hash#hashdelete)
  - [`Hash#delete_each`](Hash#hashdelete_each)
  - [`Hash#delete_each!`](Hash#hashdelete_each-1)

#### [Kernel](Kernel)
  - [`Kernel#nil_chain`](Kernel#kernelnil_chain)
  - [`Kernel#cascade`](Kernel#kernelcascade)
  - [`Kernel#class_exists?`](Kernel#kernelclass_exists)

#### [Numeric](Numeric)
  - [`Integer#length`](Numeric#integerlength)
  - [`Numeric#add_percent`](Numeric#numericadd_percent)
  - [`Numeric#subtract_percent`](Numeric#numericsubtract_percent)

#### [Object](Object)
  - [`Object#same_as`](Object#objectsame_as)
  - [`Object#not_nil?`](Object#objectnot_nil)
  - [`Object#is_an?`](Object#objectis_an)
  - [`Object#is_not_a?`](Object#objectis_not_a)
  - [`Object#true?`](Object#objecttruefalsebool)
  - [`Object#false?`](Object#objecttruefalsebool)
  - [`Object#bool?`](Object#objecttruefalsebool)
  - [`Object#true_?`](Object#objecttrue_-objectfalse_)
  - [`Object#false_?`](Object#objecttrue_-objectfalse_)

#### [String](String)
  - [`String#dedupe`](String#stringdedupe)
  - [`String#keyify`](String#stringkeyify)
  - [`String#slugify`](String#stringslugify)
  - [`String#match?`](String#stringmatch)
  - [`String#nl2br`](String#stringnl2br)
  - [`String#newline_to`](String#stringnewline_to)
  - [`String#numeric?`](String#stringnumeric)
  - [`String#remove_whitespace`](String#stringremove_whitespace)
  - [`String#replace_whitespace`](String#replace_whitespace)
  - [`String#strip_all`](String#stringstrip_all)

### Multi-Class Modifications

#### [Fiscal Calendar Calculations](Fiscal-Calendar-Calculations)

#### [Boolean Typecasting](Boolean-Typecasting)
  - [`String#to_bool`](Boolean-Typecasting#stringto_bool)
  - [`Fixnum#to_bool`](Boolean-Typecasting#fixnumto_bool)
  - [`NilClass#to_bool`](Boolean-Typecasting#nilclassto_bool)
  - [`TrueClass#to_bool` and `FalseClass#to_bool`](Boolean-Typecasting#trueclassto_bool-and-falseclassto_bool)
  - [Typecasting *from* `Boolean` and `Nil`](Boolean-Typecasting#typecasting-from-boolean-and-nil)

