Decorators dynamically alter the functionality of a function or class.  
The name of the decorator should be prepended with an `#` symbol. 

## During function definition
```swift
func hello(f) {
	print("Hello!")
	return f
}

#hello
func welcome() {
	print("Welcome!")
}
```
`Hello!` is printed when `welcome` is defined.

## During function execution
```swift
func hello(f) {
	return func() {
		print("Hello!")
		f()
		print("Bye!")
	}
}

#hello
func welcome() {
	print("Welcome!")
}
```
If the decorated function has arguments:
```swift
func hello(f) {
	return func() {
		print("Hello!")
		f.$apply($args)
		print("Bye!")
	}
}

#hello
func welcome(name) {
	print("Welcome! " + name)
}
```
## Decorator arguments
```swift
func hello(f) {
	args := $args.tail
	return func() {
		print("Hello! " + args.head)
		f.$apply($args)
		print("Bye!")
	}
}

#hello("World")
func welcome(name) {
	print("Welcome! " + name)
}
```