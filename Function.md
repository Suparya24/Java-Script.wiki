**Function:**

 Functions  are the concept of wrapping  a piece of program  which we can use through out the program  where we need. It gives the concept of reuse ability.in java Script functions  are object type. functions always returns a value. There should be a return statement along with  the value produce by the function, If it does not return any value then . 

 Function declaration  stats with the keyword 'Function' followed by the function name. A function  have  set of parameters and body which contains  the  statements which  will execute when the function  is called. 
 A function can have multiple parameters or no parameters.

** Declaration:**

 function functionName(parameters/alias){
 //body
}
 add(arguments);// function call

 example:
 function add( value1, value2){
   return value1+value2; 
} 
 console.log(add(10,20)); // result= 30


The return statement  jumps out of the function and  returns the value produced by the function when the function  is called.
The parameters  behave  like  normal variables, but the  initial values are given by the caller function.
The variables declared outside to the function is known as global variable, and the variables declared inside the function is known as local variable.

var x=10;// global variable

var square = function() {

  return x * x;

};

console.log(square()); //100



var square = function() {

  var x=10;//local variable

  return x * x;

};

console.log(square());


**Call Stack:**

   while a program is running , the computer must have to  remember  the   context , from which function was called. The place where the computer stores the context is a call stack. 
Each time a function is called, the current context is put on top of this “stack”. When the function returns, it removes the top context from the stack and uses it to continue execution.
computer needs memory to store the contexts. when the stack became too big , its shows 'Maximum call stack size exceeded','out of call stack'.

Exp:

function a() {

  return b();

}

function b() {

  return a();

}

console.log(a() + " came first.");

//Maximum call stack size exceeded

Optional Arguments:

 alert("Hello", "Good Evening", "How do you do?");

// result : Hello in the alert box

  alert()  accepts only 1 argument. If you will pass more than one it will accept the 1st argument, and ignore the others.
 In java script if you give too many arguments, the extra  will be ignored and  if you provide too less the missing parameter taken as undefined

**Recursion**

when the function calls itself  is know an recursion.

var num = 8
 
//recursive
var factorial = function(n) {
    if(n == 0) {
        return 1
    } else {
        return n * factorial(n - 1);
    }
}
 
console.log(factorial(num));
//40320

**Exercise:**

**1.Write a function min that takes two arguments and returns their minimum.**

Answer:
var min= function(val1,val2){
  console.log(Math.min(val1,val2));
}

min(10,20);

2.

Answer:
var isEven=function(value){

   var result= value-2;
   if(result<0){
     return;
   }
   if(result===0){   
     return 'isEven';
   } 
  if(result===1){
     return 'isOdd';
   }
  
  isEven(result);
}

 console.log(isEven(50));// isTrue

 console.log(isEven(75));//isOdd

 console.log(isEven(-1));//Maximum call stack size exceeded


3.

Answer:







 


 
 
