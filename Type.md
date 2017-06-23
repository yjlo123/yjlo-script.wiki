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

#### $is_empty
Function call | Output 
--- | --- 
`$is_empty( [] )` | true  
`$is_empty( [1, 2] )` | false  
`$is_empty( [1] )` | false  

#### $head
Function call | Output 
--- | --- 
`$head( [1, 2, 3] )` | 1  
`$head( [3] )` | 3  

#### $tail
Function call | Output 
--- | --- 
`$tail( [1, 2, 3] )` | [2,3]  
`$tail( [1, 2] )` | [2]  
`$tail( [1] )` | []  