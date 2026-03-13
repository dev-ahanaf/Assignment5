

# Assignment Questions

 ## 1. What is the difference between var, let, and const?

Difference between var, let, and const in JavaScript

In JavaScript, var, let, and const are used to declare variables, but they behave differently in terms of scope, re-declaration, and re-assignment.

var:
var is the oldest way to declare variables in JavaScript. It is function-scoped, which means the variable is accessible within the function where it is declared. Variables declared with var can be re-declared and re-assigned, which sometimes causes unexpected bugs in large programs.

let:
let was introduced in ES6. It is block-scoped, meaning the variable only works inside the block {} where it is declared. Unlike var, a let variable cannot be re-declared in the same scope, but it can be re-assigned with a new value.

const:
const is also block-scoped like let, but the main difference is that a variable declared with const cannot be re-assigned after its initial value is set. However, if the value is an object or array, its properties or elements can still be modified.

In summary, var is function-scoped and allows re-declaration, let is block-scoped and allows re-assignment but not re-declaration, and const is block-scoped and does not allow re-assignment after initialization.

---

## 2. What is the spread operator (...)?

The spread operator (...) is used to expand the elements of an array or properties of an object into individual values. It helps to copy, merge, or pass elements easily.

---

## 3. What is the difference between map(), filter(), and forEach()?

Difference between map(), filter(), and forEach()

These three are JavaScript array methods used to work with array elements.

map(): It creates a new array by applying a function to every element of the original array.

filter(): It creates a new array with elements that match a condition.

forEach(): It simply loops through each element of the array but does not return a new array.


## 4. What is an arrow function?

It uses the `=>` syntax.

Arrow functions can also return values **implicitly** without writing the `return` keyword.

---


## 5. What are template literals?

Template literals are a feature in JavaScript used to create strings easily and include variables inside a string. They are written using backticks ( ) instead of single or double quotes.

