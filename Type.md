## Number
[TODO]

## String
[TODO]

## Boolean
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
Empty list: `[]`  
List with initial elements: `[1, 2, 3]`  
  
### Funtions
#### $is_list
Function call | Output 
--- | --- 
`$is_list( [] )` | true  
`$is_list( [1, 2] )` | true  
`$is_list( 4 )` | false  
`$is_list( null )` | false  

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

## Array (Beta)
### Create
`Array(3)`  
`Array([2,3,4])`  
### Indexing
```go
a := Array([3,8,5,-2])
a[0]	// => 3
a[2]	// => 5
```
### Length
```
a.len
```
[TODO]