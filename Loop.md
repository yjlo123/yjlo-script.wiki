- [While](https://github.com/yjlo123/yjlo-script/wiki/Loop#while-loop)
- [Do-while](https://github.com/yjlo123/yjlo-script/wiki/Loop#do-while-loop)
- [For](https://github.com/yjlo123/yjlo-script/wiki/Loop#for-loop)
- [Break](https://github.com/yjlo123/yjlo-script/wiki/Loop#break)
- [Continue](https://github.com/yjlo123/yjlo-script/wiki/Loop#continue)

### While Loop
```swift
var i = 0;
while i < 10 {
	i++;
}
```
```swift
var i = 0;
while (i < 10) i++;
```

### Do-while Loop
```swift
var i = 10;
do {
	i -= 2;
} while (i > 0);
```
```swift
var i = 10;
do i -= 2;
while i > 0;
```

### For Loop
**YJLO Script** provides a convenient `for statement` to loop through a block of code a number of times.  
The `for statement` format is:
```swift
for ([variable name] in ([start value], [end value]) by [increment value]) { 
	/* Clause */ 
}
```
For example:
```swift
for (i in (3, 8) by 2) {
	print( i );
}

// output 3, 5, 7
```
The `by [increment value]` part can be omitted, and the default increment is `1` if `[start value]` is less than `[end value]`, otherwise is `-1`.
```swift
for i in (3, 8) {
	print( i );
}

// output 3, 4, 5, 6, 7
```
```swift
for i in (5, 0) {
	print( i );
}

// output 5, 4, 3, 2, 1
```
`[start value]` can be omitted, and the default value is 0.
```swift
for i in (5) {
	print( i );
}

// output 0, 1, 2, 3, 4
```
`[start value]`, `[end value]`, and `[increment value]` can be any valid expression that is evaluated to a number.
```swift
var a = 3;
for i in (a, a**2) by a-1 {
	print( i );
}

// output 3, 5, 7
```

Similar to `if` statements, the `()` around the condition in `while`, `do-while` statements, or the `()` around the `[varialbe][range][increment]` in `for` statements can be omitted.  
`{}` can be omitted if there is only one statement in the clause.  

```swift
for (i in (9, 4) by -2)
	print( i );

// output 9, 7, 5
```

>#### **Caveat** 
>Do not omit both `()` and `{}` at the same time in `while` or `for` statements.  
>Omitting `{}` is not recommended.

### Break
The break statement "jumps out" of a loop.
```swift
var a = 0;
while true {
	a++;
	if (a > 5) {
		break;
	}
	print( a );
}

// output 1, 2, 3, 4, 5
```

### Continue
The continue statement "jumps over" one iteration in the loop.
```swift
for a in (10) {
	a++;
	if a%2 == 0 {
		continue;
	}
	print( a );
}

// output 1, 3, 5, 7, 9
```