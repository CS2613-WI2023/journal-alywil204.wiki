## Syntax and Semantics

### Variables
There are two ways to define variables in Javascript. 
`const varName = <value>;` should be used for variables that will not need to be re-assigned.
`let varName = <value>;` must be used for variables that will be re-assigned. Unlike in Java, a variable type is not declared. We can use the `let` keyword to define a variable without a value, for example:
```javascript
let greater;
if (1 > 2) {
  greater = 1;
} else {
  greater = 2;
}
```
Until greater is assigned a value, it's value is `undefined`
<br/>Reference: [W3Schools: JS Variables](https://www.w3schools.com/js/js_variables.asp)</p>
### Undefined vs Null
`undefined` and `null` are two special values in Javascript. null is used when we would like to set a variable to have no value, and undefined is a default value for variables that have not been assigned yet. We generally do not set variables to undefined.
<br/>Reference: [Javascript.info: Types](https://javascript.info/types)

### Semi-colons
Semicolons are not required in javascript, however it is highly recommended to use them, as you may cause unintended behaviour or bugs if you forget a semi-colon where one is needed. Thus semi-colons should always be used to end statements in javascript.
<br/>Reference: [Eloquent Javascript: Chapter 2](https://eloquentjavascript.net/02_program_structure.html)

### Functions
Functions can be declared in several ways. Examples:
```javascript
function myFunc(arg1, arg2, ...restParameters) {
  ...function code...
}
const myFunc = function(arg1, arg2, ...restParameters) {
  ...function code...
}
const myFunc = (arg1, arg2, ...restParameters) => {
  ...function code...
}
```
Since we can set variables to functions, this shows that functions are just objects in javascript.
The third way, the arrow function does not have access to a `this`, which refers to the object the method is being called on. More about `this` will be presented in [Under the Hood](https://github.com/CS2613-WI2023/journal-alywil204/wiki/Javascript#under-the-hood)
<br/>Reference: [MDN Web Docs: Defining functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions#defining_functions)
<br/>Reference: [MDN Web Docs: Rest parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)

## Supported Paradigms

### Asynchronous Programming
Javascript supports asynchronous programming out of the box with callbacks, Promises and async/await. 
#### Callbacks
A function that is passed into another function to handle the results of that function, that will be called by that function when it finishes executing. An example is given in [Reading Files](https://www.w3schools.com/js/js_async.asp). The called function will usually return null and sequential execution will continue while the operation runs.
#### Promises
A promise represents an operation that may or may not have finished yet. When it finishes, it can be in a resolved or rejected state. Our callback takes in methods which we use to set the final state. We can create a promise in javascript like so:
```javascript
const promise = new Promise((resolve, reject) => {
  // asynchronous code
  if (/*success*/) {
    resolve(/*value that will be passed down the promise chain*/);
  } else {
    reject(/*error object that will be passed down to the next error handler in the chain*/);
  }
});
```
We can attach handlers to a promise using the `then` method. `then` returns another promise that we can continue chaining, allowing us to create chains of callbacks that execute asynchronously, but in sequence with each other.
```javascript
promise.then(
  (result) => {
    /*callback to handle result*/
    return result2;
  }, (err) => {
    /*callback to handle an error if promise rejected*/
  })
  .then((result2) => {
    /*callback to handle result2*/
  } /* we don't have to specify an error handler */)
  .catch((err) => {
    /*execution will skip to here if there is an error in any of the previous handlers*/
  });
```
In this example, if the promise is successful, the first callback in the first `then` gets called. When it succeeds, the next `then` receives the returned value. If a promise fails, it finds the next error handler in the chain. Here, if the original promise rejected, the second callback in the first `then` will be called, and passed the value that was passed to the rejection. If any of the `then` handlers fails then the next callback executed will be the `catch`.
<br/>Reference: [Web.dev: Javascript Promises](https://web.dev/promises/#javascript-exceptions-and-promises)
#### Async/Await
In the async/await pattern, we define asynchronous functions. The return value of these functions will be wrapped in a promise before returning if it is not already a promise. Inside asynchronous functions, we can use the await keyword to wait for a promise to resolve and then return the value. Say the `getPromise()` function returns a promise, that resolves to a value of 4.
```javascript
async () => {
  try {
    const result = await getPromise();
    // result = 4
  } catch (err) {
    /* if getPromise() rejected, it will throw the error that it rejected with */
  }
}
```
<br/>Reference: [W3Schools: Javascript Async](https://www.w3schools.com/js/js_async.asp)

## Data Structures and Libraries

### Reading files
The Node.js file system module provides access to a server's local file system. The fs module provides function for reading files synchronously or asynchronously. Normally we would want to read files asynchronously to avoid blocking execution of other threads in a web server, however synchronous processing can be used for reading small files on startup. Examples:
```javascript
const fs = require('fs');
const file = fs.readFileSync('file.txt', 'utf-8');
// file is equal to a string holding the text from the file
```
```javascript
fs.readFile('file.txt', 'utf-8', (err, data) => {
  if (err) {
    /* handle error */
    return;
  }
  /* data is equal to a string holding the text from the file */
});
// The program continues sequentially while the file is read in the background
```
<br/>Reference: [hey(node): Read/Write JSON Files with Node.js](https://heynode.com/tutorial/readwrite-json-files-nodejs/)
<br/>Reference: [Node.js Documentation](https://nodejs.org/api/fs.html)

## Under-the-hood

### Object inheritance in Javascript

Javascript handles object inheritance by having a hidden prototype property on each object. When you access an object's properties using the dot operator, if a property does not exist on the object itself, javascript tries to find the property in the prototype. If it's not found javascript will keep moving up the prototype chain until it finds the property.
<br/>Reference: [Javascript.info: Prototype Inheritance](https://javascript.info/prototype-inheritance)<br/>
All objects created in javascript get a default prototype assigned. This is where toString() and other methods come from. If you create a new prototype for an object and assign it, that prototype will have Object.prototype as it's prototype. This is why basic object methods will always be available in any object.
<br/>Reference: [Javascript.info: Native prototypes](https://javascript.info/native-prototypes)<br/>
[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/prototypes-javascript-info.png|width=200px]]
<br/>Reference: [Javascript.info: Prototype inheritance](https://javascript.info/prototype-inheritance). The prototype chain of a rabbit class. This shows that if rabbit's prototype is set to the animal object, the prototype chain looks like this. We can call `rabbit.eats` and eats will be called in `animal` with `this` set to `rabbit`. If we call `rabbit.toString()`, it calls the `Object.toString()`, and provides `this` set to rabbit.<br/>