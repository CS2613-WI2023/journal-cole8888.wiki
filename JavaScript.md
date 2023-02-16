## Syntax and semantics
https://www.w3schools.com/js/js_syntax.asp

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/do...while

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions

https://carldesouza.com/javascript-triple-equals/

* Variables are declared using the following keywords:
  * `let`: Used for a variable which needs to be able to be modified.
  * `const`: Used for a variable which should not be able to be changed.
  * `var`: Used in older JavaScript versions. It is still supported, but using `let` or `const` instead is recommended.
* Variables types are determined at runtime instead of compile time like with Java.
* JavaScript is a loosely typed language meaning you do not need to define the data type of a variable before you can use it, unlike Java.
  * This can be dangerous and can lead to unexpected behavior if something is not programmed correctly and it may be difficult to detect. TypeScript is a strongly typed version of JavaScript and has been gaining popularity.
* JavaScript uses semicolons at the end of statements like Java and C does. Unlike Java or C, JavaScript has the ability to automatically detect where semicolons should be at compile time, so they are optional.
  * It is recommended to include them anyway since you may get unexpected behavior if you don't.
  * I personally dislike this since I often find myself forgetting semi-colons and I usually rely on the compiler to point them out to me.
* Comments work the same as in Java, single line comments use `//` and multi line comments use `/* */`
* Branching (`if`, `else if`, `else`), looping (`for`, `while`, `do while`), and switch statements are similar to Java.
* JavaScript supports anonymous functions, which are functions
with no names and can be assigned to a variable.
  * ```js
    const greeting = function (name) {
      return `Good morning ${name}`;
    };
    ```
  * Anonymous functions can be further simplified into arrow functions, which can also be assigned to variables.  
    ```js
    const greeting = (name) => `Good morning ${name}`;
    ```
* JavaScript allows for asynchronous programming, so execution does not always need to be held up for things which are not needed yet.
* Logic (`&&`, `||`), assignment (`=`), and math operators are similar to Java and C. The comparison operators do differ a bit though.
  * The `===` operator is used to make sure that the operands are the same type **and** value, whereas the `==` operator will convert the type of the operands if they are not the same.
    ```js
    0 === false; // False (Since they are different types)
    0 == false;  // True (Since both are falsy)
    ```
## Data Structures and Libraries
https://developer.mozilla.org/en-US/docs/Glossary/Primitive

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null
### Primitive data types
JavaScript has 7 primitive data types. I will by ignoring `symbol` since it was not used in this course.
* `string`
  ```js
  let x = 'bob';
  ```
* `boolean`
  ```js
  let x = true;
  ```
* `number`
  ```js
  let x = 42.0;
  ```
  * Unlike other languages like Java and C which have different types depending on if you need decimal points and negative numbers, the `number` type in JavaScript is used to store integers and floating point numbers of all sizes. For extremely large integers `BigInt` can be used instead.
* `BigInt`
  ```js
  let x = BigInt(9007199254740991);
  ```
  * Used for integers which require arbitrary precision. Mainly used for extremely large numbers which cannot fit into `number`.
* `undefined`
  ```js
  let x; // x is undefined.
  ```
  * Represents the absence of a value and a variable which has not been assigned a value is of type `undefined`. Not the same thing as null.
* `null`
  ```js
  let x = null;
  ```
  * Represents the intentional lack of value for a variable.
### Data structures
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects

https://www.codecademy.com/forum_questions/54dcaa67d3292f11f1001277

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set

JavaScript supports several data structures, here are a couple of them:
* **Arrays**
  ```js
  let arr = ["bob", true, 42.0]; // Declare.
  const firstValue = arr[0];     // Access.
  arr[0] = "doug";               // Set.
  ```
  * Like Python, a single array can contain multiple data types (string, number, etc...).
  * Arrays are declared, accessed, and set in a similar way to Python, Java and C using square bracket notation (example above).
  * Arrays have many built in functions which are really handy and can save you from re-inventing the wheel on many things.
    * I use these so much, I have the [Mozilla array methods guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods) bookmarked.
