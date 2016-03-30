#Custom JS Methods
##Array
####_combine()
[]._combine(_arr,_operator)

>**Description**

	add, subtract, multiply or divide the content of 2 arrays

>**Parameters**

Parameter | Description | optional |
|:---		 |:---     		|		---: |
--------- | ----------- | -------- |
_arr |  Array or number to combine with the array. If this is a number it will be applied to every element of the array. If the arrays are not the same length, the smaller array will be filled with 0 or 1 (since you can't divide by 0) | |
_function | String of the mathematical Operator ("+", "-" , "/" , "*") | |

>**Returns**

    Array

>**Example(s)**

```javascript
var arrA = [0,1,2,3];
var arrB = [1,1,2,2];
arrA._combine(arrB,"+"); // returns [1,2,4,5]
arrA._combine(arrB,"*"); // returns [0,1,4,6]
```
___

##PropertyGroup
##Property
##FootageItem