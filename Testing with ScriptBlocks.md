# Testing with ScriptBlocks #

In some rare cases, you may need / want to run a custom validation with Should. Typically you could do:

	@(1,2,3) |% { $_ -gt 0 } | Should Be $True

But you can also pass a script block to Should:

	$x | Should { param ($value) MyTest $value }
