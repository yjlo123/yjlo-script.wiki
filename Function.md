Functions can be passed as function parameters or returned by a function. A function is only visible after its definition.
```swift
func foo() {
	var a = 5;
	return a + 2 * 3;
}
print( foo() );	// output 11
```
```swift
func double(a) {
	return a * 2;
}

func apply_and_add1(fun, value){
	return fun(value) + 1;
}

var myFun = apply_and_add1;
print( myFun(double, 3) );	// output 7
```