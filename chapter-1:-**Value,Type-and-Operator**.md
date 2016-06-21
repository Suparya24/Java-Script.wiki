chapter 1: **Value,Type and Operator**
 
**Value:**

A chunk of bits that represent a piece  of information is known as value. Every  value has a type which determines its role.
Java Script supports 6 **types**:

1. number  
2. string
3. Boolean
4. function 
5. object 
6. undefined

To create value we must have to invoke its name or we have to store it somewhere. 

Var x=10;

**Number**:
 Number represents numeric value.
 var x= 10;
**operator**: Arithmetic operation(+,-,*,%,/)
 There are three special type of  numbers in java script-
 infinity 
-infinity
NaN(Not a Number)- represents not a meaningful result like 0/0
**String**: 
String represent a text and written  inside a quote( can be a “” or '')
“  string” or 'string'
/n- new line 
/t-  tab
+ - concatenate
Operator:   
_Unary operator_: takes only one value,
 
 typeOf- produce a string vale

 typeOf(10)- number

typeof 'supu'- string

_ binary operter_: -
(-(10-2)=-8
**Boolean  **

Boolean value distinguish between 2 possible cases ie. yes or no(true or false)

 console.log(3<2)-- false

console.log(3>2)-- true

Upper case letter are always less than lowercase letter. ie. z<a (true)

There is one vale that is not equal to it self. ie. NaN=Nan(false)

**Logical operator**:(and ,or and not)

**AND:**

true && true-- true

true && false-- false

false&& false --false

false && false--false

**OR:**

true || true- true

true|| false --true

false|| true-- true

false || false-- false


**NOT:(!)**

! true- false

!false-true

  

_Ternary operator_: takes 3 value
  true?1:2
If the condition will be true then result will be 1 else 2.
 
There are 2 special values .

1.undefined

2.null

They used to denote the absence of meaning full values. they are  themselves values  but  they carry no information

Undefined means a variable  is declared but not  assigned any value,   whereas  we can assign  null  value to a variable which means that value is empty.

Automatic Type Conversion:

8*null=0

"5"-1=4

"5"+1=51(concatenate)

"five"*2=NaN

false===0(true)




