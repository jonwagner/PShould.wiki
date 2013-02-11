# A Quick Tour of PShould #

Assuming you have already downloaded the PShould module, start off by importing it.

	Import-Module PShould

You can then use the Should command to assert that a certain condition is true. If the condition is false, Should will throw an exception.

	$x = 1
	$x | Should Be 1			# ok
	$x | Should Be 3			# throws

Should is very flexible. Some of the constructs it supports are shown below:

	5 | should be 5
	0 | should not be 1
	0 | should not !be 1
	0 | should ! be 1
	(1,2) | should be (1,2)
	(1,2) | should not be (3,4)
	(1,2,3) | should not be (3,4)
	@{a=1;b=2} | should be @{a=1;b=2}
	@{a=1;b=2} | should not be @{a=1;b=3}
	@{a=1;b=2} | should not be @{a=1;b=2;c=3}
	5 | should equal 5
	0 | should not equal 1
	(1,2) | should equal (1,2)
	(1,2) | should not equal (3,4)
	(1,2,3) | should not equal (3,4)
	(1,2) | should contain 1
	(1,2) | should not contain 3
	"hi, bob" | should match 'bob$'
	"hi, james" | should not match 'bob$'
	"" | should be blank
	"bob" | should not be blank
	@() | should be empty
	@(1) | should not be empty
	$null | should be null
	5 | should not be null
	{ throw "whoops" } | should throw
	{ throw "whoops" } | should throw -any
	{ throw "whoops" } | should throw "whoops"
	{ throw "whoops" } | should not throw "dang"
	{ "hi" } | should not throw
	"hi" | should { param($value) $value -eq 'hi' }
	@(1,2) | should { param($value) $value[0] + $value[1] -eq 3 }
	@(2,2) | should not { param($value) $value[0] + $value[1] -eq 5 
	1 | should be 1 and | should be 1
	1 | should be 1 and | should not be 2
	@() | should count 0
	@(1) | should count 1
	@(1,2) | should count 2
	@(1,2) | should not count 1 and | should count 2
	"pshould.psm1" | should exist
	"notafile" | should not exist
	"pshould.psm1" | should containcontent "should"
	"pshould.psm1" | should not containcontent "supercalifragilisticexpialidocious$"
	5 | should be -gt 4
	5 | should be gt 4
	5 | should be `> 4