* **Objects**
  ```js
  const car = {
    license: 'OUTATIME',
    year: 1981,
    insured: true,
    serialNumber: 'A1B2C3D4'
  };
  ```
  * An Object is a data structure used to store key-value pairs, where each key is a unique string and the value can be any data type. So, they are quite similar to Python dictionaries in that respect.
  * A class can be used to outline the overall structure of an object and define any methods, including accessors, mutators and constructors it should have. I cover classes and objects more in the [Supported Paradigms section](#supported-paradigms).
* **Sets**
  ```js
  const set1 = new Set(); // Declare.
  set1.add('bob');        // Set.
  set1.has('doug');       // Access.
  set1.delete('bob');     // Remove.
  ```
  * A Set is a collection of values, where each value can only appear in the set once.
    * Because of this they are useful for checking and removing duplicates in data.
* **Maps**
* **Trees**
### Libraries
JavaScript has a lot of third party libraries and frameworks, here are a couple popular ones:
* [React](https://reactjs.org/)
* [jQuery](https://jquery.com/)
* [Node.js](https://nodejs.org/en/)
* [Chart.js](https://www.chartjs.org/)
* [Lodash](https://lodash.com/)
* [Underscore](https://underscorejs.org/)

## Supported Paradigms
https://www.30secondsofcode.org/articles/s/javascript-pass-by-reference-or-pass-by-value

https://www.freecodecamp.org/news/prototypes-and-inheritance-in-javascript/

https://www.toptal.com/javascript/functional-programming-javascript

https://levelup.gitconnected.com/functional-object-oriented-procedural-programming-644feda5bcfc

JavaScript is a pass by value language. When a primitive data type is passed as an argument to a function, a copy of the value is made and is then passed along.

**JavaScript supports several programming paradigms, these include:**
* ### **Object Oriented Programming**
  * As with other Object Oriented Programming languages, JavaScript allows for objects and classes to be created and for objects and classes to inherit properties and methods from other classes or methods.
  * Here is an example of a class:
    ```js
    class Person {
      constructor(name, age) {
        this._name = name;
        this._age = age;
      }

      get name() {
        return this._name;
      }

      get age() {
        return this._age;
      }

      set age(age) {
        this._age = age;
      }

      birthdayMessage() {
        return `Happy birthday ${this.name}, you are ${this.age} years old.`;
      }
    }
    ```
  * To create an object which has been outlined by a class, you use the `new` keyword, like in Java:
    ```js
    const person1 = new Person('bob', 42);
    ```
  * To inherit an attribute from another class:
    ```js
    class Student extends Person {
      constructor(name, age, year, studentId) {
        super(name, age); // Inherit name and age from Person.
        this.year = year;
        this.studentId = studentId;
      }

      incrementYear() {
        this.year++;
      }
    }   
    ```
    
* ### **Procedural Programming**
  * Procedural programming uses a step-by-step approach to completing a task. This sequence of functions are then executed in order.
  
  * **Here is a simple example of procedural programming in JavaScript:**
    ```js
    function sayHello() {
        return 'Hello';
    };
    function sayWorld() {
        return ' World';
    };
    function sayExclamation() {
        return '!';
    };

    // Execute each function in a step by step way.
    function run() {
        let greeting = sayHello();
        greeting.concat(sayWorld());
        greeting.concat(sayExclamation());
        console.log(greeting);
    };
    run();
    ```
* ### **Functional Programming**
  * Functional programming centers around reusable, and predictable functions called pure functions. A program using functional programming should be built using pure functions for as much of it's functionality as possible.

  * Pure functions are designed to always produce the same output when given the same input regardless of how many times they are called. Also, they do not modify any states or data from outside of their scope. This makes it easier to read, test and maintain programs using this paradigm.

  * **Here are some examples of using functional programming:**
    ```js
    // Returning a function to the caller.
    function sayHello() {
      return function () {
        console.log('Hello')
      }
    }

    // Using an arrow function and assigning it to a variable.
    const sayWorld = () => {
      console.log('World')
    }

    // Use a built in pure function to increment all items in an array by one.
    const nums = [0, 1, 2];
    const incrementedByOne = nums.map((num) => num + 1); // [1, 2, 3]
    ```
## Under the Hood
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management

https://dev.to/gloriousloaf/running-other-languages-with-node-and-javascript-4n7b

### Script or program
Java**Script** is a scripting language which was initially intended to be run in a client's browser, but has also started finding uses on servers too thanks to NodeJS.

### Memory access
JavaScript does not give direct memory access to programmers like C and other low-level languages do. Similar to Python and Java, memory management is automatic and you do not need to allocate and release memory. JavaScript uses a garbage collection system like Java to clean up memory after you have finished using it. This can present some problems thought, since you may not clear all references to a piece of memory, even when you thought you did. This can cause memory to be wasted.

### Running other languages
There appears to be ways to run other languages within JavaScript, for instance, you can run Python programs as child processes through NodeJS.

### Hardware access
Since JavaScript is a high level language, hardware access can be limited. Libraries do exist though which allow programmers to interface with some hardware, for instance:
* [WEBMIDI.js](https://webmidijs.org/) Allows JavaScript to connect to MIDI music devices like keyboards and pianos.
* [Web Bluetooth](https://github.com/WebBluetoothCG/web-bluetooth) Allows for Bluetooth connectivity with JavaScript.

## Things that I found difficult while doing the assignments:
* Getting currency rounding to work well in all cases is surprisingly complicated. While working at my Co-op we had an internal library which handled all of that for us in the way our customers expected it to work, so I never had trouble with that.
* Asynchronous programming is weird. There were several times I would just change around the way I was doing async stuff and it would magically start working.
* Reading input from the command line in JavaScript is quite complicated. I'm happy I finished question 3 ahead of the quiz or that would have not ended well.
* Needing to be careful with how big my input strings were to the translate API was rough and I wasn't able to test my program as much as I would have liked.