Unlike JavaScript (ES5 and older versions), **YJLO Script** is block-scoped. Every pair of braces `{}` defines a new scope. Local variables declared in a scope are visible to its own scope as well as all sub-scopes, but invisible to its parent-scopes.
```swift
var a = 1;
func bar(){
	var a = 2;
	var b = 3;
	print( a );		// output 2
	if (true) {
		print( b );	// output 3
		var c = 4;
		print( c );	// output 4
	}
	print( c );		// Error: Cannot find variable: c
}
bar();
print( a );		// output 1
print( b );		// Error: Cannot find variable: b
```