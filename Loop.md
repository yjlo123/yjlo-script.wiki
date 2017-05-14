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

Similar to `if` statements, the parenthesis `()` around the condition in `while` and `do-while` statements can be omitted.  
`{}` can be omitted if there is only one statement in the clause.

>#### **Caveat** 
>Do not omit both `()` and `{}` at the same time in `while` statements.  
>Omitting `{}` is not recommended.

### For Loop
**YJLO Script** provides a convenient `for statement` to loop through a block of code a number of times.  
The `for statement` format is:
```swift
for [variable name] in [range] by [increment value] { 
	/* Clause */ 
}
```
For example:
```swift
for i in 3...8 by 2 {
	print( i );
}

// OUTPUT: 3, 5, 7
```

`[increment value]` can be negative, and `[range]` should be a decreasing range in such case. For example,
```swift
for i in 5...3 by -1 {
	print( i );
}

// OUTPUT: 5, 4, 3
```

The `by [increment value]` part can be omitted, and the default increment value is `1`.
```swift
for i in 3...8 {
	print( i );
}

// OUTPUT: 3, 4, 5, 6, 7, 8
```

`[range]` can be half opened. Use `..<` for half-open increasing range, and `..>` for half-open decreasing range. For example,
```swift
for i in 3..<8 {
	print( i );
}

// OUTPUT: 3, 4, 5, 6, 7
```

Values in `[range]` and `[increment value]` can be any valid expression that is evaluated to a number.
```swift
var a = 3;
for i in a..<a**2 by a-1 {
	print( i );
}

// OUTPUT: 3, 5, 7
```
 
`{}` can be omitted if there is only one statement in the clause. But the `[varialbe] in [range] by [increment]` part has to be enclosed by a pair of parenthesis `()`.

```swift
for (i in 9...4 by -2)
	print( i );

// OUTPUT: 9, 7, 5
```

### Break
The break statement "jumps out" of a loop.
```swift
a := 0;
while true {
    if ++a > 5 {
        break;
    }
    print( a );
}

// OUTPUT: 1, 2, 3, 4, 5
```

### Continue
The continue statement "jumps over" one iteration in the loop.
```swift
for a in 0..<10 {
	if ++a % 2 == 0 {
		continue;
	}
	print( a );
}

// OUTPUT: 1, 3, 5, 7, 9
```