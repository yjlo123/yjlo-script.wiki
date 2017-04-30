### Arithmetic Operators
- Addition `+`
- Subtraction `-`
- Multiplication `*`
- Integer division `/`
- Floating point number division `/.`
- Remainder `%`
- Power `**`
```swift
var a = 1 + 2;		// a equals 3; 
var b = 10 - 2;		// b equals 8;
var c = 5 * 2;		// c equals 10;
var d = 9 / 5;		// d equals 1;
var e = 9 /. 5;		// e equals 1.8;
var f = 9 % 5;		// f equals 4;
var g = 2 ** 3;		// g equals 8;
```

### Assignment Operator
variable_name = expression;
```swift
var a = 10;		// a <- 10
var b = a;		// b <- 10
var c = a + 2;		// c <- (10 + 2)
```

### Comparison Operators
- Equal `==`
- Not equal `!=`
- Less than `<`
- Less than or equal `<=`
- Greater than `>`
- Greater than or equal `>=`

### Logical Operators
- Logical NOT `!`
- Logical AND `&&`
- Logical OR `||`

### Bitwise Operators
| Operator   | Description | Example| In binary | Result | In binary |
| ----	| ---- | ---- | ---- | ---- | ---- |
| &		| AND	| 7 & 2		| 111 & 10		| 2		| 10			|
| \|	| OR	| 5 \| 3	| 101 \| 11		| 7		| 101			|
| ~		| NOT	| ~5		| ~[60 0s]0101	| -6	| [60 1s]1010	|
| ^		| XOR 	| 5 ^ 3		| 101 ^ 11		| 6		| 110			|
| <<	| Zero fill left shift	| 5 << 1	| 101 << 1			| 10	| 1010			|
| >>	| Signed right shift	| -5 >> 1	| [60 1s]1011 >> 1	| -3	| [60 1s]1101	|
| <<< 	| Zero fill right shift	| 5 >>> 1	| 101 >>> 1			| 2		| 10			|

### Increment and Decrement Operators
- Increment `++`
- Decrement `--`
```swift
var a = 5;
a++;		// same as a = a + 1;
print( a );	// output 6
```
### Compound Assignment Operators
- Add and assign `+=`
- Subtract and assign `-=`
- Multiply and assign `*=`
- Divide (integer) and assign `/=`
- Divide (float) and assign `/.=`
- Remainder and assign `%=`
- Power and assign `**=`
- Bitwise AND and assign `&=`
- Bitwise OR and assign `|=`
- Bitwise XOR and assign `^=`
- Left shift and assign `<<=`
- Right shift and assign `>>=`
- Zero fill right shift and assign `>>>=`

```swift
var a = 5;
a *= 2;		// same as a = a * 2;
print( a );	// output 10
```
>#### **Caveat** 
>All assignment operations return values, but they are not allowed to be used as any part of expressions. For example, `i++` can only be an assignment statement instead of a part of an expression.


### Conditional (ternary) Operator
```
condition ? expr1 : expr2 
```
If `condition` is true, the operator returns the value of `expr1`; otherwise, it returns the value of `expr2`.

```swift
var a = 2;
var b = a*2 > 5 ? a : 5;	// a*2 > 5 is false => b = 5
print(b < 10 ? "A" : "B");	// b < 10 is true => print "A"

// output A
```