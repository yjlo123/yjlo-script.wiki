Type | $type(x) | Check 
--- | --- | --- 
Number | 'number' | .isNumber 
Boolean | 'boolean' | .isBoolean 
[String](https://github.com/yjlo123/yjlo-script/wiki/Type#string) | 'string' | .isString 
[Pair](https://github.com/yjlo123/yjlo-script/wiki/Type#pair) | 'pair' | .isPair 
[List](https://github.com/yjlo123/yjlo-script/wiki/Type#list) | 'list' | .isList 
[Array](https://github.com/yjlo123/yjlo-script/wiki/Type#array) | 'array' | .isArray 

## String
Strings are values enclosed by single quotes or double quotes.
```golang
str1 := 'This is a string'
str2 := "This is also a string"
```
To declare multi-line string, use back quote
```golang
str := `line 1
line 2
line 3`
```
### Methods
[TODO]  
#### .len
#### .toCharList
#### .charCode
#### .substring(from, to)

### Indexing
[TODO]  
## Pair
### Create
```swift
p := (2,5)
```
### Get values
```swift
p.head	// => 2
p.tail	// => 5
```

## List
List is one of the primitive data types in **YJLO Script**.

### Create a list
Empty list:  
```swift
[]
```
List with initial elements:
```swift
[1, 2, 3]
```
Nested list: 
```swift
[1, [2, 3], [4]]
```
The last comma (trailing comma) in the list is ignored. For example,
```swift
list = [
        [1,2],
        [3,4],
       ]
```
is also valid.
  
### Methods
#### .isEmpty
Function call | Output 
--- | --- 
`[].isEmpty` | true  
`[1, 2].isEmpty` | false  

#### .head
Function call | Output 
--- | --- 
`[1, 2, 3].head` | 1  
`[3].head` | 3  

#### .tail
Function call | Output 
--- | --- 
`[1, 2, 3].tail` | [2,3]  
`[1, 2].tail` | [2]  
`[1].tail` | []  

#### .len
Function call | Output 
--- | --- 
`[1, 2, 3].len` | 3  
`[].len` | 0  

#### .reversed
Function call | Output 
--- | --- 
`[1, 2, 3].reversed` | [3, 2, 1]  

#### .has(element)
Function call | Output 
--- | --- 
`[1, 2, 3].has(3)` | true  
`[1, 2, 3].has(4)` | false  

#### .index(element)
Function call | Output 
--- | --- 
`[1, 2, 3].index(3)` | 2  
`[1, 2, 3].index(4)` | -1  

## Array
### Create
Create an array without initial data  
```swift
/* create an array */
Array(3)	// => an array with length of 3

/* create a multi-dimensional array */
Array(10,8,2)	// => a 10x8x2 array
```  
Create an array with initial data by giving a list  
```swift
Array([2,3,4])

Array([[1,2,3], [4,5,6], [7,8,9]])	// => a 3x3 array
```  

### Indexing
```go
a := Array([3,8,5,-2])

a[0]	// => 3
a[2]	// => 5

/* negative index */
a[-1]	// => -2
a[-4]	// => -3

/* multidimensional indexing */
b := Array(3,4,2)
b[1][2][0] = 5
```

### Methods
#### .len
Function call | Output 
--- | --- 
`Array([1,2,3]).len` | 3  
`Array().len` | 0  

#### .index(element)
Function call | Output 
--- | --- 
`Array([1,2,3]).index(2)` | 1  
`Array([1,2,3]).index(5)` | -1  