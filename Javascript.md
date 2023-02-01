## Syntax and Semantics

### Variables
There are two ways to define variables in Javascript. 
`const varName = <value>;` should be used for variables that will not need to be re-assigned.
`let varName = <value>;` must be used for variables that will be re-assigned. Unlike in Java, a variable type is not declared. We can use the `let` keyword to define a variable without a value, for example:
```
let greater;
if (1 > 2) {
  greater = 1;
} else {
  greater = 2;
}
```
Until greater is assigned a value, it's value is `undefined`
<br/>Reference: https://www.w3schools.com/js/js_variables.asp

### Undefined vs Null
`undefined` and `null` are two special values in Javascript. null is used when we would like to set a variable to have no value, and undefined is a default value for variables that have not been assigned yet. We generally do not set variables to undefined.
<br/>Reference: https://javascript.info/types

### Semi-colons


## Supported Paradigms

### Asynchronous Programming

### Object oriented programming

### Functional Programming

## Data Structures and Libraries

## Under-the-hood

### Objects in Javascript