Byte-saving Techniques
======================

Arguments
---------
* Use 1-letter positional arguments, in alphabetical order

Variables
---------
### Use placeholder arguments instead of `var`

Save bytes on the `var` declaration by putting placeholder arguments in the function declaration.

```javascript
function(a){var b=1;...} // before
function(a,b){b=1;...}   // after
```

### Re-use variables where possible

### Assign wherever possible

### Exploit coercion

Loops
-----
### Omit loop bodies

### Use `for` over `while`

### Use index presence to iterate arrays of truthy items

Operators
---------
### Understand operator precedence

### Understand bitwise operator hacks

### Use `~` with indexOf to test presence

### Use `,` to chain expressions on one conditional line

Numbers
-------
### Use `~~` and `0|` instead of `Math.floor`

### Use `AeB` format for large denary numbers

This is equivalent to `A*Math.pow(10,B)`.

```javascript
million = 1000000 // before
million = 1e7     // after
```

### Use `A<<B` format for large binary numbers

This is equivalent to A*Math.pow(2,B)`.
```javascript
color = 0x100000 // before
color = 1<<6     // after
```

Strings
-------
### Split using 0

Save two bytes by using a number as a delimiter in a string to be split.

```javascript
"alpha,bravo,charlie".split(",") // before
"alpha0bravo0charlie".split(0)   // after
```

Conditionals
------------
### Use `&&` and `||` where possible

Arrays
------
### Use elision

Functions
---------
### Use named functions and recursion

### Omit `()` on `new` calls w/o arguments

`new Object` is equivalent to `new Object()`

```javascript
now = +new Date() // before
now = +new Date   // after
```

Host objects
------------
### Use host objects to avoid logic

APIs
----
### Pass static data via argument where possible

### Use extra bytes to provide default values

Other resources
---------------
* [Ben Alman](http://twitter.com/cowboy)'s explanation of his [JS1K entry](http://benalman.com/news/2010/08/organ1k-js1k-contest-entry/)