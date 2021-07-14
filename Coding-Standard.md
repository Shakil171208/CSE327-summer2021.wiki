# Coding Standard: HTML, CSS, JavaScript      
### Naming Conventions:        
### Variable Name:    
**HTML**       
HTML allows mixing uppercase and lowercase letters in element names. However, it is recommended to use lowercase element names as lowercase looks cleaner
and easier to write.        

**Example:**       
<.body>           
<.p>This is a paragraph.<./p>            
<./body>        
       
**Note: "<." is used in the above code is intentional as otherwise, only the output of the code was showing in the wiki.**        
        
**JavaScript**       
JavaScript is a case-sensitive language. This means that the language keywords, variables, function names must always be typed using camelCase convention. Global variables are written in UPPERCASE and Constants (like PI) written in UPPERCASE.        
    
**Example**        

<.!DOCTYPE html>                
<.html>               
   <.body>               
      <.h3>My favorite car<./h3>                   
      <.p id="demo"><./p>            
      <.script>               
      var carName = "Volvo";                
      document.getElementById("demo").innerHTML = carName;                
      <./script>                 
   <./body>                     
<./html>       
              
**Note: "<." is used in the above code is intentional as otherwise, only the output of the code was showing in the wiki.**        
       
### Method Name:           
 In JavaScript functions themselves are objects, so, in that context, a method is actually an object reference to a function and they should be writtin in camelCase convention.        

**Example:**       
       
function myFunction() {                   
  let carName = "Volvo";                
  // code here CAN use carName                 
}             

### Module and Package Names:            
A package in JavaScript (i.e. Node.js) contains all the files you need for a Module and Modules are JavaScript libraries you can include in your project. 
Both of them should be written using the camelCase convention.             
    
**Example:**         
   
Export:              
//lib.mjs          
export const repeat = (string) => '${string} ${string}';       
export function shout(string) {         
  return '${string.toUpperCase()}!';        
}        

Import:       
//main.mjs             
import {repeat, shout} from './lib.mjs';           
repeat('hello');              
  
Package:                
var uc = require('upper-case'); //Include the "upper-case" package in the module.           

# Class Name:           
JavaScript Classes are templates for JavaScript Objects. It should be written in camelCase convention.            

**Example:**            
class ClassName {            
  constructor() { ... }             
  method_1() { ... }            
  method_2() { ... }                 
}        
// let myCar = new Car("Ford", 2021);               

# Exception Names:            
In JavaScript, 6 types of exception name errors can be found, ex: RangeError, SyntaxError, etc, and should be written in camelCase convention.             

**Example:**        
   
try {            
  adddlert("Welcome guest!");             
}            
catch(err) {            
  document.getElementById("demo").innerHTML = err.name;             
}            

# Indentation:           
Always use 2 spaces per indentation level.           

**Example:**        
    
function toCelsius(fahrenheit) {           
  return (5 / 9) * (fahrenheit - 32);            
}             
