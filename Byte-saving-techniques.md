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

### Use `*e*` format for large denary numbers

### Use `*<<*` format for large binary numbers

Strings
-------
### Split using 0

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