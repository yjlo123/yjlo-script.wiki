## Number
[TODO]

## String
[TODO]

## Boolean
[TODO]

## List
List is one of the primitive data types in **YJLO Script**.

### Create a list
Method 1:
$list(1, 2, 3)
  
Method 2:
[1, 2, 3]
  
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