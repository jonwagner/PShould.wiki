# The Should Be Command #

'Should Be' and 'Should Equal' are very similar, but Should Be supports a few more options.

	actual | Should [not] Be [operator] value [and | -test]

By default, the operator is assumed to be -eq, but you can specify other operators instead, or use more readable forms:

* EqualTo, -eq, eq
* NotEqualTo, -ne, ne
* GreaterThan, -gt, gt
* GreaterThanOrEqualTo, -gte, gte
* LessThan, -lt, lt
* LessThanOrEqualTo, -lte, lte

Value is typically a constant, but can be many different things:

* Constant or variable - performs the given operation test.
* Array or hashtable - performs an equality test at the element level.
* Null - equivalent to $null.
* Empty - equivalent to '' or an empty array or hashtable.

Both `and` and `-test` are supported. See [[Chaining Assertions with And]] and [[Testing without Throwing with -Test]].