//Js arrow function vs normal funtion



1. Syntax

Normal Function:

function add(a, b) {
  return a + b;
}


Arrow Function:

const add = (a, b) => a + b;


👉 Arrow functions are shorter and often more concise.

2. this Binding

Normal Function:
this refers to the object that called the function.

const person = {
  name: "Sonaton",
  greet: function() {
    console.log("Hello, " + this.name);
  }
};
person.greet(); // Hello, Sonaton


Arrow Function:
Arrow functions don’t have their own this; they inherit it from the surrounding scope (lexical this).

const person = {
  name: "Sonaton",
  greet: () => {
    console.log("Hello, " + this.name);
  }
};
person.greet(); // Hello, undefined (because `this` refers to the outer scope, not `person`)

3. arguments Object

Normal Function:
Has its own arguments object.

function showArgs() {
  console.log(arguments);
}
showArgs(1, 2, 3); // [1, 2, 3]


Arrow Function:
Does not have arguments. You must use rest parameters (...args).

const showArgs = (...args) => {
  console.log(args);
};
showArgs(1, 2, 3); // [1, 2, 3]

4. Constructor Usage

Normal Function:
Can be used as a constructor with new.

function Person(name) {
  this.name = name;
}
const p = new Person("Sonaton");
console.log(p.name); // Sonaton


Arrow Function:
❌ Cannot be used as a constructor (new Person() will throw an error).

5. Use Cases

Normal Function:
Best when you need:

Your own this

arguments object

Constructor functions

Arrow Function:
Best when you need:

Short, concise callbacks

Lexical this (e.g., inside setTimeout, event handlers, or array methods like map, filter)

✅ In short:

Normal function → flexible, has its own this, arguments, can be used as constructors.

Arrow function → concise, uses lexical this, no arguments, not suitable for constructors.





//Extra Note for me : 

give me the most common ES6 features in js

I have explored these ES6 features. give me 10 practice problem. do not give me answer.
arrow 
template literals
default parameters
destructuring


give me simple problems i am just learning these for the first time.

give me 10 most common ES6 reletad interview questions